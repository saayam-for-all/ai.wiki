# Stack 3 - Grounded Retrieval and GraphRAG

## 1. Definition

A language model writes text that sounds right whether or not it is true. **Grounding** means an answer is built from records we hold and can point to, not from the model's memory. The usual pattern is **retrieve, then cite**: search a trusted dataset for matching records, return them with a pointer to where each claim came from, and return nothing when nothing matches.

This matters most when people act on the answer. A made-up organization with a made-up rating looks identical to a real one on screen.

**GraphRAG**, in this stack, means treating the category list as a graph. The classifier's categories are numbered like a tree ("3" is Housing, "3.5" is Looking for a rental). Walking that tree lets a request for a rental also reach an organization filed under Housing, which a plain exact-match lookup would miss.

This is relevant to Saayam because `utils/search_orgs.py` asks a model for "verified" organizations with ratings, and nothing in that path checks them. The Organizations tab then sorts on the rating.

## 2. Mechanism

Saayam's current path builds a prompt and asks the model to write the organizations:

    utils/search_orgs.py:119
    def build_prompt(subject: str, description: str, location: str):

Every field (name, size, rating, contact, source) is whatever the model produces.

The grounded path, in `utils/grounded_orgs.py`, works like this:

    request (category, location)
            |
    load and validate records   <- a record with an unsourced claim is dropped
            |
    match by category graph     <- exact, broader, narrower, keyword
            |
    filter by service area      <- city, state, national
            |
    rows in the existing shape + a "grounding" block naming each source
            |
    nothing matches -> nothing returned

Five points to know:

1. **Load and validate.** A record is served only if it has a named verifier, a date, taxonomy categories, and an `https` source for every non-blank claim. A blank rating or size makes no claim and needs no source.
2. **Category graph.** The classifier's dotted IDs become parent/child edges. A record matches a request exactly, through a parent ("broader"), through a child ("narrower") or by keyword.
3. **Location.** A record's service area is a city, a state or the whole country. With no location given, only national records answer.
4. **Same shape as today.** Every field in `ORGANIZATION_FIELDS` is present, so the data team's aggregator and the tab can read the result unchanged.
5. **No model is called.** The result is deterministic and has no provider outage.

`audit()` compares organizations from any other source, such as the model, against the verified records. Each is supported, contradicted or unsupported, and any field the model states that nobody has verified is listed separately as unsourced.

## 3. Worked Example

Run it from the repo root. It needs no API key, AWS credentials or network:

    python -m utils.grounded_orgs --demo

It sends six sample requests against 10 clearly labelled proxy records (Chicago, Houston and Seattle, plus one national helpline). Two of the six:

    REQUEST  category=LOOKING_FOR_RENTAL  location="Houston, TX"  text="looking for a rental"
      -> Sample Houston Shelter Network (proxy data)
         matched via: broader  (score 0.6, location fit 3)
         name sourced from: https://example.org/proxy/proxy-006

    REQUEST  category=TUTORING  location="Chicago, IL"  text="math tutoring"
      -> nothing returned (no verified record matches)

The dataset rules are a short function in `utils/grounded_orgs.py` (docstring omitted here):

    def problems(record):
        if not isinstance(record, dict):
            return ["record is not an object"]
        found = []
        for key in ("source_id", "organization_name", "verified_by"):
            if not str(record.get(key) or "").strip():
                found.append(f"missing {key}")
        if not re.fullmatch(r"\d{4}-\d{2}-\d{2}", str(record.get("verified_on") or "")):
            found.append("verified_on must be a YYYY-MM-DD date")
        categories = record.get("categories")
        if not isinstance(categories, list) or not categories:
            found.append("categories must be a non-empty list of taxonomy IDs")
        sources = record.get("sources")
        if not isinstance(sources, dict):
            sources, found = {}, found + ["sources must be an object"]
        for field in CLAIM_FIELDS:
            value = record.get(field)
            if value in (None, "", 0, 0.0):
                continue  # nothing claimed, nothing to source
            if not str(sources.get(field) or "").startswith("https://"):
                found.append(f"{field} has no https source")
        return found

A record that fails any rule is not served, however well it matches.

