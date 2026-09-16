# Help Request Classification Design

**Version: 1.0**

## Introduction

### 1.1 Purpose

This document specifies the design of help request classification: the structure of the help taxonomy, how a free text description is resolved against it, and the constraints that design places on the rest of the system.

### 1.2 Source of Truth

The taxonomy is owned by the Business Analysis team and defined by two documents:

- *Help Request Categories For 1.0 MVP*, which describes each category, and what volunteers may and may not do within it
- *1.0 MVP Help Categories Use Cases*, which gives the form fields, options and input types for each category

The microservice encodes that specification in `utils/categories.py`. Where the encoding and the specification disagree, the specification is correct and the encoding requires amendment.

## Taxonomy Structure

### 2.1 Composition

The encoded taxonomy holds 717 entries. These are not 717 help categories. They are three different kinds of entry sharing one identifier scheme:

| Kind | Count | Example identifier | Example |
| --- | --- | --- | --- |
| Help categories | 49 | `3.3.1` | Plumbing |
| Form fields | 148 | `1.1.A` | Preferred Meal Type |
| Form field options | 520 | `1.1.A.1` | Vegetarian |

Approximately 93 percent of entries are form fields and their permitted answers rather than categories. Help categories occupy three levels; the fourth level is always field options.

Any estimate of classification cost, depth or accuracy that treats the taxonomy as 717 categories across four levels is derived from the wrong figure.

### 2.2 Top Level

Seven top level entries: the six categories in the specification, plus General.

| ID | Category |
| --- | --- |
| `0` | General |
| `1` | Food and Essentials |
| `2` | Clothing Assistance |
| `3` | Housing Assistance |
| `4` | Education and Career Support |
| `5` | Healthcare and Wellness Support |
| `6` | Elderly and Community Assistance |

General exists because the help request form defaults to it. Where a requester leaves the default in place, classification proposes better options and the requester makes the final choice.

### 2.3 Hierarchy Representation

The hierarchy is not stored as a tree. Parent and child relationships are recovered at runtime by matching the dotted identifier prefix across all entries, at every level of every request.

## Classification Design

### 3.1 Descent Requirements

- Classification shall proceed one level at a time rather than presenting the full taxonomy in a single prompt.
- At each level, the model shall rank only the direct children of the chosen parent.
- Descent shall stop at a leaf category, or where nothing ranks.
- Where a description carries elderly or senior context, classification shall enter the senior care subtree directly.
- Token usage shall be accumulated across all levels and reported in the response.

### 3.2 Output Constraints

Ranking responses shall be produced with constrained JSON output so that they are parsed as data rather than as text.

With the current model family, constrained JSON combined with a long prompt requires a low reasoning effort setting; without it, the provider returns empty content on a substantial proportion of calls. This is a provider behaviour rather than a design preference, and applies wherever constrained output is used against the same model family.

### 3.3 Language Support

Classification shall accept descriptions in each of the twelve languages offered by the help request form, and shall classify them against the same taxonomy without translation into English first.

### 3.4 Failure Behaviour

Where classification cannot determine a category it returns an empty result rather than a guess.

An empty result is currently indistinguishable at the interface from a provider outage, because both return no categories, and the web client renders both as General. Monitoring that separates the two conditions is a requirement not yet met, and its absence is what allowed an extended period in which all requests were categorised as General to go undetected.

## Known Specification Gaps

The following are gaps in the taxonomy itself rather than defects in classification. They are recorded here because classification is behaving correctly in each case and the resolution belongs with the Business Analysis team.

| Description | Classified as | Gap |
| --- | --- | --- |
| Homelessness, need for emergency shelter | Looking For Rental | No shelter, homelessness or crisis category exists |
| Inability to afford medication | Medicine Delivery | No category covers affordability of medication |
| General caregiving for an elderly parent | Meal Support | No general caregiving category |

The structure also admits only one classification per request. A request that genuinely spans two categories, such as a vehicle breakdown that is both a transport need and a financial one, is resolved into whichever single path ranks higher.
