# Wye 2.0 Feature Inventory & Release Scope

**Status:** Release baseline for code/documentation reconciliation  
**Code reference:** `ericann/sf_extension_enterprise` branch `dev`  
**Website reference:** `ericann/WYE` branch `main`  
**Important:** Code-path review is not the same as end-to-end Salesforce validation. Items below must not be described as Sandbox-tested until the corresponding acceptance case has been executed and evidence retained.

## Product definition

Wye is a Salesforce workspace for working across multiple Salesforce Orgs. It combines Org connection and direct access, Salesforce page-level API-name assistance, data/API operations, metadata search, and permission analysis.

## Feature inventory

| Area | Capability | Current implementation scope | Release validation |
|---|---|---|---|
| Org Connection | OAuth 2.0 PKCE | Authorization Code + PKCE, token exchange and refresh flow | Execute Production and Sandbox authorization tests |
| Org Connection | Multi-Org management | Multiple Org connections, active Org switching, remove connection | Test add/switch/remove, including removing active and final Org |
| Org Connection | Alias & Group | Per-Org editable Alias and Group | Test persistence and display across Side Panel and Workspace |
| Org Access | Single Access | Uses the authorized OAuth connection and Salesforce Single Access endpoint to open the Org without another username/password entry in this Wye launch flow | Verify actual redirect/open behavior in a real Org, including session/token expiry |
| Salesforce Page Integration | Show API Name | Uses Salesforce browser cookie session to retrieve record/layout context and display Object/Field API Names on supported record detail pages; supports copy | Test supported Lightning/Classic pages, field layouts, cookie/session behavior and permission failures |
| Permission Analysis | User Access | One or more selected users; effective access for selected Objects/Fields and optional Records | TC-P01 and related cases |
| Permission Analysis | User Compare | Exactly two selected users | TC-P02 |
| Permission Analysis | Resource Exposure | Resolved provider population, Provider × Object matrix and Core Tree Projection for supported Object/Field scope | TC-P03 and provider/coverage evidence |
| Permission Analysis | Record Exposure | Multiple selected records, evaluated using supported sharing/access evidence | TC-P04 and sharing cases |
| Permission Analysis | Audit Export | CSV export and Print/Save PDF based on completed Core analysis results | Verify exported content, scope, coverage and PDF rendering |
| Bulk API 2.0 | Query | Bulk Query jobs and CSV result retrieval | Execute real Query job and inspect all result parts |
| Bulk API 2.0 | Ingest INSERT | CSV-based insert | Verify successful and failed row results |
| Bulk API 2.0 | Ingest UPDATE | CSV-based update; Id required | Verify successful and failed row results |
| Bulk API 2.0 | Ingest UPSERT | UI exposes UPSERT operation, but no separate custom External ID selector is present | Must validate actual Salesforce matching behavior; do not claim arbitrary custom External ID selection |
| Bulk API 2.0 | Ingest DELETE | CSV-based delete; Id required | Verify job and row results |
| Bulk API 2.0 | Ingest HARD DELETE | CSV-based hard delete; Id required and Salesforce permissions/availability apply | Verify with disposable test records and suitable Org permissions |
| Workspace | SOQL | Query and QueryAll; table/JSON result presentation and CSV export | Verify query modes, pagination and exported data |
| Workspace | REST API | GET, POST, PUT, PATCH and DELETE with request params, headers and body | Verify representative read/write requests and error responses |
| Workspace | History | Displays API and Debug WorkContext history from the connected runtime; not a permanent archive | Verify entries and host-disconnect behavior |
| Workspace | Clear Debug Logs | ApexLog cleanup workflow | Verify count/size summary and actual deletion in Sandbox |
| Metadata Search | Search scopes | Objects, Fields, Apex Classes, Apex Triggers, Visualforce Pages/Components, Aura, LWC, Flows, Validation Rules and custom Permission Sets; grouped results and Load more | Test representative metadata types and access-limited results |

## Important scope boundaries

1. **UPSERT:** The current UI does not expose a separate custom External ID field selector. The existence of an UPSERT operation does not prove arbitrary External ID selection. Report the exact behavior observed in the target Org.
2. **Show API Name:** Do not imply support on every Salesforce page. Describe it as supported Salesforce record-detail page contexts; actual coverage must be verified.
3. **Single Access:** This is a direct-open flow based on prior OAuth PKCE authorization, not a bypass of Salesforce authentication, session policies, token validity or user permissions.
4. **Permission Analysis:** Report collection coverage and supported mechanisms. Restriction Rules are outside the current scope. Incomplete collection is not equivalent to No Access.
5. **History:** Current runtime history is not a permanent audit archive.
6. **Security/privacy claims:** Do not publish absolute claims such as “no external servers”, “local processing only” or “no analytics” without rechecking the exact release build, network behavior and current Privacy Policy.

## Public communication map

- **Homepage:** Lead with working across multiple Salesforce Orgs in one workspace. Keep the product name “Wye - Salesforce WorkSpace”; do not replace it with a new product name.
- **Features:** Explain the six areas above with accurate scope and boundaries.
- **Documentation:** Explain how to perform each workflow step by step.
- **Testing & Validation:** Publish only after Sandbox execution. Separate test design from actual results and attach redacted evidence.
- **Chrome Web Store:** Current public listing is still centered on the older permission-tree/sidebar positioning. Replace it for the 2.0 release with the Org/workspace story, then Permission Analysis and supported operations. Do not retain unsupported claims such as “full support” for all Bulk API Ingest behavior or absolute privacy guarantees.
- **Release notes:** Identify the release version, build/commit, changed capabilities, known limitations and validation status.

## Release gates

- [ ] Production and Sandbox OAuth PKCE authorization tested.
- [ ] Multi-Org Alias/Group, switching and removal tested.
- [ ] Single Access direct-open tested in a real Org.
- [ ] Show API Name tested on supported record detail pages.
- [ ] Four Permission scenarios executed against the prepared Sandbox dataset.
- [ ] Permission CSV and PDF exports inspected.
- [ ] Bulk Query executed and result CSVs inspected.
- [ ] INSERT, UPDATE, UPSERT, DELETE and HARD DELETE behavior recorded separately; UPSERT limitation explicitly documented.
- [ ] SOQL Query/QueryAll, REST methods, History and Clear Debug Logs tested.
- [ ] Metadata Search representative scopes tested.
- [ ] Chrome extension package installed and smoke-tested from the release candidate.
- [ ] Privacy Policy rechecked against the exact release build.
- [ ] English and Chinese website pages reconciled with the final code and test results.
- [ ] Chrome Web Store listing and screenshots updated for 2.0.
- [ ] Public Validation Report published with actual outcomes, evidence and known limitations.

## Evidence policy

A feature is **code-reviewed** when its implementation path has been inspected. It is **automated-tested** only when a relevant automated test has passed. It is **Sandbox-validated** only when the workflow has been executed against Salesforce and its actual result/evidence has been recorded. These statuses must remain distinct in public release material.