Test results (all offline):

    tests/test_grounded_orgs.py          48 passed
    full suite, merged with test         485 passed   (Sameer's local run)

Among them, these pin the behaviour that matters:

    test_nothing_matching_returns_nothing_not_something_plausible
    test_a_category_nobody_covers_returns_nothing
    test_a_record_nobody_verified_is_never_served
    test_a_blank_location_or_cause_is_never_filled_in_from_the_request
    test_a_blank_record_field_is_not_contradicted_but_is_reported_as_unsourced
    test_an_unspecified_location_returns_only_national_records

Each was checked by breaking the code on purpose and confirming the test fails. This is also how a bug in the first version of `audit()` was found in review (see Finding).

## 4. Finding

### What the example showed

| Behavior | Current (model-written) | Grounded retrieval |
| --- | --- | --- |
| Every organization comes from a record we hold | No, from model memory | Yes |
| A source for each claim | The model writes its own `source` URL | Every claim has a source or is blank |
| Returns nothing when nothing matches | No, an empty list is treated as a provider failure and retried (`utils/search_orgs.py:314`, as issue #242 describes) | Yes |
| Same request, same answer | No | Yes |
| Model or network needed | Yes | No |
| Same fields the aggregator reads | Yes | Yes |

Five findings from building it:

1. **The normalizer can print unsourced claims.** `normalize_organization` (`utils/search_orgs.py:194`) and `normalize_result` (`:221`) fill a blank `location` from the request and a blank `causes` from its category. That is fine for model output, but on a grounded record it would show a claim no source supports, so the grounded path does not pass them in.
2. **The aggregator contract is kept.** Every `ORGANIZATION_FIELDS` key (`utils/search_orgs.py:55`) is present and `body` stays an object, so this could sit behind the handler without the aggregator noticing.
3. **A bug found in review.** The first `audit()` reported a record's blank rating or size as a contradiction whenever the model supplied a value, so nearly every model organization would have looked wrong against the shipped data. The fix skips blank record fields and reports them as unsourced. The first tests missed it because every test record had a sourced rating.
4. **"Unknown" cannot be expressed in the contract (issue #242).** A grounded record with no sourced rating still has to send a `rating`, and the only value the contract allows for "not available" is `0.0`, which the Organizations tab sorts on like a poor rating. The records leave rating blank, but the row that goes out says `0.0`.
5. **Location matching has gaps.** Found in review: a national record agrees with any city, and a model that says "San Jose" without the state counts as contradicting "San Jose, CA". Both only affect `audit()` numbers, and both are queued as a follow-up.

### Production code affected

A production version would primarily affect the following. Line numbers verified on `origin/test` on 2 December 2026:

    utils/search_orgs.py       find_organizations (the model-based path)
    lambda_function.py:370     the call to find_organizations

Currently the handler still calls the model-based `find_organizations`. The grounded path has only been run through the real handler with a patched call, in a test, so it is not wired in. A default-off switch, as a separate pull request, would be the way to run it end to end.

Production would additionally require:

- a real, person-verified dataset, and a decision on where it lives (a reviewed file in this repo, or a read-only adapter to the data team's table);
- a contract change so a field can be unknown and a response can have fewer than six organizations (issue #242, Task D);
- the two location fixes above, then a live `audit()` run on real model output to count supported, contradicted and unsupported organizations (issue #242, Task C);
- location matching beyond strings (nearby cities);
- a category for shelter. The classifier has none, so "need shelter" can only match at Housing (`3`).

### Limitation

The 10 records are proxy data (made up, labelled "(proxy data)"), agreed for this experiment. The demo shows that the mechanism works, not how good the results are on real data. Matching is simple: the category graph plus keywords, with city and state string matching.

### Conclusion

Grounded retrieval fixes the property the model-based search cannot give us: an organization appears only if a person has verified it and every claim has a source, and nothing is shown when there is no match. The category graph also finds records a flat lookup would miss.

The next step is not more code on this experiment. It is a real dataset, the contract change in #242, and a live `audit()` run to put a number on how much of today's output is unsupported.

Related: #197 (this work), #170 (the aggregator contract), #242 (the output contract and unsourced fields; its Task C reuses this stack's `audit()`), #76 (the original feature request), PR #234.