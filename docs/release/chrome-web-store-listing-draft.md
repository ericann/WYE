# Chrome Web Store — Wye 2.0 Listing Draft

**Listing name:** Wye - Salesforce WorkSpace  
**Status:** Draft for review; do not submit until the 2.0 release candidate and Privacy Policy have been validated.  
**Language:** English

## Short description

Work across Salesforce Orgs: connect, open, query, use APIs, manage data and investigate access.

## Full description

# Wye - Salesforce WorkSpace

Work across multiple Salesforce Orgs in one workspace.

Connect your Production, Sandbox, Developer and client Orgs. Organize each connection with an alias and group, open an authorized Org directly, and use the tools you need without repeatedly navigating between separate working environments.

## Connect and access Salesforce Orgs

- Authorize Salesforce Orgs with OAuth 2.0 PKCE.
- Manage multiple Org connections in one place.
- Set an alias and group for each connected Org.
- Switch the active Org or select a specific Workspace execution target.
- Use Single Access to open an authorized Salesforce Org directly after OAuth authorization, without entering the Org username and password again in this Wye launch flow.

Salesforce session policies, token validity and the permissions of the connected user still apply.

## Work with Salesforce data and APIs

- **SOQL:** Build and run SOQL Query and QueryAll requests; review results in table or JSON form and export CSV.
- **REST API:** Send GET, POST, PUT, PATCH and DELETE requests with configurable parameters, headers and request bodies.
- **Bulk API 2.0 Query:** Run bulk queries and retrieve CSV result files.
- **Bulk API 2.0 Ingest:** Submit CSV files for INSERT, UPDATE, UPSERT, DELETE and HARD DELETE operations. Review Salesforce Job status and row-level results.

The current Ingest interface does not provide a separate custom External ID field selector for UPSERT. Verify the matching behavior required by your Salesforce Org before relying on UPSERT for a particular data model.

## Investigate Salesforce permissions

Wye provides four independent Permission Analysis scenarios:

- **User Access:** Investigate access for one or more selected users.
- **User Compare:** Compare the access of exactly two selected users.
- **Resource Exposure:** Review the resolved provider population and supported Object- and Field-level access exposure.
- **Record Exposure:** Investigate multiple selected records using supported sharing and access evidence.

Review results through Overview, Matrix, List and Tree presentations. Completed analyses can be exported as CSV or printed/saved as PDF. Collection coverage and supported scope are part of the result; incomplete collection must not be interpreted as proof of No Access.

## Find Salesforce metadata

Search Objects, Fields, Apex Classes and Triggers, Visualforce Pages and Components, Aura Components, Lightning Web Components, Flows, Validation Rules and custom Permission Sets. Results are grouped by metadata type and support Load more.

## Work in the Salesforce page

On supported Salesforce record detail pages, Show API Name displays Object and Field API Names alongside their labels. Copy an API Name when building queries, working with integrations or reviewing metadata.

## Workspace utilities

- Review execution History for API and Debug WorkContexts in the connected runtime.
- Clear Apex Debug Logs in the selected Org.

History is a view of the current connected runtime, not a permanent archive.

## Built for Salesforce professionals

Wye brings together workflows used by Salesforce administrators, developers and independent consultants who work across multiple Orgs, investigate access, query data and use Salesforce APIs.

Wye operates with the authorization and permissions of the connected Salesforce user. It does not bypass Salesforce access controls. Review the [Wye Privacy Policy](https://github.com/ericann/WYE/blob/main/Privacy%20Policy.md) for information about data handling.

## Learn more

- Website: https://ericann.github.io/WYE/
- Features: https://ericann.github.io/WYE/features.html
- Documentation: https://ericann.github.io/WYE/documentation.html

---

## Store asset checklist

- [ ] Capture actual Wye 2.0 screenshots from the release candidate; do not use mock or illustrative UI.
- [ ] Show Org list with aliases/groups and the Single Access flow.
- [ ] Show Workspace with the selected Org context, SOQL and REST API.
- [ ] Show Bulk API 2.0 Query/Ingest with a clear note that job results must be checked.
- [ ] Show the four Permission Analysis scenario cards and one representative result.
- [ ] Show Show API Name on a real supported Salesforce record detail page using a test Org.
- [ ] Confirm every screenshot is free of customer data, real usernames, Org IDs, tokens and sensitive record details.
- [ ] Recheck all privacy and security statements against the exact release package and current Privacy Policy.
- [ ] Confirm the listing description, screenshots, permissions and privacy declarations agree with the submitted package.
