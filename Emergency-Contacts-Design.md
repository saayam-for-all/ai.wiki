# Emergency Contacts Design

**Version: 1.0**

## Introduction

### 1.1 Purpose

This document specifies the design of the Emergency Contacts service: how a location is resolved to a country, how a number is selected, and the safety constraints that govern both.

### 1.2 Design Principle

Emergency numbers are served from a static, versioned dataset that ships inside the deployment package. No model is on the request path.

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

The dataset covers 73 countries. Coverage is not uniform across services:

| Service | Countries covered |
| --- | --- |
| Police | 73 of 73 |
| Ambulance | 73 of 73 |
| Fire | 73 of 73 |
| General emergency | 15 of 73 |
| Suicide and crisis helpline | 2 of 73 |

### 3.2 Fallback Resolution

Because a general emergency line is held for only 15 countries, general fallback resolves to the country's police number where no general line exists. Police coverage is complete, so fallback succeeds for every country in the dataset.

### 3.3 Consequence for Crisis Requests

A request for a crisis or suicide helpline resolves to a dedicated line in 2 countries. Everywhere else it resolves to the country's general emergency line, flagged as a fallback.

This is correct behaviour under the border constraint, and it places a requirement on the client: a fallback result must be presented as a general emergency line, not as a dedicated crisis helpline. Presenting it otherwise misrepresents what the person is calling.

Extending crisis line coverage requires researched, human verified numbers with citations for each country. It cannot be closed by generation.

## Open Specification Items

| Item | Status |
| --- | --- |
| Extension of the schema to the fuller Indian service list, covering child helpline, cyber crime, disaster management and road accident services | Supplied by the Business Analysis team, not yet modelled |
| Crisis and suicide helpline coverage beyond two countries | Open, requires verified research per country |
