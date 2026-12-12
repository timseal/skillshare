---
name: kissflow-product
description: "Use when answering questions about Kissflow, designing or troubleshooting Kissflow apps and processes, integrating with Kissflow APIs or SDKs, or navigating Kissflow product documentation. Prefer current official Kissflow Community and Developer Documentation sources over memory."
---

# Kissflow Product

Use this skill for Kissflow product, configuration, automation, integration, and
documentation work. Kissflow's terminology and UI change over time, so verify
current behavior against the official sources linked below before giving
version-sensitive instructions.

## Official sources

- Product documentation: <https://community.kissflow.com/category/documentation-section>
- Developer documentation: <https://developers.kissflow.com/>
- Product status: <https://status.kissflow.com/>
- Community search: use the search box on the relevant documentation category
  when the exact article is not known.

The Product Documentation landing page organizes material into:

- Getting started: onboarding, mobile, and developer guide
- User guide: account management, apps, portals, and processes
- Quick references
- Troubleshooting guides
- Product updates and announcements

## How to research a Kissflow question

1. Classify the request as product usage, administration, app building,
   process/workflow design, integration/development, mobile usage, or
   troubleshooting.
2. Start with the matching Product Documentation category. For API, SDK,
   custom UI, or integration questions, start with Developer Documentation.
3. Search for the exact feature and version-specific wording. Follow links
   from the official article rather than relying on search-result summaries.
4. Distinguish documented behavior from an inference. If the official source
   does not establish a detail, say so and identify what should be verified in
   the tenant.
5. Include the source URL and the article title for material claims. Prefer
   concise, actionable steps and call out required permissions, environments,
   prerequisites, and irreversible actions.

## Product areas to keep distinct

- **Apps** are built and deployed using Kissflow's low-code/no-code app
  capabilities. When discussing them, separate app creation, pages or UI,
  data, deployment, settings, and App Store behavior.
- **Processes** represent workflow-driven work. Separate process design,
  workflow stages, forms, permissions/actions, administration, usage, and
  reports.
- **Portals** are a distinct user-facing surface. Do not assume app or process
  permissions automatically describe portal access.
- **Account management** includes account settings, users and groups, user
  provisioning, service accounts, and governance. Identify the administrator
  role needed for each operation.
- **Developer integrations** may involve APIs, SDKs, custom UI components,
  authentication, webhooks or other integration mechanisms. Use the Developer
  Documentation for endpoint, payload, authentication, and rate-limit details;
  never invent them.
- **Mobile** behavior can differ from the web interface. Confirm supported
  features and platform-specific steps in the mobile documentation.

## Answering implementation and integration requests

- First establish the target Kissflow surface: app, process, portal, account,
  or external integration.
- Confirm the identity and authorization model from current developer docs.
  Treat tokens, service accounts, secrets, and tenant identifiers as
  sensitive; keep them out of source, logs, and examples.
- Show request and response examples only when verified against official
  documentation. Use placeholders such as `<account-id>` and
  `<access-token>`.
- Validate inputs, handle non-success responses explicitly, and document
  retries, pagination, webhooks, and idempotency only when the source supports
  those behaviors.
- For changes that affect production workflows, recommend testing in a
  non-production environment and identify migration, rollback, and permission
  implications.

## Troubleshooting workflow

1. Capture the exact symptom, affected tenant, surface, user role, browser or
   mobile platform, and approximate time.
2. Check Kissflow Status for service incidents.
3. Search the Troubleshooting Guide and the relevant product category.
4. Reproduce with the smallest possible app/process and compare permissions,
   configuration, and recent product changes.
5. Separate tenant configuration problems from platform incidents and from
   unsupported or undocumented behavior.
6. Preserve request IDs, timestamps, and sanitized error messages when
   escalating; never share credentials or sensitive business data.

## Response conventions

- Use Kissflow's current terminology from the cited source.
- Do not present remembered UI labels, API paths, limits, or feature
  availability as facts without current documentation.
- If sources conflict, prefer the more specific and newer official article,
  explain the conflict briefly, and link both sources when useful.
- When documentation is inaccessible or incomplete, state the limitation and
  provide a verification path instead of guessing.
