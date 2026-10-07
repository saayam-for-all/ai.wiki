# GenAI Integration Reference

*Architecture and integration reference · dev @ 96430c6 · 7 October 2026*

The complete Saayam platform architecture and the Generative AI microservice it contains: every API, every route and what each one can do, every GenAI endpoint with its request and response shape, every cross-team contract, every credential path and every known gap. Read out of the deployed API definitions, the AWS console, the Groq console and `dev` at commit `96430c6`, not from prior documentation. **Supersedes the Saayam Architecture Survey of 8 September and the GenAI Architecture Specification v3.**

| APIs | Platform routes | Lambdas | GenAI methods | No authorizer | GenAI writes |
| --- | --- | --- | --- | --- | --- |
| **7** | **209** | **200** | **8** | **33** | **0** |

## Contents

- [§1 Scope and method](#1-scope-and-method)
- [§2 Platform: the routing spine](#2-platform-the-routing-spine)
- [§3 Platform: authorisation surface](#3-platform-authorisation-surface)
- [§4 The function estate](#4-the-function-estate)
- [§5 Where GenAI sits](#5-where-genai-sits)
- [§6 The GenAI API surface](#6-the-genai-api-surface)
- [§7 Response envelopes: read this first](#7-response-envelopes-read-this-first)
- [§8 Endpoint reference](#8-endpoint-reference)
- [§9 Service internals](#9-service-internals)
- [§10 Cross-boundary contracts](#10-cross-boundary-contracts)
- [§11 Configuration and credentials](#11-configuration-and-credentials)
- [§12 Observability and cost](#12-observability-and-cost)
- [§13 Build and deployment](#13-build-and-deployment)
- [§14 Risk register](#14-risk-register)
- [§15 Verification log](#15-verification-log)

## §1 Scope and method

*This document describes what is deployed, not what was intended. Every figure traces to an artefact that can be re-exported and re-checked.*

The Architecture Survey of 8 September mapped the whole platform: seven APIs, 209 routes, 200 Lambda functions. This document goes down one level into the GenAI microservice and adds the thing the survey did not carry, which is the **API reference**: what each endpoint accepts, what it returns, and how it fails.

### What changed since the survey

Four things material to integrators have changed in the sixteen days since. They are recorded here rather than silently folded in, so that anyone holding the earlier document knows what is now stale in it.

| Change | Date | Effect |
| --- | --- | --- |
| `predict_category` handler corrected from the generic router to `predict_category_handler` | by 22 Sep | Its CloudWatch metrics now describe category prediction alone. The survey's caveat about mixed metrics no longer applies |
| `predict_category` memory 128 MB → 512 MB | by 22 Sep | Cold start no longer dominates. The survey's zero-headroom finding is resolved |
| `predict_category` timeout 3 s → 10 s | 24 Sep | The function was reaching its ceiling exactly; it now has headroom for a full taxonomy descent |
| Token accounting consolidated and logged, PR #189 | 22 Sep | All four model-backed services now emit structured usage. Previously one did, and discarded it |
| MCP evaluation spike merged, PR #205 | 7 Oct | Written go/no-go for issue #161: not now for session or context management. Isolated POC under `mcp_poc/`, outside the deployment package. Coverage reached 91.18% |
| Emergency numbers moved to S3, PR #202 | 5 Oct | Dataset expanded from 73 countries to 249 and now loads from S3 with the bundled copy as fallback. Test suite 348 to 409 |
| Automatic model fallback merged, PR #199 | 26 Sep | Removed the retired `gemini-2.0-flash` and moved the model chain into `config/model_routing.json`. Applies to classification only |
| Second CI pipeline merged, PR #187 | 11 Sep | A second deploy path exists alongside the original. See §13 |

> **⚠️ One survey finding is confirmed worse than recorded**
>
> The survey noted that `services/classification_service.py` hardcodes a different Gemini model from the rest of the codebase. That model, `gemini-2.0-flash`, was **shut down by Google on 1 June 2026**, confirmed against Google's own deprecation page. Classification's cross-provider fallback has named a model that does not exist for roughly 115 days.
>
> Nothing detected it because the fallback only runs when the primary provider fails, and the test suite replaces that call with a stub. A fallback that never runs is a fallback nobody can know is broken.
>
> **Resolved on 26 September by PR #199**, which removed the retired model and moved the chain into configuration. The lesson stands, and the same blind spot now applies to the three services that PR did not reach, recorded as R14.

### How the architecture got here

The current design is the result of eight identifiable shifts. Recorded because several present-day constraints only make sense against the failure that produced them.

| Shift | What changed |
| --- | --- |
| Local models to hosted inference | Classification ran on `facebook/bart-large-mnli` and TF-IDF inside a Flask container. Replaced by hosted zero-shot classification, which is why no model weights ship in the package and why the layer size limit matters |
| Token accounting | An accumulator across classification levels, standardising the `token_usage` shape now returned to the browser |
| Geolocation safety overhaul, #146 | Eliminated cross-border fallback and fixed the proxy response envelope that was surfacing as a 502 with no diagnosis |
| Answer generation decoupled from PostgreSQL, #169 | Direct subject and description payloads can bypass the database entirely, and `psycopg2` became lazily imported |
| Organisation contract and provider fallback, #170 | Established the fixed 13-field contract with the aggregator and added cross-provider fallback |
| Schema introspection, #169 | The request query is built from `information_schema` after two renames in three weeks took the endpoint down |
| Follow-up turn hardening, #183 | Fixed the bug where the model re-answered the original description instead of the pending question, and added the transcript bounds |
| Token consolidation, #159 / PR #189 | One shared counter across all four model-backed services, replacing one service counting and three not |

## §2 Platform architecture: the routing spine

*One custom domain fronts seven REST APIs. The base path selects the API; the API selects the stage. 209 business routes reach 96 of 200 Lambda functions.*

- **Client** — `webapp (React)`, `mobileapp`, `saayam-org-aggregator, direct invoke`
- **Edge** — `api.help-for-everyone.org`
- **Base path → API** — `v1/genai → genai-api`, `v1/request`, `v1/volunteer`, `v1/volunteerorgs`, `v1/ml`, `v1/spatial`, `(none) → Saayam, legacy`
- **Compute** — `200 Lambda functions`, `17 mock integrations`
- **Stores** — `Aurora PostgreSQL`, `S3`, `SSM Parameter Store`, `Cognito`

| API | Base path | Stage | Routes | Mock | Owning team |
| --- | --- | --- | --- | --- | --- |
| Saayam | (none) | saayam | 86 | 7 | Legacy, shared |
| request-microservice-api | v1/request | dev | 55 | 5 | Request |
| volunteers-api | v1/volunteer | dev | 40 | 2 | Volunteer |
| ml-api | v1/ml | dev | 10 | 2 | Data / ML |
| genai-api | v1/genai | dev | 9 | 0 | **GenAI** |
| spatial-api | v1/spatial | dev | 6 | 1 | Geospatial |
| volunteer-orgs-api | v1/volunteerorgs | dev | 3 | 0 | Volunteer orgs |

> **⚠️ The written architecture describes a different system**
>
> The `devsecops` wiki describes API Gateway feeding a Lambda producer into **MSK**, consumed by microservices on **EKS**, with the frontend on S3 and CloudFront; a second page says the frontend is on Netlify and auth is "TBD". Neither matches the deployed definitions. There is no queue in any request path, the Java services run as Lambda functions, and auth is Cognito. Those pages describe a target state; this document describes what is running.

> **Two client generations are live at once**
>
> The deployed webapp is the `test` branch, pointing at `api.help-for-everyone.org` and using the six `v1/*` APIs. The `main` branch points at the legacy Saayam API directly and lists 14 endpoints against the deployed client's 50. Reading `main` to understand the platform means reading a system no longer in front of users, which has already caused two reverted pull requests in the GenAI repository.

## §3 Platform authorisation surface

*Of 209 business routes, 172 require a Cognito token, 4 require an IAM signature, and 33 require nothing at all. Those 33 are coded below by what they can do.*

> 🔴 Destructive removes data; not recoverable through the API  ·  🟠 Mutative creates or changes stored state  ·  🟢 Non-affecting reads or generates; changes nothing

> **⚠️ 33 routes accept a request with no Authorization header**
>
> Several change or remove a help request identified only by path parameters, so knowing or guessing a request id is sufficient. **No API in the account carries a resource policy**, confirmed across all seven, and a resource policy was the one control that could have restricted these by source IP, VPC or principal without appearing in the authorizer configuration. Its absence means these are open as written. This belongs with DevSecOps and Security rather than with documentation.

| Effect | Route | Method | Target |
| --- | --- | --- | --- |
| 🔴 Destructive | /dev/requests/v0.0.1/deleteRequest/{requesterId}/{requestId} | DELETE | deleteRequest |
| 🟠 Mutative | /dev/requests/v0.0.1/updateRequest/{requesterId}/{requestId} | PUT | updateRequest |
| 🟠 Mutative | /dev/requests/v0.0.1/cancelRequest/{requesterId}/{requestId} | POST | cancelRequest |
| 🟠 Mutative | /dev/requests/v0.0.1/resumeRequest/{requesterId}/{requestId} | POST | resumeRequest |
| 🟠 Mutative | /dev/requests/v0.0.1/controller/{requesterId}/{requestId} | PUT | request-java-microservice:3 |
| 🟠 Mutative | /dev/requests/v0.0.1/controller/{requesterId}/{requestId}/cancel | POST | request-java-microservice:3 |
| 🟠 Mutative | /dev/requests/v0.0.1/controller/{requesterId} | POST | request-java-microservice:3 |
| 🟠 Mutative | v1/request/updateRequestWithAdditionalDetails | PUT | updateRequestWithAdditionalDetails:5 |
| 🟠 Mutative | v1/volunteer/updateVolunteer | PUT | updateVolunteer |
| 🟠 Mutative | /dev/volunteers/v0.0.1/updateVolunteer | PUT | updateVolunteer |
| 🟠 Mutative | /dev/volunteers/v0.0.1/update_Volunteer | PUT | volunteerProfilePictureTest |
| 🟠 Mutative | v1/volunteer/createNewVolunteer | ANY | createNewVolunteer |
| 🟠 Mutative | v1/volunteer/createUser | POST | createUserVolunteer:dev |
| 🟠 Mutative | v1/volunteer/volunteercreation | POST | volunteerS3Test |
| 🟠 Mutative | v1/volunteer/volenteerSaayamUsers | POST | volenteerSaayamUsers |
| 🟠 Mutative | v1/volunteerorgs/sendContactEmail | POST | contactUsHandler, sends mail |
| 🟠 Mutative | /dev/requests/v0.0.1/{proxy+} | ANY | proxyTest, catch-all |
| 🟠 Mutative | /dev/volunteers/v0.0.1/{proxy+} | ANY | createUserVolunteer, catch-all |
| 🟠 Mutative | v1/spatial/{proxy+} | ANY | geoSpatialAPI, catch-all |
| 🟢 Non-affecting | v1/volunteer/getUserPreferences/{userId} | GET | getUserPreferences, reads user data |
| 🟢 Non-affecting | v1/volunteer/findUserByEmailID | GET | userByEmailID, reads user data |
| 🟢 Non-affecting | /dev/volunteers/v0.0.1/findUserByEmailID | GET | userByEmailID, reads user data |
| 🟢 Non-affecting | v1/genai/universal_search_api | ANY | **GenAI namespace** |
| 🟢 Non-affecting | v1/request/userHelpRequests | ANY | target does not exist |

Nine further unauthenticated routes on the legacy Saayam API are test or duplicate endpoints of the same three kinds. All 33 are in the exported definitions.

**The three catch-all `{proxy+}` routes are coded mutative because their effect cannot be bounded from the route definition:** they forward any method and any path to their target, so what they can do is whatever that function does. That is itself the reason to treat them as the most urgent of the 33.

### Transport security

The single custom domain is set to the `TLS_1_0` security policy, so this is the transport setting for the whole platform. TLS 1.0 and 1.1 were deprecated by RFC 8996 in 2021 and every current browser dropped them during 2020, so nothing in normal use negotiates it; the exposure is a scripted or legacy client, or a downgrade. The policy also permits weaker cipher suites than `TLS_1_2`, including the 3DES suites SWEET32 targets. Practical exposure is modest, but it fails any external security scan on sight, and the platform carries health, housing and financial detail about vulnerable people. The fix is one setting. Rank it below the unauthenticated routes: this is posture, those are live access.

### Two identity pools, unevenly accepted

| User pool | Accepted by | Not accepted by |
| --- | --- | --- |
| us-east-1_kbJhasUll | All seven APIs | none |
| us-east-1_hzvIMnDNi | genai, ml, request, spatial, volunteers | volunteer-orgs-api, Saayam |

A member of the second pool is authorised across most of the platform but receives 401 on volunteer organisations and on every legacy route. Whether that is intentional needs an owner's answer.

## §4 The function estate

*200 Lambda functions exist in us-east-1, and none outside it. 96 are reachable through the seven APIs; 105 are not, and one route points at a function that does not exist.*

| In inventory | Referenced by routes | Never referenced | Referenced, missing |
| --- | --- | --- | --- |
| **200** | **96** | **105** | **1** |

An unreferenced function is not necessarily dead, because Cognito triggers, EventBridge schedules, S3 notifications and direct invokes do not appear in a route map. Grouping the 105 by naming convention separates the plausible from the abandoned.

| Group | Count | Likely status |
| --- | --- | --- |
| Explicit test, mock or backup | 25 | Candidates for deletion |
| Cognito lifecycle triggers | 14 | Live, invoked by Cognito |
| Security, audit and ops jobs | 7 | Live, scheduled |
| Data, IRS and ETL | 6 | Live, scheduled or manual |
| WebSocket API handlers | 4 | Dead. No WebSocket API exists |
| Profile, image and S3 | 3 | Unclear |
| Notifications and meetings | 2 | Live, event driven |
| Unclassified | 44 | **Needs an owner to triage** |

> **⚠️ A live route points at a function that does not exist**
>
> `v1/request/userHelpRequests` integrates with a Lambda named `userHelpRequests`, which the console does not hold. The route is configured against a target that is not there, and it is one of the 33 with no authorizer.

### Route-level version pinning has caused code drift

Several integrations point at a numbered Lambda version or a named alias rather than `$LATEST`. Because different routes pin different versions of the same function, two endpoints that look like the same operation run different code, and deploying the function changes neither. `createRequest` is pinned at version 9 on one route, version 1 on another and the `dev` alias on a third; `deleteRequest` at versions 10 and 1 on two routes differing only in path shape.

### Mock integrations serving live paths

Seventeen routes are backed by API Gateway mock integrations returning hardcoded JSON, with no Lambda behind them, on the same stage as everything else. Most announce themselves by name, such as `mockOrgData` and `mockHelpCategories`. `v1/spatial/nearest_volunteers` is worth singling out because its name does not.

## §5 Where GenAI sits

*GenAI enriches a help request. It does not own one. The Request microservice owns the lifecycle; nothing in GenAI writes to it.*

- **Callers** — `webapp (React,testbranch)`, `saayam-org-aggregator, direct invoke`
- **Edge** — `api.help-for-everyone.org / v1/genai`
- **Auth** — `Cognito, 2 user pools`, `no resource policy on any API`
- **Compute** — `5 Lambda functions, 1 package`, `groqapi (unowned)`
- **Depends on** — `SSM Parameter Store`, `Groq`, `Google Gemini`, `Aurora PostgreSQL`, `ipinfo.io / Nominatim`

### Which client is real

The deployed web client is the **`test` branch** of the front-end repository, not `main`. `main` points at the legacy Saayam API directly and lists 14 endpoints against the deployed client's 50. Reading `main` to understand what calls GenAI has already caused two reverted pull requests in this repository. Verify against `test`.

### Where GenAI is on the critical path, and where it is not

- **Creating a help request:** Predict Category and Generate Subject are called while the form is open. If either fails, the request can still be filed. Classification failure renders as the default category, "General".
- **Request Details page:** More Information and Emergency Contacts are user-initiated. Neither blocks anything.
- **Organizations tab:** reached through the Data and ML microservice, not directly. See §10.

## §6 The API surface

*Eight methods across six paths under `v1/genai`. Five reach functions this team deploys. Three do not.*

| Effect | Path | Method | Integration | Auth | Target function | Owned |
| --- | --- | --- | --- | --- | --- | --- |
| 🟢 Non-affecting | predict_category_api | POST | aws | Cognito | predict_category | Yes |
| 🟢 Non-affecting | generate_subject_api | POST | aws | Cognito | generate_subject_genai_pyv311 | Yes |
| 🟢 Non-affecting | generate_answer_api | POST | aws | Cognito | generate_ai_answer_genai_pyv311 | Yes |
| 🟢 Non-affecting | more_organizations_api | POST | aws | Cognito | More_Org_GenAI_Py_v3126 | Yes |
| 🟢 Non-affecting | emergency_number_api | GET, POST | aws_proxy | Cognito | emergency_number_api | Yes |
| 🟢 Non-affecting | predict_categories | POST | aws_proxy | Cognito | groqapi | **No** |
| 🟢 Non-affecting | generate_answer | POST | aws_proxy | Cognito | groqapi | **No** |
| 🟢 Non-affecting | universal_search_api | ANY | aws_proxy | NONE | universal_search_api | **No** |

> 🔴 Destructive removes data; not recoverable through the API  ·  🟠 Mutative creates or changes stored state  ·  🟢 Non-affecting reads or generates; changes nothing

> **✅ No GenAI endpoint changes stored state**
>
> All eight are non-affecting. The microservice reads and generates; it performs no create, update or delete anywhere, and its only database access is read only. A fault in GenAI can produce a wrong or missing answer. It cannot corrupt or destroy a help request, a volunteer record or a user account.

> **⚠️ Two live routes run code roughly a year old**
>
> `predict_categories` and `generate_answer` both target `groqapi`, which is not in the GenAI deploy matrix and was last modified about twelve months ago. It has received none of the 2026 work: not the retired-model migration, not the response contract fix, not the schema introspection, not the follow-up question handling.
>
> Those two path names are exactly what the front-end's `main` branch calls. So anything still pointed at `main` is answered by code predating every incident of the last year, behind a valid token, inside the GenAI namespace. **Groq usage attributed to no owner also draws on the same shared rate limit** the live services depend on. Retiring or adopting it is an open decision.

> **⚠️ One route in the GenAI namespace has no authorizer**
>
> `universal_search_api` accepts a request with no `Authorization` header. No API in the account carries a resource policy, so nothing else restricts it. It is one of 33 such routes platform-wide, documented in the Architecture Survey, and it is the only one under `v1/genai`. The function is not deployed by this team.

## §7 Response envelopes: read this first

*The single most common integration mistake against this API is reading the HTTP status code. On four of the five owned endpoints it is always 200.*

Four methods use API Gateway **non-proxy** integration (`aws`). The handler returns an object, and the gateway passes that object through as the response body verbatim. It does *not* carry the `statusCode` the handler set.

This was verified against the deployed definition, not inferred: each of the four `aws` methods has exactly one integration response, `default`, mapped to `statusCode: 200`, with `200` as the only declared method response and no selection patterns. There is no configuration by which a 502 could reach the caller.

| Endpoint | Integration | HTTP status seen by caller | How to detect failure |
| --- | --- | --- | --- |
| predict_category_api | aws | **always 200** | Read `body.error` and `body.code` |
| generate_subject_api | aws | **always 200** | Read `body.error` |
| generate_answer_api | aws | **always 200** | Read `body.error` and `body.code` |
| more_organizations_api | aws | **always 200** | Read `body.error` and `body.code` |
| emergency_number_api | aws_proxy | true status, 200 / 404 / 500 | Read the HTTP status |

> **⚠️ What this means in practice**
>
> Code of the form `if (res.status === 503) retry()` will never fire against the four non-proxy endpoints. The status codes documented per endpoint in §8 are real and meaningful, but for those four they appear **inside the response body**, and the HTTP layer reports success regardless.
>
> Emergency Contacts is the exception because it is on proxy integration, which it needs in order to receive the browser geolocation query parameters that non-proxy integration discards.

The split is why `lambda_function.py` carries two response helpers. It is not a style preference: deployed clients read `response.body.field` directly, and the Data and ML team's aggregator reads `body.organizations`. Serialising the non-proxy body to a string turns every one of those reads into `undefined`, in a different repository, with no build-time warning.

## §8 Endpoint reference

*Request and response shapes read from `lambda_function.py` on `dev` at `96430c6`. Status codes are as the handler sets them; see §7 for which reach the caller.*

### `POST` `/v1/genai/predict_category_api`

*aws · Cognito*

Suggests help categories for a free-text description, ranked, with the full hierarchy path. Called while the requester is still typing.

**Request**

```json
{
  "description": "string, required"
}
```

The handler also accepts the payload as the bare event, a JSON string body, or an object body, to tolerate gateway variation.

**Response 200**

```json
{
  "categories": [
    {
      "category_name": "string",
      "category_number": "3.3.1",
      "hierarchy": "string",
      "confidence": 0.0
    }
  ],
  "token_usage": {
    "total_calls": 0,
    "total_prompt_tokens": 0,
    "total_completion_tokens": 0,
    "total_tokens": 0,
    "calls": []
  }
}
```

**Failure**

| Code | Body | Meaning |
| --- | --- | --- |
| 400 | {"error": "Description is required"} | Missing or empty description |
| 500 | {"error": "<exception text>"} | Unhandled. **Leaks provider and driver detail to the caller**, see §14 R3 |

**An empty `categories` array is ambiguous.** It is returned both when no category fits and when the model provider is unavailable. The web client renders both as "General". This is the mechanism of the August 2026 incident.

### `POST` `/v1/genai/generate_subject_api`

*aws · Cognito*

Produces a short subject line from a request description. Must carry only what the requester stated: no diagnosis, no severity, no invented detail.

**Request**

```json
{
  "description": "string, required"
}
```

**Response 200**

```json
{
  "subject": "string",
  "max_length": 70,
  "description_length": 0
}
```

**Failure**

| Code | Body | Meaning |
| --- | --- | --- |
| 400 | {"error": "Description is required"} | Missing or empty description |
| 500 | {"error": "<exception text>"} | Unhandled. **Leaks exception text**, see §14 R3 |

`max_length` is fixed at 70 characters in the handler and echoed back, so a client need not hardcode it. Output language is currently decided by the model rather than specified, so a non-English description may return an English subject. See §14 R6.

### `POST` `/v1/genai/generate_answer_api`

*aws · Cognito*

Generates guidance for an existing help request, and answers follow-up questions on it. The only service that reads the database.

**Request**

```json
{
  "subject":       "string",
  "description":   "string",
  "user_id":       "string",
  "req_id":        "string",
  "location":      "string, optional",
  "category":      "string, optional",
  "gender":        "string, optional",
  "age":           "optional",
  "conversation_history": [
    {"role": "user"|"assistant",
     "content": "string"}
  ]
}
```

Supply **either** `subject` and `description`, **or** `user_id` and `req_id` to look them up. Several key spellings are accepted for the two identifiers.

**Response 200**

```json
{
  "answer": "string",
  "source": "string",
  "degraded": "string (absent when healthy)"
}
```

`source` says whether the text came from the request row or from the payload. `degraded` appears only when the answer is general rather than tailored, so a client can say so.

**Failure**

| Code | Code field | Meaning | Retry? |
| --- | --- | --- | --- |
| 400 | — | Body not valid JSON, not an object, empty `description` or `subject`, or neither identifier pair supplied | No |
| 404 | — | No request found for the given `user_id` and `req_id` | No |
| 500 | REQUEST_STORE_SCHEMA_MISMATCH | The stored row no longer matches the shape the handler expects | **No**, needs a fix |
| 502 | ANSWER_GENERATION_FAILED | All model providers failed | Yes |
| 502 | ANSWER_EMPTY | Provider answered with no content | Yes |
| 503 | REQUEST_STORE_UNAVAILABLE | Database unreachable. Body carries `"retryable": true` | Yes |

**Conversation history limits**

The transcript arrives from a browser, so nothing about its shape is guaranteed. Entries that are not objects, roles other than `user` and `assistant`, and blank content are dropped rather than passed to the model. **Any turn claiming the `system` role is rejected** and never becomes a system message, so a supplied transcript cannot override the service's own instructions.

| Bound | Value | Reason |
| --- | --- | --- |
| MAX_HISTORY_MESSAGES | 20 | Most recent turns only. The modal caps a person at five questions, so ten messages covers a session; twenty leaves room for a client that counts differently |
| MAX_MESSAGE_CHARS | 4000 | Per message. The modal enforces 250 in the browser, which is a UI convenience and not a limit anyone else is held to |

**There is no session storage anywhere.** The transcript lives in the browser and is re-sent on every call. Refreshing the page loses it. Anything needing durable conversation state is new infrastructure, and storing beneficiary conversations is a privacy and retention decision, not only an engineering one.

### `POST` `/v1/genai/more_organizations_api`

*aws · Cognito*

Returns six organisations relevant to a request, three non-profit and three for-profit. Also invoked directly by the Data and ML microservice; see §10.

**Request**

```json
{
  "description": "string, required",
  "subject":     "string, optional",
  "location":    "string, optional",
  "category":    "string, optional"
}
```

**Response 200**

```json
{
  "organizations": [ /* 6 objects */ ]
}
```

Every object carries all 13 fields in `ORGANIZATION_FIELDS`, always present, empty string when unknown.

**The 13-field contract**

| Fields |
| --- |
| organization_name · org_type · size · rating · location · contact · email · source · web_url · mission · description · relevance · causes |

`rating` is normalised to a 0.0–5.0 scale with one decimal; a score out of 100 is divided by 20 and clamped. `size` is one of small, medium, large.

**Failure**

| Code | Code field | Meaning |
| --- | --- | --- |
| 400 | — | Missing description |
| 502 | ORG_SEARCH_UNAVAILABLE | Every configured provider failed. Body carries `"organizations": []` |
| 500 | — | Unhandled. Body carries `"organizations": []` |

> **⚠️ These results are generated, not looked up**
>
> The organisations are produced by a language model, including the `source` field whose entire purpose is to show an organisation is real. A live invocation returned six organisations with phone numbers in the `555-01xx` block that North America reserves for fiction, addresses at `123 Main St`, and Charity Navigator links with placeholder ids.
>
> **Do not present these as verified contact details.** Grounding them in a real dataset is open work.

### `GET / POST` `/v1/genai/emergency_number_api`

*aws_proxy · Cognito*

Returns the emergency numbers for the caller's country, from a static versioned dataset. No model is on this path. The only endpoint that returns true HTTP status codes.

**Request**

Query string, body, or both; the body is merged over the query string and ignored if malformed. All parameters optional.

```json
lat, lng     browser geolocation
zip, city,
state,
country      textual location
service      e.g. police, ambulance,
             fire, suicide_helpline
language     ISO code, default "en"
```

With no parameters at all, the country is resolved from the caller's IP rather than guessed.

**Response 200**

```json
{
  "services": {
    "<service>": {
      "number": "112",
      "dial_number": "112",
      "display_number": "११२",
      "source": "string",
      "is_fallback": false
    }
  },
  "language": "en",
  "country": "string",
  "match_level": "string",
  "resolved_location": { },
  "client_ip": "string"
}
```

**Failure**

| Code | Body | Meaning |
| --- | --- | --- |
| 404 | {"error": "Emergency services not found"} | Country could not be resolved, or no number exists for it |
| 500 | {"error": "Emergency services lookup failed"} | Unhandled. Detail goes to CloudWatch, not to the caller |

> **⚠️ The client must honour is_fallback**
>
> A number flagged `"is_fallback": true` is the country's general emergency line standing in for a service that is not held for that country. It must be presented as a general emergency number, **never as a dedicated helpline**. Coverage makes this the common case, not an edge case: see §9.

## §9 Service internals

*What happens between the request arriving and the response leaving, for the two services whose behaviour is not obvious from their interface.*

### Classification: the taxonomy is not what its size suggests

`utils/categories.py` holds **717 entries**, and it is tempting to read that as 717 help categories. It is three different kinds of entry sharing one identifier scheme.

| Kind | Count | Example id | Example |
| --- | --- | --- | --- |
| Help categories | **49** | 3.3.1 | Plumbing |
| Form fields | 148 | 1.1.A | Preferred Meal Type |
| Form field options | 520 | 1.1.A.1 | Vegetarian |

About 93 percent of entries are form fields and their permitted answers. Real categories occupy three levels; the fourth is always field options. Any estimate of cost, depth or accuracy built on "717 categories across four levels" is built on the wrong number.

Seven top-level entries: `0` General, `1` Food and Essentials, `2` Clothing Assistance, `3` Housing Assistance, `4` Education and Career Support, `5` Healthcare and Wellness Support, `6` Elderly and Community Assistance. General exists because the form defaults to it.

**Classification descends one level at a time** rather than presenting the whole taxonomy in one prompt. If the description carries elderly or senior context it enters the senior care subtree directly. Otherwise it ranks the top level, takes the leader, fetches its direct children and repeats, stopping at a leaf or when nothing ranks. The hierarchy is not stored as a tree; parent and child are recovered at runtime by matching the dotted identifier prefix. Token usage is accumulated across all levels.

### Known taxonomy gaps

These are gaps in the specification, not defects in classification. In each case the classifier is behaving correctly and the resolution belongs with the Business Analysis team.

| Description | Classified as | Gap |
| --- | --- | --- |
| Homelessness, need for shelter tonight | Looking For Rental | No shelter, homelessness or crisis category exists anywhere |
| Cannot afford medication | Medicine Delivery | Nothing covers affordability |
| General caregiving for an elderly parent | Meal Support | No general caregiving category |

The structure also admits only one classification per request, so a vehicle breakdown that is both a transport need and a financial one resolves to whichever single path ranks higher.

### The prompt layer, and a contradiction inside it

Answer generation is governed by a shared instruction block in `utils/prompts.py`, then a category-specific prompt layered on top. The shared block constrains every answer:

| Constraint | Value |
| --- | --- |
| Length | Two to three short sentences, under 60 words |
| Format | One conversational paragraph. No bullets, no numbered lists |
| Follow-up | Exactly one, one sentence, under 12 words |
| Contact details | **Never output organisation names, phone numbers, addresses or websites** |
| Personalisation | Location, gender, age, subject and description are interpolated where supplied |

> **⚠️ At least eight category prompts instruct the model to do the opposite**
>
> The shared block says never to output phone numbers. The category prompts for emergency assistance, emergency clothing, home repair, three healthcare categories and two senior care categories each instruct the model to **include emergency phone numbers, naming "911 for US, 112 for EU, or location-specific"** as the default.
>
> Two problems follow. The instructions contradict each other, so which wins is left to the model. And a model told to emit "911 for US, 112 for EU, or location-specific" will fall back to one of the two named numbers when it cannot determine the country, which is precisely the cross-border hazard that issue #146 was raised to eliminate. That issue's finding was United States numbers shown to users in India.
>
> The platform already solves this properly. Emergency Contacts serves a researched, human-verified dataset under a hard no-cross-border rule, and the design decision behind it is that **no model is on the emergency number path at all**. The prompt layer routes around that control. Tracked below as R13.

### Emergency contacts: coverage is uneven, and that shapes the contract

The dataset covers **249 countries and territories**. Emergency numbers change perhaps once a decade, and the cost of being wrong is measured in lives, so generation is confined to offline dataset preparation where a person verifies each number and citation before it is committed.

**Since PR #202 the dataset is read from S3**, at `s3://saayam-virginia-public/emergency_contact.json`, with the copy bundled in the deployment package as the fallback. The two are pinned together by a test, so the bundled file is a byte-identical backup rather than a second source. S3 is read once per container on its first request, with a one-second connect and read timeout and a single attempt, so an unreachable S3 costs about a second against the function's three-second budget. An S3 file that does not cover every country the bundled copy covers is rejected and the bundled copy answers, so S3 cannot drop a country's number on its own. When the two differ, the service logs both SHA-256 digests on one line for a CloudWatch metric filter to alert on.

| Service | Countries covered | of 249 |
| --- | --- | --- |
| police | 240 | 96% |
| fire | 238 | 96% |
| ambulance | 236 | 95% |
| general_emergency | 189 | 76% |
| general_emergency_alternate | 26 | 10% |
| traffic_police | 19 | 8% |
| coastguard | 10 | 4% |
| disaster_management | 9 | 4% |
| suicide_helpline | **5** | 2% |
| gendarmerie | 5 | 2% |
| women_helpline | 4 | 2% |
| child_helpline | 2 | 1% |
| gas_leak | 1 | <1% |

**Fallback never crosses a border.** Where a country has no entry for the requested service, the resolver falls back to that country's own general line and flags it. A general line now exists for 189 of 249 countries, and where it does not the resolver falls back again to the police number, present for 240, so fallback still succeeds almost everywhere. Before PR #202 a general line existed for only 15 of 73 countries, so most fallbacks resolved to police; that is now the exception rather than the rule. A service not modelled at all returns nothing rather than a substitute; an unresolvable country returns 404. The original defect behind issue #146 showed United States numbers to users in India, and the principle from that ticket is that missing jurisdiction-specific data must not cross international borders.

The practical consequence is stated in §8: a request for a crisis line resolves to a dedicated number in two countries and to the police number, flagged, everywhere else. Closing that gap needs researched, human-verified numbers with citations for each country. It cannot be closed by generation.

### Location resolution cascade

Latitude and longitude via Nominatim reverse geocoding, then zip, city or state via Nominatim search, then a bare city lookup which matches only if that city is uniquely present in exactly one country, then the caller's IP via ipinfo.io, then an explicit country override which discards finer-grained cross-border matches.

These external calls permit up to 11 seconds in total (3 seconds on ipinfo, 4 on each of two Nominatim requests) against a 3 second function timeout, so one slow upstream on a location needing lookup exceeds the budget. The common path reads the bundled file and makes no external call at all.

## §10 Cross-boundary contracts

*Three things cross a repository boundary. Each can be broken from inside this repository with no build-time warning.*

### The organisation aggregator, in the data repository

`saayam-org-aggregator` in `saayam-for-all/data` invokes More Organizations **directly** with `lambda:Invoke`, not through API Gateway, behind `v1/ml/orgAggregatorList`. It reads:

```
payload["body"]["organizations"]
```

That access path is a contract. Serialising the body to a string, or renaming a field in `ORGANIZATION_FIELDS`, breaks a service in another repository silently. It is pinned on our side by `tests/test_org_search_contract.py`.

Two things to know when working with that team. Its deployed code has been ahead of its repository's default branch, so read the deployed function rather than the repo when diagnosing. And its merge keeps eight columns, dropping `org_type`, `size`, `rating`, `causes`, `description` and `relevance`, which we do return; the Organizations tab displays three of those, so three of its columns cannot populate. That is theirs to change.

The full chain for the Organizations tab is `webapp → v1/ml/orgAggregatorList → saayam-org-aggregator → lambda:Invoke → More_Org_GenAI_Py_v3126`. The tab does not call GenAI directly.

### The request database

Generate Answer is the only service that reads it. Access is **read only**: there is no `INSERT`, `UPDATE` or `DELETE` anywhere in the service. Four tables are joined: `requests`, `req_add_info`, `req_add_info_metadata`, `list_item_metadata`. `users` and `volunteers` are not read.

**The query is built from the live schema, not hardcoded.** `utils/request_db.py` reads `information_schema` once per container and constructs its SQL from what the database actually has. This exists because two renames in three weeks took this endpoint down: `request` became `requests` on 17 August and `req_user_id` became `creator_id` in the same migration, both announced only on a wiki page that nothing routes to, while the DDL repository still described the old names.

A renamed optional column is now projected as `NULL`; a missing join table drops the join, not the answer. What does *not* degrade is the owner predicate: a schema with no recognised owner column fails closed rather than widening to `WHERE req_id = ...`, which would hand any request to anyone holding its id.

> **Standing ask of the database team**
>
> Keep the GenAI role's `SELECT` on `information_schema.columns` and `information_schema.tables` alongside those four tables. Resilience to renames depends entirely on it, and losing it fails quietly rather than loudly.

The PostgreSQL driver is imported **inside** `_lookup_request()`, not at module scope, because `psycopg2` is a compiled C extension and one packaging fault at module scope took all five services down before a line of handler code ran. Only Generate Answer needs a database. This is guarded by `tests/test_import_blast_radius.py`.

### The web client

| Feature | Endpoint |
| --- | --- |
| Category suggestions while writing a request | predict_category_api |
| Subject line generation | generate_subject_api |
| More Information on Request Details | generate_answer_api |
| Emergency Contacts on Request Details | emergency_number_api |

## §11 Configuration and credentials

*One deployment package, five functions, no layers, no VPC. Credentials come from Parameter Store and nowhere else.*

### Credentials

| Parameter | Used by | Read at |
| --- | --- | --- |
| /dev/saayam/GenAI/groq/key | All model-backed services | Module import, once per container |
| /dev/saayam/GenAI/gemini/key | Fallback path | Module import, once per container |

Both are fetched with decryption enabled. Every client is constructed with its key passed explicitly, so neither the Groq SDK nor LangChain falls back to a `GROQ_API_KEY` environment variable. If Parameter Store fails, the key is `None` and the provider is disabled with a log line rather than silently reaching for the environment.

**A consequence worth knowing for rotation:** because the read happens at import, a rotated key is picked up at the next cold start, not immediately. Warm containers keep the old key until they recycle.

> **⚠️ Plaintext keys remain in function environment variables**
>
> Three functions still carry Groq and Gemini keys as environment variables. **No code reads them**, verified across every client construction site. They are leftovers from the Parameter Store migration, they sit where anyone holding `lambda:GetFunctionConfiguration` can read them, and they are outside the rotation, so rotating the parameters does not touch them. They should be deleted and the keys rotated.

### Non-credential configuration

Since PR #202 the Emergency Contacts path reads three environment variables, none of them secret. Defaults apply when they are unset, so the service works without any of them being configured.

| Variable | Default | Purpose |
| --- | --- | --- |
| EMERGENCY_CONTACTS_S3_BUCKET | saayam-virginia-public | Bucket holding the emergency dataset |
| EMERGENCY_CONTACTS_S3_KEY | emergency_contact.json | Object key for the dataset |
| AWS_REGION | us-east-1 | Region for the S3 client |

> **⚠️ Check for superseded variables on the function**
>
> An earlier survey found `EMERGENCY_NUMBERS_BUCKET` and `EMERGENCY_NUMBERS_KEY` set on `emergency_number_api` and read by no code. The new variables use different names, so if the old pair is still present it remains dead, and the new pair may be unset and silently running on defaults. Worth one look at the function's configuration.

### Models

| Where | Model | Temperature | Note |
| --- | --- | --- | --- |
| utils/client.py | openai/gpt-oss-20b | 0.3 | Primary, all services |
| utils/search_orgs.py | openai/gpt-oss-20b | 0.1 | Organisation search overrides |
| services/classification_service.py | openai/gpt-oss-20b | **0.8**, top_p 0.3 | Highest in the system, on the one service whose output is constrained JSON |
| utils/client.py | gemini-2.5-flash | 0.3 | Fallback, GA |
| config/model_routing.json | gpt-oss-20b → 120b → safeguard-20b → gemini-2.5-flash | — | Classification only, since PR #199. `reasoning_effort` low on every Groq entry |

`reasoning_effort="low"` is set on classification's JSON calls. Without it, `gpt-oss` models combine constrained JSON with a long prompt and return empty content on a substantial proportion of calls, reported by Groq as `json_validate_failed`. This is provider behaviour, not preference, and applies wherever constrained output meets the same model family.

### Function configuration

| Function | Handler | Memory | Timeout |
| --- | --- | --- | --- |
| predict_category | predict_category_handler | 512 MB | 10 s |
| generate_subject_genai_pyv311 | generate_subject_handler | 128 MB | 30 s |
| generate_ai_answer_genai_pyv311 | generate_answer_handler | 128 MB | 120 s |
| More_Org_GenAI_Py_v3126 | search_orgs_handler | 512 MB | 30 s |
| emergency_number_api | emergency_contacts_handler | 128 MB | 3 s |

`predict_category` runs Python 3.11 on x86_64 with a 25.2 MB package and no layers. None of the five has a VPC attached, and none sets `SAAYAM_REGION` or `SAAYAM_DB_SCHEMA`, so all default to the Virginia schema.

**Generate Answer's 120 seconds sits behind API Gateway's 29 second integration ceiling**, so anything past 29 seconds returns 504 to the caller while the function keeps running and billing. That one is still open.

Predict Category's timeout was 3 seconds until 24 September and was being reached: its maximum recorded duration across the preceding three months is exactly 3,000 ms, the ceiling rather than a coincidence, alongside a worst-interval success rate of 77.78%. It now runs at 10 seconds, which accommodates a full taxonomy descent plus a cold-start Parameter Store fetch while staying far below the gateway ceiling. Recorded here because the metrics in §12 still cover the period when the limit was 3 seconds.

## §12 Observability and cost

*Since 22 September every model call is counted. Before that, one service of four counted and discarded the result.*

### What is logged

Handlers record the **shape** of each request payload, the sorted key names, and never its content, so health, housing and financial detail about beneficiaries does not enter CloudWatch. Authorization headers are never logged.

Each model-backed service now emits one structured line per request, prefixed `TOKEN_USAGE` followed by JSON, so CloudWatch Logs Insights can aggregate it without a custom parser. Usage is reported to logs rather than added to response shapes, because adding a field to the organisation search body would have been a cross-repository break. The one exception is `predict_category`, which already returned `token_usage` in its response before this work and continues to.

Reasoning and thinking tokens are added back into the completion count on both the LangChain and raw Gemini paths. Without that a reasoning model reads far cheaper than the invoice.

**The measured token figures published alongside this document are an upper bound.** A defect in the LangChain extractor adds reasoning tokens on top of an output count that already contains them, so the three LangChain-backed services, subject generation, answer generation and organisation search, are overstated. Classification uses the raw Groq path and is unaffected. A fix is on a branch awaiting review; the baseline must be regenerated once it lands, and the cost figures reissued.

### Provider limits

The Groq account is on the **free tier**. Limits for `openai/gpt-oss-20b`, read from the console:

| Limit | Value | Binds at |
| --- | --- | --- |
| Requests per minute | 30 | ~5 help requests/min |
| Requests per day | 1,000 | ~166 help requests/day |
| **Tokens per minute** | **8,000** | **~2 help requests/min** |
| Tokens per day | 200,000 | ~58 help requests/day |

Tokens bind before requests do, in both windows. The daily ceiling of roughly 58 help requests is the figure usually quoted, but **the per-minute ceiling of roughly two concurrent help requests is the sharper constraint**: three people filing requests in the same minute is enough to reach it. It arrives as HTTP 429, which no service currently distinguishes from any other failure.

Measured volume is far below both. `predict_category` recorded **278 invocations over three months**, about three a day, with throttles at zero and peak concurrency of three. Cost is not a live problem; the ceiling is a capacity cliff rather than a bill.

### Test suite

**409 tests**, hermetic, with an autouse fixture that fails any unmarked test opening a URL. Markers: `unit`, `contract`, `dataset`, `integration`, and `needs_network` which is excluded from the default run and from CI. Line coverage is **91.18%**, measured by CI on 7 October. It was 68.59% as recently as 22 September; the tests that arrived with the S3 migration and the MCP spike closed the gap.

## §13 Build and deployment

*Two pipelines now exist. One deploys the five functions. The other has never completed a run.*

| Workflow | Added | Deploys to | Status |
| --- | --- | --- | --- |
| deploy_aws_lambda.yml | Jan 2026 | The five functions, by ARN, via a matrix | working |
| python-ci-cd.yml | 11 Sep 2026 | `ai-app-<branch>`, a separate function | never completed |

The original workflow packages the repository into a single zip and updates each of the five functions by ARN. It sets a timeout only where the matrix names one, which today is Generate Answer alone, so memory, handler and the other four timeouts are not overwritten by a deploy and a console change to them persists.

The newer pipeline adds build, Bandit SAST, pytest with coverage, flake8, a code-and-layer split package, and a deploy that creates or updates a function named from `APP_NAME` plus the branch. Both trigger on push to `dev`, so both run on every merge.

> **⚠️ Three things about the newer pipeline that matter to anyone reading its red X**
>
> **It enforces 90% coverage on `dev` and `main`, which is correct.** That is the organisation's standard, set out in the DevSecOps CI/CD proposal: `test` takes code with no approvals and no coverage bar, `dev` requires two reviews and 90% coverage, and `main` is leads only. The gate matches policy, and **as of 7 October the repository meets it**: CI reports 91.18% over 409 tests, and pull requests into `dev` now pass the check that every one of them previously failed. Coverage was 68.59% on 22 September, so this is recent and it can slip back; the gate is worth leaving exactly where it is.
>
> **Its deploy job has never executed.** On a `dev` push the build is cancelled; on a pull request it fails the gate and the deploy is skipped. So `ai-app-dev` has never been created and nothing has been deployed by it. The naming is deliberate rather than accidental: `ai-app-<branch>` implements the branch-per-environment model the DevSecOps standard assumes. It is half-built, not wrong, because no API Gateway stage points at it and no production stage exists.
>
> **Those two facts are connected.** The failing gate is currently the only thing preventing deploys to a function nothing routes to. Fixing the coverage gate without first correcting the target would start shipping to `ai-app-dev`. The target must be fixed first.

Bandit and flake8 both carry `continue-on-error: true`, so the security and lint steps report but cannot fail a build. Action versions are pinned by SHA for one action in one job and floating elsewhere.

**Branch reality:** the newer pipeline treats `test`, `dev` and `main` as environments and maps `main` to a `prod` path. `dev` is current. `test` was last committed to in April 2025 and `main` in December 2025, and `main` still holds the 2024 Flask prototype. Two of the three named environments do not represent the project.

## §14 Risk register

*Everything known and unresolved, ordered by what it would cost if it went wrong. Each is a specific, checkable item rather than a concern.*

**R2 — A failed classification is indistinguishable from an uncategorisable request**  
Both return an empty list, and the client renders both as "General". A total provider outage and a genuinely unclassifiable request produce identical bytes on the wire, and nothing alerts. This is why the August incident ran for weeks before a human noticed. Monitoring that separates the two is a requirement not yet met.

**R3 — Two handlers return raw exception text to the caller**  
`lambda_function.py` lines 237 and 549 return `{"error": str(e)}` on an unhandled exception, which can carry provider and driver detail outward. A comment at line 631 explains why this was removed from a third handler; two were missed, which is why the claim that individual handlers had been hardened was incomplete.

**R4 — Organisation results are generated and presented as real**  
Including the `source` field, whose purpose is to establish that an organisation exists. Until these are grounded in a verified dataset, any consumer presenting them as contact details is publishing fiction to people in difficulty. No decision has been recorded.

**R13 — Category prompts instruct the model to emit emergency numbers**  
Eight category prompts tell the model to include "911 for US, 112 for EU, or location-specific" emergency numbers, while the shared instruction block five lines above forbids outputting phone numbers at all. A model that cannot determine the country falls back to one of the two named defaults, which is the cross-border hazard #146 exists to prevent. Emergency Contacts already solves this from a verified dataset with no model on the path; the prompt layer routes around it. See §9.

**R14 — The new fallback chain reaches only one of four services**  
PR #199 gave classification an ordered, benchmark-backed model chain. `utils/subject_generator.py`, `utils/__init__.py` and `utils/search_orgs.py` still use the original two-step Groq to Gemini pair. Issue #193's acceptance criteria require the chain to be "used by classification, subject generation, answer generation and organisation search", so three of the four remain on the older path with no benchmarked fallback order. Verified on `dev` at `96430c6`.

**R5 — Two unowned routes serve year-old code on the shared quota**  
`predict_categories` and `generate_answer` reach `groqapi`. They are live, authenticated, in this team's namespace, outside this team's deployments, and they consume the same free-tier rate limit the live services depend on.

**R6 — Subject output language is not specified**  
The form accepts twelve languages and classification handles them. Subject generation does not consistently: the prompt does not name an output language, so the model decides. Whether a subject should match the requester's language or always be English so volunteers can triage is a product decision, not a code one.

**R8 — Generate Answer's timeout exceeds the gateway ceiling**  
120 seconds configured against API Gateway's 29 second integration limit. Past 29 seconds the caller receives 504 while the function continues running and billing. This is the mechanism behind the hanging More Information dialog. `psycopg2.connect()` also has no `connect_timeout`, so a hung connect holds the function until its own limit.

**R9 — A 429 is not distinguished from any other failure**  
The per-minute token ceiling binds at roughly two concurrent help requests. When it is reached the provider returns 429, and no service tells that apart from an outage, a bad request or an empty answer. The first time real traffic arrives, the symptom will look like a general failure.

**R10 — Crisis line coverage is 5 of 249 countries**  
PR #202 expanded the dataset from 73 countries to 249, but `suicide_helpline` went from 2 entries to 5, so the share fell from 3% to 2%. Nearly every crisis line request still resolves to a general emergency or police number flagged `is_fallback`. Correct under the no-cross-border rule, but it obliges every client to present a fallback as a general emergency line rather than a dedicated helpline, and that obligation is still not written into any client contract. Tracked in issue #146.

**R11 — Plaintext provider keys in Lambda environment variables**  
Read by no code, outside the rotation, readable by anyone with `lambda:GetFunctionConfiguration`. Deleting them is safe; if any matches the live key it must also be rotated, and hiding it now does not un-expose it.

**R12 — Classification depth in production is unexplained**  
Production logs show a single classification log line per invocation where the hierarchical descent should emit one per level, and local runs showed three. Either the descent terminates after one level, or that is not the hierarchical path. A descent that stops early returns a shallower category without erroring, which is the kind of silent degradation this codebase has been bitten by before. Unresolved, and stated rather than guessed at.

**R1 — Classification's retired Gemini fallback. Resolved 26 September**  
`services/classification_service.py` hardcoded `gemini-2.0-flash`, shut down by Google on 1 June 2026. The next Groq outage does not degrade to Gemini, it degrades to nothing, and an empty category list renders as "General". PR #199 removed it on 26 September. Classification now runs an ordered chain defined in `config/model_routing.json`: `gpt-oss-20b`, then `gpt-oss-120b`, then `gpt-oss-safeguard-20b`, then `gemini-2.5-flash`, which Google lists as current. Kept in the register because the replacement introduced R13 below.

**R7 — Predict Category was hitting its timeout. Resolved 24 September**  
Maximum duration across three months was exactly 3,000 ms against a 3 second limit, with a worst-interval success rate of 77.78%. Classification makes one model call per taxonomy level, so a three-level descent plus a cold-start Parameter Store fetch did not reliably fit. The timeout is now 10 seconds. Kept in the register because the error and duration figures in §12 predate the change, and because whether the success rate recovers is the test of whether the timeout was the whole cause.

## §15 Verification log

*What each claim rests on, so that anything here can be re-checked rather than trusted.*

| Source | What it establishes | Date |
| --- | --- | --- |
| dev @ 96430c6 | Request and response shapes, error codes, taxonomy counts, transcript bounds, model names and temperatures, contract fields, import structure | 24 Sep 2026 |
| genai-api OAS 3 export with API Gateway extensions | Every route, method, integration type, integration response mapping, authorizer and target ARN | 8 Sep 2026 |
| services/emergency_numbers.json | 249 countries, per-service coverage counts, measured after PR #202 | 6 Oct 2026 |
| Groq console | Free tier, rate limits per model, usage and spend by model, API key inventory | 22 Sep 2026 |
| Lambda console, predict_category | Handler, memory, runtime, architecture, package size, layers. Timeout raised to 10 s on 24 Sep, after this reading | 22 Sep 2026 |
| Lambda console, other four functions | Handler, memory, timeout, environment variables. Confirmed unchanged since by the function owner on 24 Sep | 8 Sep 2026 |
| CloudWatch metrics, 3 months | 278 invocations, duration distribution, error count, success rate, throttles, concurrency. **Covers the period when the timeout was 3 s** | 22 Sep 2026 |
| GitHub Actions run 37576730013 | Coverage 91.18%, 409 tests passing, the 90% gate met | 7 Oct 2026 |
| Google Gemini deprecation page | `gemini-2.0-flash` shutdown 1 June 2026; `gemini-2.5-flash` no announced shutdown | 22 Sep 2026 |
| Local merge-tree test run | 327 tests passed with #189 applied to dev; the suite is now 348 | 22 Sep 2026 |

> **⚠️ The oldest input, and what it affects**
>
> The API Gateway export dates from 8 September. Everything derived from it, the route list in §6, the integration types, the authorisation surface in §3 and the response envelope behaviour in §7, has not been re-pulled since. Gateway configuration changes rarely and nothing observed since suggests it has, but it is the one input here over a month old. A fresh export of the seven APIs would re-confirm it.

### Stated as unknown rather than guessed

- **Classification depth in production**, R12. Cause not established.
- **Whether a WAF web ACL is attached.** Resource policies are confirmed absent on all seven APIs. A WAF ACL is the only remaining control that would not appear in these exports. It does rate limiting and filtering, not authentication, so it would not make the unauthenticated route authenticated.
- **Infrastructure cost.** Model spend is currently zero on the free tier, so AWS is the entire bill. Cost Explorer access was not available; Lambda, API Gateway, CloudWatch and S3 figures need someone with billing permissions.
- **Whether the plaintext environment keys match the live key.** Evidence suggests they are revoked: a key taken from that source did not authenticate, and the Groq console shows one key in existence.

---

*Compiled from `saayam-for-all/ai` at `dev` commit `96430c6`, the genai-api OpenAPI 3 export with API Gateway extensions, the AWS Lambda and CloudWatch consoles, the Groq console, and GitHub Actions run history. Figures are reproducible from those sources. Companion to the Saayam Architecture Survey of 8 September 2026, which covers the platform-wide routing, authorisation and function estate this document assumes.*
