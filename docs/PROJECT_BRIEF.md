# Project brief — APIToCode

## Name

APIToCode (`api-to-code`)

## One-line description

Convert a JSON API response into typed models you can use in your project.

## What is the project about?

A code-generation utility that converts JSON examples into typed interfaces and models for common programming languages.

## User problem

Developers manually write data models from API responses and risk missing nested objects, arrays, nullable fields, and optional properties.

## Proposed idea

Paste a JSON response, select a target language and naming style, preview the generated code, and copy or download it.

## Target users

- Frontend and backend developers
- Students learning APIs
- Teams integrating third-party services

## MVP scope

- [ ] Paste or upload a JSON response.
- [ ] Generate TypeScript interfaces and Python models initially.
- [ ] Handle nested objects, arrays, and optional/null fields.
- [ ] Preview and edit generated names.
- [ ] Show assumptions and limitations for ambiguous sample data.

## Out of scope for the first version

- User accounts, cloud sync, and paid plans unless a later issue demonstrates a real need.
- Unreviewed destructive actions or automatic submission of user data.
- Unsupported claims about accuracy, legal compliance, or guaranteed output quality.
- Mandatory third-party AI services where a useful local or manual workflow is possible.

## Proposed technology stack

| TypeScript + React + Vite | interface |
| quicktype-core or equivalent generator library | model generation |
| Prettier | formatting |
| Vitest | language output fixtures |

## Acceptance criteria for the MVP

- A first-time user can understand the purpose and use the core workflow from the documentation.
- Input validation and failure states are clear.
- Output is verified before the application reports success.
- Automated tests cover the main transformation or workflow.
- Privacy-sensitive data is not collected or transmitted without explicit user action.
- Setup instructions are tested on at least one documented development environment.

## First contribution candidates

- **Add JSON validation and input size limits**
- **Build TypeScript interface generation**
- **Create fixtures for nested arrays and nullable fields**

## Project status

Documentation and product definition scaffold. Implementation has not yet been completed. Maintainers should update this section as working features land.
