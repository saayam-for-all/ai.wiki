# GenAI Services Specification

**Version: 1.0**

## Introduction

### 1.1 Purpose

This document specifies the five services that make up the Generative AI microservice: what each one accepts, what it returns, where it sits in the help request flow, and what it depends on.

### 1.2 Deployment Model

All five services are built from a single source package and deployed as five independent AWS Lambda functions in `us-east-1`. They are exposed through the shared API Gateway under the `v1/genai` base path, and every endpoint is authenticated through Cognito.

Services are separated at the function boundary so that memory, timeout and failure are isolated per service. Dependencies used by only one service, such as the PostgreSQL driver, are imported inside the function that needs them rather than at module scope, so that a packaging fault in one dependency cannot take the other four services down.

## Service Specifications

### 2.1 Predict Category

**Purpose.** Suggest help categories for a request while the requester is still writing it.

**Invoked by.** The web client, on the Create Help Request form.

| Item | Specification |
| --- | --- |
| Input | Request description, free text, any of the twelve supported languages |
| Output | Ranked categories, each with a confidence score and its full hierarchy path |
| Processing | Hierarchical descent over the help taxonomy, one constrained model call per level |
| Dependencies | Model provider, Parameter Store |

Design detail is in Help Request Classification Design.

### 2.2 Generate Subject

**Purpose.** Produce a short subject line for a help request from its description.

**Invoked by.** The web client, on the Create Help Request form.

| Item | Specification |
| --- | --- |
| Input | Request description |
| Output | A single subject line within a fixed length limit |
| Processing | One model call through LangChain chat models |
| Dependencies | Model provider, Parameter Store |

The subject must carry only what the requester stated. It must not add a diagnosis, a severity or an instruction that was not in the description.

### 2.3 Generate Answer

**Purpose.** Generate guidance for an existing help request, and answer follow-up questions on it.

**Invoked by.** The web client, from the More Information control on the Request Details page.

| Item | Specification |
| --- | --- |
| Input | Request identifier or request text, optional conversation history, optional category, location, gender and age |
| Output | Generated guidance, with its source |
| Processing | Assemble context, then one model call; multi-turn conversations answer the pending question rather than restating the request |
| Dependencies | Model provider, Parameter Store, Aurora PostgreSQL |

This is the only service that reads the database. Access is read only, limited to the request tables, and the query is built from the live schema rather than from hardcoded table and column names, because those tables have been renamed twice during the life of this service.

Any turn in a supplied conversation history that claims the system role is rejected rather than trusted.

### 2.4 More Organizations

**Purpose.** Return organisations relevant to a help request.

**Invoked by.** The Data and ML microservice, which calls this function directly rather than through API Gateway, behind its own `orgAggregatorList` endpoint.

| Item | Specification |
| --- | --- |
| Input | Request context |
| Output | Six organisations, three non-profit and three for-profit, each carrying every field in the agreed contract |
| Processing | One model call, constrained to the organisation schema |
| Dependencies | Model provider, Parameter Store |

The consuming service reads `body.organizations` on the returned payload. That access path and the field names within it form a cross-repository contract: renaming a field or serialising the body breaks a service in another repository with no build-time warning.

Results are currently generated rather than looked up in a verified dataset. Grounding them in real organisation data is open work, and until it is done the results are not to be presented as verified contact details.

### 2.5 Emergency Contacts

**Purpose.** Return the emergency numbers for the requester's country.

**Invoked by.** The web client, from the Request Details page, which sends browser geolocation.

| Item | Specification |
| --- | --- |
| Input | Coordinates, or a location string, plus the requested service and language |
| Output | Emergency numbers in dialable and display form, with the source and a fallback flag |
| Processing | Resolve location to country, then look up a versioned dataset. No model call is on this path |
| Dependencies | Versioned dataset in S3, with the bundled copy as fallback; geocoding services when the caller sends no coordinates |

Design detail is in Emergency Contacts Design.

## Integration Requirements

### 3.1 Response Shape

Four services use non-proxy API Gateway integration and return an object under `body`. Emergency Contacts uses proxy integration and returns a serialised string, because it needs the query parameters that carry browser geolocation, which non-proxy integration discards.

Under non-proxy integration API Gateway does not carry the HTTP status the handler returned. Consumers of those four services must therefore determine success from the response body rather than from the status code.

### 3.2 Client Branch

The deployed web client is the `test` branch of the front end repository, not `main`. The two branches list different endpoint sets, and only `test` corresponds to what is in front of users. Client behaviour must be verified against `test`.

### 3.3 Credentials

Model provider credentials are read from AWS Systems Manager Parameter Store at container start with decryption enabled. Credentials must not be held in function environment variables or in source.

### 3.4 Model Providers

A primary provider serves all model-backed services, with automatic fallback to a secondary provider on failure. Structured responses are produced with constrained output so that they can be parsed by code rather than by string matching.

### 3.5 Error Semantics

Error responses must distinguish between:

| Condition | Meaning to the caller |
| --- | --- |
| Client fault | The request was malformed. Retrying unchanged will not help |
| Provider outage | The model provider did not answer. Retryable |
| Data store unavailable | The request store could not be read. Retryable |
| Schema mismatch | The database no longer matches what the query expects. Not retryable, needs a fix |

A failure must never be returned in the shape of a successful answer, and an error response must not carry provider or driver detail to the caller.
