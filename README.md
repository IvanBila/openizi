# OpenIzi API

[![Validate](https://github.com/IvanBila/openizi/actions/workflows/validate.yml/badge.svg)](https://github.com/IvanBila/openizi/actions/workflows/validate.yml)

OpenAPI 3.1 specification for the Millennium bim Open Payments Platform (OpenIzi), Mozambique.
It covers USSD IZI, QRCode SmartIZI, M-Pesa, e-Mola and service payment references.

This is not an official Millennium bim publication.

## Contents

| File                                                                                                 | Purpose                                                      |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| [`openapi.yaml`](openapi.yaml)                                                                       | API specification, with request, response and error examples |
| [`docs/BACKEND_AGENT_PROMPT.md`](docs/BACKEND_AGENT_PROMPT.md)                                       | Prompt for a coding agent that implements the integration    |
| [`docs/BIM_OpenApi_Manual_de_Integracao_V1.0.docx`](docs/BIM_OpenApi_Manual_de_Integracao_V1.0.docx) | The bank's integration manual, v1.0 (2022-05-18, Portuguese) |

The contract codes in this copy of the manual are replaced with `00000000`. Its text is otherwise unchanged.
Where the manual and the live API differ, the specification follows the API and notes the difference.

## Environments

| Environment | Base URL                                                  |
| ----------- | --------------------------------------------------------- |
| Sandbox     | `https://sbopenizi.millenniumbim.co.mz/OpenPaymentBroker` |
| Production  | `https://openizi.millenniumbim.co.mz/OpenPaymentBroker`   |

The manual does not state the production URL. Confirm it with the bank when the live keys are issued.

## Authentication

Every request carries the `Ocp-Apim-Subscription-Key` header and a `contract_code` in the body.
The bank issues both, with a different key for each environment.

## Payment flow

```mermaid
sequenceDiagram
    participant M as Merchant backend
    participant B as OpenIzi
    participant C as Customer
    M->>B: getSession (sessionType P)
    B-->>M: sessionId
    M->>B: doPayment
    B-->>M: transactionID_NEP
    B->>C: Payment request
    C->>B: Approval
    B->>M: POST callbackUrl
    M->>B: getSession (sessionType S)
    B-->>M: sessionId
    M->>B: getPaymentStatus
    B-->>M: paymentStatus P
```

| Operation                       | Session type |
| ------------------------------- | ------------ |
| `doPayment`, `doPaymentSandbox` | `P`          |
| `getPaymentStatus`              | `S`          |
| `cancelTransaction`             | `C`          |
| `registerReference`             | `R`          |

## Integration notes

- A session is valid for one call of one type.
- Business errors return HTTP 200. Only `status: "OK"` is a success.
- `doPayment` returning `OK` means the request was accepted, not that it was paid.
- `todayDate` must be the current date in `Africa/Maputo`.
- `phoneNumber` has 9 digits, without `258`. For SmartIZI, send an empty string.
- One phone number accepts one payment request every 60 seconds per contract.
- The manual describes no signature on notifications. Confirm each one with `getPaymentStatus`.

## Usage

```bash
npx @redocly/cli lint openapi.yaml           # validate
npx @redocly/cli build-docs openapi.yaml     # generate HTML documentation
```

## Credentials

This repository contains no credentials. All identifiers in the examples are placeholders.
Keep keys and contract codes in environment variables or a secret manager, and never commit them.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`SECURITY.md`](SECURITY.md).

## Licence

[MIT](LICENSE), except for the integration manual in `docs/`, which belongs to its respective owner and is not covered by this licence.
