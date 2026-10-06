# Emergency Contacts Design

**Version: 1.0**

## Introduction

### 1.1 Purpose

This document specifies the design of the Emergency Contacts service: how a location is resolved to a country, how a number is selected, and the safety constraints that govern both.

### 1.2 Design Principle

Emergency numbers are served from a versioned dataset held in S3, with a byte-identical copy bundled in the deployment package as the fallback. No model is on the request path.

Emergency numbers change rarely, across a bounded set of countries, and the cost of returning a wrong one is measured in lives. A generated number carries the same authority as a researched one to the person reading it, and will be dialled. Generation is therefore confined to offline dataset preparation, where a person verifies each number and its citation before it is committed.

The accepted consequence is that changing a number requires a code change and a deployment.

## Functional Requirements

### 2.1 Location Resolution

- The service shall accept browser geolocation coordinates where the client can supply them.
- Where coordinates are not supplied, the service shall resolve a location string or the caller's network address to a country.
- Where no country can be determined, the service shall return not found rather than a default.

Because browser geolocation arrives as query parameters, this endpoint uses proxy integration. The four other GenAI endpoints use non-proxy integration, which discards query parameters.

### 2.2 Number Selection

- The service shall return the requested emergency service for the resolved country.
- Where the requested service is not held for that country, the service shall fall back to that country's own general emergency line, and shall mark the result as a fallback.
- Where no substitute exists within that country, the service shall return no number.

**Fallback shall never cross an international border.** A number from another jurisdiction is not a degraded answer; it is a wrong answer that is indistinguishable from a right one. This requirement exists because an earlier defect returned United States numbers to users in India.

### 2.3 Presentation

- Numbers shall be returned in a dialable form, meaning digits and dialling characters only, suitable for a `tel:` link.
- A display form shall be returned alongside, rendered in the numerals of the requested language.
- Each number shall carry its source, and a flag indicating whether it is the requested service or a fallback.

## Dataset Specification

### 3.1 Coverage

The dataset covers 249 countries and territories. Coverage is not uniform across services:

| Service | Countries covered | Share |
| --- | ---: | ---: |
| `police` | 240 | 96% |
| `fire` | 238 | 96% |
| `ambulance` | 236 | 95% |
| `general_emergency` | 189 | 76% |
| `general_emergency_alternate` | 26 | 10% |
| `traffic_police` | 19 | 8% |
| `coastguard` | 10 | 4% |
| `disaster_management` | 9 | 4% |
| `suicide_helpline` | **5** | 2% |
| `gendarmerie` | 5 | 2% |
| `women_helpline` | 4 | 2% |
| `child_helpline` | 2 | 1% |
| `gas_leak` | 1 | <1% |

### 3.2 Source of the Dataset

- The service shall read the dataset from S3 at `s3://saayam-virginia-public/emergency_contact.json`, overridable by environment variable.
- The copy bundled in the deployment package shall be a byte-identical backup, pinned to the S3 object by a test, and shall answer whenever S3 cannot be read.
- An S3 object that does not cover every country the bundled copy covers shall be rejected and treated as unreadable, so S3 cannot remove a country's number on its own.
- Where the two differ, the service shall log both SHA-256 digests on a single line so the divergence can be alerted on.
- S3 shall be read once per container, on its first request, within a budget that leaves the function able to answer from the bundled copy if S3 is unreachable.

### 3.3 Fallback Resolution

A general emergency line is held for 189 of 249 countries. Where none exists, general fallback resolves to the country's police number, present for 240, so fallback succeeds for almost every country in the dataset. Before the S3 migration a general line existed for only 15 of 73 countries and most fallbacks resolved to police; that is now the exception rather than the rule.

### 3.4 Consequence for Crisis Requests

A request for a crisis or suicide helpline resolves to a dedicated line in 5 countries. Everywhere else it resolves to the country's general emergency line, flagged as a fallback. The dataset expansion from 73 countries to 249 did not improve this: crisis line coverage went from 2 entries to 5, so its share fell from 3% to 2%.

This is correct behaviour under the border constraint, and it places a requirement on the client: a fallback result must be presented as a general emergency line, not as a dedicated crisis helpline. Presenting it otherwise misrepresents what the person is calling.

Extending crisis line coverage requires researched, human verified numbers with citations for each country. It cannot be closed by generation.

## Open Specification Items

| Item | Status |
| --- | --- |
| Extension of the schema to the fuller Indian service list, covering child helpline, cyber crime, disaster management and road accident services | Supplied by the Business Analysis team, not yet modelled |
| Crisis and suicide helpline coverage beyond two countries | Open, requires verified research per country |
