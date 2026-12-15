# Oracle CX Product Interview Questions & Answers

A comprehensive study guide covering **Oracle Visual Builder (VBCS)**, **Oracle Integration Cloud (OIC)**, **Oracle Fusion CX**, and **Redwood / VB Studio**.

## Table of Contents
- [VBCS — Set 1](#vbcs--set-1)
- [VBCS — Set 2](#vbcs--set-2)
- [OIC — Set 1](#oic--set-1)
- [OIC — Set 2](#oic--set-2)
- [Oracle Fusion CX — Set 1](#oracle-fusion-cx--set-1)
- [Oracle Fusion CX — Set 2](#oracle-fusion-cx--set-2)
- [Redwood & VB Studio](#redwood--vb-studio)

---

## VBCS — Set 1

### 1. What is the difference between SDP and ADP?

| Feature | Service Data Provider (SDP) | Array Data Provider (ADP) |
| :--- | :--- | :--- |
| **Data Source** | Bound directly to a REST endpoint or Business Object. | Bound to an in-memory JavaScript array variable. |
| **Fetch Behavior** | Automatically fetches data when bound to a UI component; supports built-in server-side pagination, sorting, and filtering. | Must be populated manually via an Action Chain (`Call REST` → `Assign Variable`). |
| **Data Manipulation** | Read-only from the UI perspective; modifying rows requires firing REST calls and refreshing the SDP. | Full client-side manipulation (add, update, delete, sort, filter rows in memory without server round-trips). |
| **Best Use Case** | Large datasets, read-only tables, or LOVs needing lazy loading / scroll pagination. | Editable tables, small/medium datasets, multi-select operations, or data combined from multiple endpoints. |

### 2. Types of event listeners available in VBCS
* **Lifecycle Events:** `vbEnter`, `vbBeforeEnter`, `vbBeforeExit`, `vbExit`, `vbAfterNavigate`.
* **Component Events:** UI triggers such as `ojAction` (button click), `valueChanged`, `selectedChanged`, `ojBeforeRowEdit`.
* **Variable Events:** `onValueChanged` (fires whenever a tracked variable's value changes).
* **Custom Events:** User-defined events dispatched via the **Fire Event** action across pages, flows, or fragments.
* **Notification Events:** `vbNotification` (displays global toast/banner messages).

### 3. What are Business Objects (BO) in VBCS?
Business Objects are database tables hosted in VBCS's embedded Oracle Database (or a connected Bring-Your-Own-Database / ATP schema) that automatically expose standard REST CRUD endpoints (`GET`, `POST`, `PATCH`, `DELETE`), relationships, security policies, and server-side business logic.

### 4. Which fields are created automatically when you create a Business Object?
Every new Business Object automatically generates five system fields:
* `id` (Primary Key, auto-incremented number)
* `creationDate` (Timestamp)
* `lastUpdateDate` (Timestamp)
* `createdBy` (User string)
* `lastUpdatedBy` (User string)
*(Additionally, `versionNumber` is managed internally for optimistic concurrency/locking.)*

### 5. What are Business Rules (Business Object context)?
Server-side Groovy-based logic attached to a Business Object to enforce data integrity and automate backend tasks:
* **Object Triggers:** Before/After Insert, Update, Delete.
* **Field Triggers:** Fire when a specific field's value changes.
* **Object & Field Validators:** Prevent invalid commits.
* **Object Functions:** Reusable Groovy methods callable via REST or other triggers.

### 6. What is the difference between Staging and Publishing?
* **Staging:** Deploys the app to a temporary test URL with a separate staging database schema to verify functionality and UAT. You can overwrite/re-stage the same version repeatedly.
* **Publishing:** Promotes the staged app to the **Live** production URL with its own live database schema. Once published, that version becomes **read-only**; any further changes require creating a new application version.

### 7. What are Business Rules (UI / Redwood context)?
In **Visual Builder Studio (VBS) / Redwood Extensions**, **Business Rules** define conditional UI behavior—showing, hiding, making fields required or read-only, setting default values, or switching layouts based on user roles and record values—without writing custom code.

### 8. What is an Action Chain?
A sequence of client-side logic triggered by an Event Listener. It orchestrates actions such as calling REST endpoints, assigning variables, firing notifications, calling JavaScript functions, navigating between pages, and handling errors.

### 9. What are the different types of variables available?
* **By Scope (broadest to narrowest):** Application → Flow → Page → Fragment → Action Chain.
* **By Data Type:** Primitives (`String`, `Number`, `Boolean`, `Date`), Complex (`Object`, `Array`, `Any`), and Data Providers (`ServiceDataProvider`, `ArrayDataProvider`, `BufferingDataProvider`, `MultiServiceDataProvider`).

### 10. What is DCS?
**Digital Customer Service (DCS)** is Oracle's prebuilt, extensible VBCS reference application template that allows organizations to launch self-service customer portals connected to Oracle Fusion Service (enabling customers to search Knowledge articles, log/track Service Requests, and self-register).

### 11. What is Dynamic Form / Dynamic Table? What are Layouts?
* **Dynamic Form / Dynamic Table:** Metadata-driven Oracle JET components (`oj-dynamic-form`, `oj-dynamic-table`) bound to a REST service or BO metadata. Instead of hardcoding fields/columns in HTML, they render UI dynamically at runtime based on rules.
* **Layouts:** Definitions inside a dynamic component's **Rule Set** that specify *which* fields/columns appear, their order, custom templates, and read-only/required states under specific runtime conditions.

### 12. What is a Proxy User (IDCS Self-Service Registration / Service Connection)?
A dedicated service/integration user account configured in IDCS/Fusion with minimal required privileges.
* **In DCS Self-Service Registration:** Anonymous users cannot directly invoke Fusion REST APIs to create contacts/accounts, so VBCS routes those calls through an authenticated **Proxy User**.
* **In Service Connections:** A **Fixed Credential / Proxy User** allows VBCS to authenticate to a backend REST API using a single shared service account rather than propagating each end user's individual credentials.

### 13. What is a Custom Component and what files get created?
A reusable Oracle JET Web Component (Composite Component Architecture / CCA) created under `resources/components/<component-name>`. Creating one generates:
* `component.json` (metadata: properties, methods, events, slots)
* `<name>-view.html` (HTML template)
* `<name>-viewModel.js` (JavaScript logic)
* `<name>-styles.css` (component-scoped styling)
* `loader.js` (registers the component with Oracle JET)
* `resources/nls/` (translation strings)

### 14. Advantages and disadvantages of Dynamic Components
* **Advantages:** Low-code maintenance, automatic metadata sync with Fusion REST endpoints, role/condition-based layouts without duplicating pages, upgrade-safe in VBS extensions.
* **Disadvantages:** Higher learning curve (Rule Sets, templates, metadata overrides), less granular pixel-level HTML control than standard JET components, and slightly higher initial metadata fetch overhead (`/describe` calls).

### 15. Scenario based on Flows (with examples)
Flows group logically related pages into a modular navigation unit with shared Flow-scoped variables and navigation rules.
* **Example 1 (Multi-step Checkout / Onboarding):** A `checkout-flow` contains `cart-page` → `shipping-page` → `payment-page` → `confirmation-page`. Cart items live in a **Flow variable**, persisting across pages and automatically clearing when the user exits the flow.
* **Example 2 (Master-Detail Module):** An `orders-flow` holds `orders-list` and `order-detail` pages, reusable inside different parent shells or tabs.

### 16. How will you set up Sales REST endpoints?
1. Open **Service Connections** → **+ Service Connection** → **Select from Catalog** (if VBCS is paired with Oracle Cloud Applications) OR **Define by Specification** using the Fusion REST `/describe` URL (e.g., `https://<host>/crmRestApi/resources/latest/opportunities/describe`).
2. Configure the **Backend** (`Oracle Cloud Applications`) and authentication (`Oracle Cloud Account` for SSO/identity propagation, OAuth 2.0, or Basic Auth).
3. Select the required endpoints (`GET`, `POST`, `PATCH`, `DELETE`) and verify them in the **Test** tab.

### 17. If there are 2 million records for a REST endpoint, how will you fetch and show them in a table?
Never load 2 million rows into an ADP—it will crash the browser memory and time out. Instead:
1. Use a **Service Data Provider (SDP)** backed by a REST endpoint supporting server-side pagination (`limit`, `offset`, `totalResults`).
2. Set `scroll-policy="loadMoreOnScroll"` and `scroll-policy-options.fetch-size="25"` (or `50`) on `oj-table`.
3. Enforce **mandatory search/filter criteria** (`q` parameter or `filterCriterion`) so users narrow down the dataset before querying.
4. Use the REST `fields` query parameter (projection) to return only the columns displayed in the table.

---

## VBCS — Set 2

### 1. Why is VBCS needed?
VBCS provides a visual, low-code platform built on open standards (Oracle JET, HTML5, CSS3, JavaScript, REST) to build standalone web/mobile apps and natively extend Oracle Fusion Cloud SaaS (Redwood UI) with built-in SSO, responsive layouts, and CI/CD via VB Studio.

### 2. Different components I have worked with
Common production stack: `oj-table`, `oj-list-view`, `oj-form-layout`, `oj-input-text`, `oj-select-single`, `oj-combobox-one`, `oj-input-date`, `oj-dialog`, `oj-popup`, `oj-button`, `oj-tab-bar`, `oj-switcher`, `oj-chart`, `oj-file-picker`, `oj-validation-group`, `oj-dynamic-form`, `oj-dynamic-table`, and `oj-vb-fragment`.

### 3. Proxy users / Proxy option (Service Connection)
In a Service Connection's **Connection Type**, **"Always Use Proxy"** routes calls through the VBCS backend proxy server to bypass browser **CORS** restrictions and hide credentials/tokens from the browser network tab (whereas **Direct** bypasses the proxy when CORS is enabled on the target server).

### 4. Dynamic table: how created, how data is stored/passed
* **Creation:** Drag `Dynamic Table` onto the canvas → bind via Quick Start to a REST endpoint/BO → choose fields → VBCS creates a default Rule Set and Layout.
* **Data Flow:** Data is automatically fetched via an underlying **SDP** (or a custom ADP passed to the `data` attribute). Row context (`$current.row`, `$current.data`) is passed into custom cell templates, and dynamic layouts read metadata from the service's `/describe` schema.

### 5. Through what ways can you store data in VBCS?
1. **Business Objects** (embedded DB or external ATP schema)
2. **External Databases / SaaS** via REST APIs (ORDS, OIC, Fusion REST)
3. **Client-Side Persistence:** Persisted Variables (`history`, `device`, `session`), browser `localStorage` / `sessionStorage`, or `IndexedDB` (for offline PWA caching).

### 6. What is PWA?
**Progressive Web App** — a web app that behaves like a native mobile/desktop app. Enabling PWA in VBCS (Web App Settings → PWA) generates a `manifest.json` and Service Worker, allowing users to install the app to their home screen, cache static assets/offline data, and access device APIs (camera, geolocation) without App Store deployment.

### 7. How to have Role-based conditions
* **UI Level:** Bind `oj-bind-if` or component `disabled`/`readonly` properties to `$application.user.roles`:
  ```html
  <oj-bind-if test="[[ $application.user.roles.includes('SALES_MANAGER') ]]">
    <!-- Manager-only UI -->
  </oj-bind-if>
  ```
* **VBS / Redwood Business Rules:** Use the built-in condition `User Roles` contains `<Role Code>`.
* **Page/Flow/BO Level:** Configure **Security** tabs directly to allow/restrict access by Application Role.

### 8. Options in Service Connections
* **Connection Type:** Dynamic (CORS-aware), Always Use Proxy, Direct.
* **Authentication:** Oracle Cloud Account, Basic, OAuth 2.0 (User Assertion, Client Credentials, Authorization Code, Resource Owner), Oracle Integration, Custom/Static Headers, None.
* **Configuration Tabs:** Servers (Base URL, Server Variables), Endpoints, Transforms, Static/Dynamic Headers, Request/Response Schemas.

### 9. How to use Transform in REST connection
When a third-party REST API doesn't follow Oracle ADF/VBCS standard query parameter conventions (`limit`, `offset`, `q`, `orderBy`), attach a JavaScript **Transform** file (`transforms.js`) to the Service Connection. It exposes hooks (`request.paginate`, `request.sort`, `request.filter`, `request.fetchByKeys`, `response.paginate`) to translate VBCS SDP criteria into the external API's expected format and map responses back.

### 10. How to import Business Objects
* **Data Only:** Business Objects → **Data Manager** → **Import from File** (CSV/XLS/ZIP).
* **Schema + Data:** Click **+** next to Business Objects → **Import Business Objects** (upload Excel/CSV to auto-generate BO schema and load rows), or use **Data Manager → Import Data from File** for bulk ZIP migration across environments.

### 11. Can we have something like `<oj-sindhu>`? How and where in VBCS?
**Yes.** That is a custom **Oracle JET Web Component (CCA)**.
* **Where:** Create or import it under `resources/components/oj-sindhu` (custom element names must contain a hyphen) or install it from the **Component Exchange**.
* **How:** Define its HTML, ViewModel JS, CSS, and `component.json`, declare it in the page's JSON `imports.components`, and use `<oj-sindhu>` directly in the page HTML.

### 12. Why are Fragments used?
Fragments are reusable UI + logic building blocks (mini-pages with their own HTML, JS, variables, and action chains) that can be embedded across multiple pages, flows, or dialogs. They eliminate duplicate code, support input parameters and custom events for parent-child communication, and keep large pages modular.

### 13. If you have to remove the header, where do you do it?
Open the application's **Shell Page** (`webApps/<app>/pages/shell-page.html` — located under the root Web App node, outside flows) and remove or conditionally hide the `<header>` markup.

### 14. There is a new data provider — what is it used for?
**Buffering Data Provider (`vb/BufferingDataProvider`)** (introduced as a built-in variable type in VB 24.04). It wraps an underlying SDP or ADP to **temporarily buffer/stage client-side edits, additions, and deletions** in memory—tracking dirty rows and allowing validation or cancellation—before committing all changes together in a single batch to the backend.
*(Another newer provider is **MultiServiceDataProvider**, used to combine separate endpoints for `fetchFirst` and `fetchByKeys`, such as LOVs.)*

### 15. Can you rollback once published? Can you edit the rolled-back version?
* **Standalone VBCS:** You can make an older **Obsolete** version Live again (rolling back), or **Clone** an older version into a new version number. However, you **cannot edit** a published/live/obsolete version directly—you must create a **new development version** from it to make edits.
* **VB Studio (Git-based):** You can revert a commit/Merge Request in Git, creating a new editable branch/commit and redeploying via CI/CD.

### 16. What is `oj-flex` / `oj-flex-layout`?
Oracle JET uses CSS Flexbox layout classes: `oj-flex` is the container class applied to a `<div>` that establishes a horizontal/wrapping 12-column responsive flex row.

### 17. What is `oj-flex-item`?
The CSS class applied to direct children inside an `oj-flex` container so they participate in the 12-column responsive flex grid.

### 18. What is `oj-sm-6` or `oj-md-6`?
Responsive grid column-width classes on an `oj-flex-item` (out of 12 columns):
* `oj-sm-6`: Takes 6/12 (50% width) on **small screens and up**.
* `oj-md-6`: Takes 6/12 (50% width) on **medium screens and up** (e.g., `oj-sm-12 oj-md-6` renders full width on mobile and half width on tablets/desktops).

### 19. Difference between "Define by Specification" and "Define by Endpoint"
* **Define by Specification:** Imports an **OpenAPI / Swagger** or **Oracle ADF Describe** metadata URL/file, automatically creating all endpoints, query parameters, and request/response schemas in one step.
* **Define by Endpoint:** Manually configures one individual REST URL at a time, requiring you to test the endpoint or paste sample JSON to generate request/response schemas.

### 20. Can two versions of the same application be Live?
**No.** Only **one** version of an application can be **Live** at any given time. When you publish a second version, the previously live version automatically changes status to **Obsolete**.

### 21. How do we access ATP tables in VBCS?
1. **ORDS (Oracle REST Data Services):** Enable REST on ATP tables/views/PLSQL packages and consume them via VBCS **Service Connections**.
2. **Switch BO Schema (BYODB):** Configure VBCS tenant settings to point Business Objects directly to an ATP database schema.
3. **Via OIC:** Expose an OIC REST integration that uses the ATP Adapter to query/update ATP.

### 22. What is the lowest scope variable in VBCS?
**Action Chain variable** (exists only during the execution of that specific Action Chain).

### 23. What are Server Variables when creating a Service Connection by endpoint?
Parameterized placeholders inside a Service Connection's **Server URL** (e.g., `https://{host}/{env}/api/v1`). They allow you to dynamically switch hostnames, environments, or tenants across Dev/Test/Prod without modifying every endpoint URL.

### 24. `oj-table` with 4 rows, 2 edited — how to update only those 2 rows in DB?
* **Recommended (Modern) Approach:** Wrap the ADP/SDP in a **Buffering Data Provider (BDP)**. On `ojBeforeRowEditEnd`, call `bdp.updateItem(...)`. On Save, call `bdp.getSubmittableItems()`—it returns **only** the 2 dirty/modified rows, which you send via `PATCH` (or a Batch REST call) and then mark as `submitted`.
* **Classic ADP Approach:** Maintain a separate map/array (e.g., `modifiedRowsMap`). In `ojBeforeRowEditEnd`, compare original vs. updated row values; if changed, store that row's key/payload in `modifiedRowsMap`. On Save, iterate only over `modifiedRowsMap` to call `PATCH`.

### 25. REST returns 1000 rows, show 10 rows at a time on scroll with ADP (without loop in Action Chain)
Bind the `oj-table` to the ADP (or `ArrayDataProvider2`) and configure the table's native high-watermark scrolling properties:
```html
<oj-table
  data="[[ $variables.myADP ]]"
  scroll-policy="loadMoreOnScroll"
  scroll-policy-options.fetch-size="10"
  style="height: 400px;">
</oj-table>
```
Oracle JET's virtual/high-watermark scrolling renders only 10 rows initially and fetches the next 10 from the ADP automatically as the user scrolls—no loop required. *(To avoid fetching all 1000 rows from the server upfront, use **SDP** with REST `limit` & `offset`.)*

### 26. Types of Data Providers available and differences
* **SDP (`ServiceDataProvider`):** Auto-fetches from REST/BO; server-side paging/filtering/sorting; read-only.
* **ADP (`ArrayDataProvider` / `ArrayDataProvider2`):** Client-side array; manual fetch; supports local mutations, sorting, filtering.
* **BDP (`BufferingDataProvider`):** Wraps SDP/ADP to buffer uncommitted edits/inserts/deletes in memory for batch submission.
* **MSDP (`MultiServiceDataProvider`):** Combines multiple SDPs when `fetchFirst` (list endpoint) and `fetchByKeys` (detail/lookup endpoint) live on different REST endpoints.
* **PagingDataProviderView:** JET wrapper used alongside `oj-paging-control` for numbered page navigation (discouraged in Redwood in favor of `loadMoreOnScroll`).

### 27. What is a Formula Field in Business Object and how to configure it (Groovy)?
A calculated/transient field on a BO whose value is computed dynamically at runtime using a Groovy expression rather than stored in a database column (e.g., `firstName + ' ' + lastName` or `quantity * unitPrice`).
* **Configuration:** Open BO → **Fields** → **+ Field** → check **Formula** → enter the Groovy expression (referencing fields by API name) and specify dependencies/return type.

### 28. Key difference between JavaScript and JSON Action Chains
* **JSON Action Chains (Legacy):** Declarative JSON metadata files; verbose, harder to diff/merge in Git, limited inline expression capabilities, require jumping to separate JS module functions for simple logic.
* **JavaScript Action Chains (Current Default):** Standard ES6 `async/await` JavaScript classes; cleaner Git diffs, faster execution, full native JS control (`try/catch`, loops, `Promise.all`, array methods) directly inside the action chain while still editable in the visual Diagram Designer.

### 29. Can we configure a SOAP Service Connection in VBCS?
**Not natively.** VBCS Service Connections only support REST/JSON (OpenAPI/Swagger/ADF Describe). To call a SOAP service, wrap it in **OIC** (exposing a REST trigger that invokes the SOAP adapter) or an API Gateway.

### 30. Enabling row edit on `oj-table`: property & events (`ojBeforeRowEdit` and `ojBeforeRowEditEnd`)
* **Property:** Set `edit-mode="rowEdit"` on `<oj-table>` (and define editable `oj-input-*` components inside cell templates when `$current.mode === 'edit'` vs `'navigation'`).
* **`ojBeforeRowEdit`:** Fires just before a row enters edit mode. Used to **copy/clone the current row's data** into a temporary `currentRowBuffer` page variable so the user edits the buffer without immediately mutating the underlying array.
* **`ojBeforeRowEditEnd`:** Fires when the user leaves the row (or presses Escape/Enter). Check `event.detail.cancelEdit`—if `false`, copy the edited `currentRowBuffer` back into the ADP/BDP (or call REST `PATCH` to update the DB); if `true`, discard changes.

### 31. Close `oj-dialog` without writing an Action Chain or code
Set `cancel-behavior="icon"` (adds a built-in `X` close icon in the dialog header) or `cancel-behavior="escape"` (closes on pressing `Esc`) directly in the `oj-dialog` Property Inspector.

### 32. Run 3 independent REST calls in an Action Chain — what happens if one fails?
* **Design:** Use **Run in Parallel** (or `Promise.all` / `Promise.allSettled` in JS Action Chains) to execute all 3 calls concurrently.
* **Failure Behavior:**
  * With standard **Run in Parallel / `Promise.all`**: If one call fails, the parallel block fails fast and jumps to the `catch`/error path.
  * With **`Promise.allSettled`** (or wrapping each branch in its own `try/catch`): All 3 calls complete independently; you inspect each branch's `status` (`fulfilled` vs `rejected`) so one failure does not break the other two.

### 33. Security for 5 pages in a flow vs. Application-level security
* **Application Level:** Go to **Web App Settings → Security** → enable **Role-Based Access** and assign Application Roles (mapped to IDCS groups) permitted to access the app.
* **Page Level (for 5 pages):** Open each page's **Settings → Security** tab (or configure Flow-level security) and restrict specific pages to specific Application Roles. Always enforce security on the underlying **Business Objects / REST APIs** as well.

### 34. How to optimize a VBCS application (`Gruntfile.js`)
Standard Stage/Publish does not bundle or minify source files automatically. Use **Grunt** (`Gruntfile.js`) via VB Studio CI/CD pipelines with the `vb-optimize` task:
* Subtasks run by `vb-optimize`: `vb-prepare`, `vb-image-minify`, `vb-css-minify`, `vb-require-bundle` (bundles JS/HTML/JSON into fewer RequireJS bundles to drastically cut HTTP requests), and `vb-optimize-cdn`.
* Additional optimizations: Run `vb-audit` to catch anti-patterns, lazy-load data with SDP pagination, minimize `vbEnter` REST calls, and fetch only needed REST fields.

---

## OIC — Set 1

### 1. What is Kafka (and the Kafka Adapter in OIC)?
Apache Kafka is a distributed event-streaming platform for high-throughput publish/subscribe messaging. OIC provides a **Kafka Adapter** (Trigger & Invoke) to consume messages from Kafka topics (triggering integrations) or produce/publish messages to Kafka topics—connecting to OCI Streaming or on-premise/cloud Kafka clusters (via Connectivity Agent if on-prem).

### 2. Different types of integrations
* **OIC Gen 3 (Current):**
  1. **Application Integration:** Event/trigger-driven (REST, SOAP, SaaS events, App adapters) — synchronous or asynchronous.
  2. **Schedule Integration:** Runs on a defined schedule or on-demand (batch jobs, file processing, polling).
* **OIC Gen 2 (Legacy 6 patterns):** App Driven Orchestration, Scheduled Orchestration, File Transfer, Basic Routing, Publish to OIC, Subscribe to OIC.

### 3. What is Connectivity Agent and why is it needed?
A lightweight Java agent installed inside an on-premise network or private VCN/subnet. It establishes a secure outbound HTTPS tunnel to OIC, enabling OIC to communicate with on-premise databases, ERPs, file servers, or private APIs **without opening inbound firewall ports**.

### 4. Global Fault Handler vs. Scope Fault Handler
* **Scope Fault Handler:** Wraps a specific group of actions (a `Scope`). Catches and handles faults localized to those actions (e.g., ignoring a single failed record inside a loop or invoking a fallback API) so the rest of the integration can continue.
* **Global Fault Handler:** Catches any **unhandled** or **rethrown** faults from anywhere in the integration, used for centralized error logging, sending alert emails, and returning standardized fault responses to the caller.

### 5. Where can you perform complex transformations?
* **XSLT Mapper** (XPath functions, XSLT `for-each`, `choose/when`, templates, variables, custom XSLT editing)
* **JavaScript Libraries** (registered `.js` files invoked via JavaScript Action)
* **Data Stitch** (incremental payload construction/appending)
* **OCI Functions** (serverless Python/Node/Java for heavy JSON/file manipulation)
* **ATP / DB PL/SQL** (offloading heavy set-based transformations to database procedures)

### 6. What is Publish, Schedule, and Callback?
* **Publish:** Emitting a business event/message to an OIC Event (or topic/queue) so one or more decoupled subscriber integrations can consume it.
* **Schedule:** Time-based execution of a Scheduled Integration (e.g., hourly, daily, iCal expression) with support for Schedule Parameters (like `lastRunDate`).
* **Callback:** An asynchronous notification pattern where a long-running target system (like Fusion ERP/CX Bulk Import ESS Job) finishes processing and invokes a callback integration/endpoint in OIC with the final job status and log files.

---

## OIC — Set 2

### 1. What are JQ filters?
In OIC Gen 3, **JQ filters** are lightweight JSON query expressions used to filter **OIC Events** (including custom headers and **File Server Events**) at the subscriber level so an integration only triggers when specific payload conditions match:
```jq
.data.path == "/inbox/invoices" and (.data.name | endswith(".json"))
```

### 2. Scenario where a common (reusable) integration is required
* **Centralized Error Handling / Notification Framework:** Multiple integrations invoke a single common `SendErrorNotification` or `LogAuditToATP` child integration whenever a fault occurs, standardizing email formats, ATP error tables, and ServiceNow/Jira ticket creation.
* **Common Token/Auth Helper** or **Shared Reference Data Sync**.

### 3. How to use Lookups in integration
Create a key-value Lookup table (DVM) in OIC Design → Lookups. Inside the XSLT Mapper (or expression builder), call:
```xpath
dvm:lookupValue("tenant/resources/dvms/LookupName", "SourceCol", $sourceVal, "TargetCol", "DefaultVal")
```

### 4. Is it good to use tokens in Lookups?
**No.** Lookups are stored and visible in plain text to developers/operators, are not encrypted like credentials, lack atomic locking for concurrent token refreshes, and can get overwritten during deployment migrations. Use the Connection's native **OAuth 2.0 security policy** or **OCI Vault** instead.

### 5. Security methods available in REST / SOAP adapter
* **REST Adapter:** Basic Authentication, OAuth 2.0 (Client Credentials, Authorization Code, Resource Owner Password, JWT User Assertion, Custom 2-Legged / 3-Legged), API Key, AWS Signature v4, OCI Signature v1, Mutual TLS (mTLS), No Security.
* **SOAP Adapter:** Username Password Token (WSS), Basic Authentication, OAuth 2.0, SAML, Digital Signature / Encryption (WS-Security), No Security.

### 6. What is Ad-Hoc Mapping?
In OIC, ad-hoc mapping refers to dynamically assigning/manipulating payload elements on the fly (e.g., via **Data Stitch** or free-form/unstructured XSLT expressions without relying on a rigid pre-bound target schema), or creating an on-the-fly transformation directly inside an action rather than a reusable shared map.

### 7. What is `child::node()`?
An XPath axis expression used in OIC's XSLT Mapper that selects **all child nodes** (elements, text, comments) of the current context node. Commonly used inside `<xsl:copy-of select="child::node()"/>` to clone an entire nested XML subtree verbatim without mapping every child field individually.

### 8. Exception handling in OIC — in detail
* **Fault Types:**
  * *System/Runtime Faults:* Connectivity timeouts, HTTP 5xx, `APIInvocationError`.
  * *Business/Custom Faults:* Application validation failures, HTTP 4xx, or explicitly thrown via **Throw New Fault**.
* **Mechanism:**
  1. Wrap risky invokes in a **Scope** and configure a **Scope Fault Handler** (catch specific named faults or `Default Handler`).
  2. Inside the handler, log details (`$fault/errorCode`, `$fault/reason`, `$fault/details`), update tracking status, or **Rethrow Fault** to escalate.
  3. Configure the **Global Fault Handler** as the safety net to notify admins, persist audit logs, and map a clean custom error payload back to synchronous callers.
  4. Use **Error Hospital / Resubmission** (for async/scheduled integrations) to replay failed instances after fixing downstream issues.

### 9. Difference between FTP and Stage File in OIC

| Feature | FTP Adapter | Stage File Action |
| :--- | :--- | :--- |
| **Storage Location** | External FTP / sFTP server (or OIC File Server). | OIC's temporary local virtual filesystem (scoped to a single integration instance). |
| **Lifecycle** | Persistent files stored on remote server. | Ephemeral—automatically purged once the integration instance finishes. |
| **Capabilities** | Read, Write, List, Move, Delete, Download to OIC (supports files up to 1 GB via download). | Read Entire File (up to 10 MB), Read File in Segments (chunking up to 1 GB), Write, Zip/Unzip, Encrypt/Decrypt (PGP), List. |
| **Primary Use** | Transporting files to/from external partners. | In-flight processing, chunked reading of large files, zipping/unzipping, or building CSVs before FTP upload. |

### 10. Ways to migrate OIC artifacts
1. **Export/Import `.iar` (Individual Integration)** or **`.par` (Package)** files via OIC UI.
2. **OIC Projects & Deployments (Gen 3):** Versioned deployments with environment-specific overrides.
3. **OIC Factory REST APIs** automated via CI/CD pipelines (Jenkins, GitHub Actions, OCI DevOps, Visual Builder Studio).

### 11. Scenario: 4 independent REST calls (JSON) → Insert into ATP → Write to FTP (with Parallel & Fault Handling)
1. **Trigger:** App-driven or Scheduled trigger. Initialize tracking/status variables.
2. **Parallel Execution (OIC Gen 3 Parallel Action):** Add a **Parallel Action** with **4 branches** (max allowed is 5).
3. **Fault Isolation per Branch (Critical!):** The OIC Parallel Action does **not** natively isolate branch errors—an unhandled error in one branch faults the entire parallel action. To keep all 4 independent:
   * Inside each branch, wrap the REST Invoke inside a **Scope** with its own **Scope Fault Handler** (or invoke a local child integration that catches its own faults).
   * In each Scope Fault Handler, log the error, send an alert/audit record, and set a status flag (e.g., `branch1Status = "FAILED"`) **without rethrowing**, allowing the other 3 branches to finish cleanly.
4. **ATP Insert:** After the parallel branches join, check which branches succeeded. Use the **ATP Adapter** (inside a Scope with Fault Handler) to bulk-insert the JSON payloads (mapped to a staging table or passed as a JSON CLOB to a PL/SQL procedure for fast parsing).
5. **Stage File → FTP:** Use **Stage File (Write File)** to serialize the processed records into CSV/JSON (or directly map to FTP Write if small), then invoke the **FTP Adapter (Write File)** inside a Scope with retry/fault handling.
6. **Global Fault Handler:** Catches any catastrophic failure (e.g., ATP down or FTP unreachable), logs the error, and triggers an email notification.

### 12. Scenario where we use Rethrow Fault
Inside a **Scope Fault Handler**, you want to perform a local cleanup action (such as updating an ATP staging record status to `ERROR` or deleting a partial temp file) **and then** still stop the integration and propagate the exact original fault to the **Global Fault Handler** so the instance is marked as **Errored** in Monitoring and triggers the global notification/caller fault response.

### 13. REST call returning JSON throws "Content-Type is not valid" — how to debug?
1. Check the **Activity Stream** / **Wire Payload** to inspect the exact HTTP `Content-Type` header returned by the endpoint (e.g., it might return `text/plain`, an HTML error page `text/html`, or `application/vnd.oracle.adf.resourceitem+json` instead of `application/json`).
2. Test the exact endpoint in **Postman / curl** with the same headers (`Accept: application/json`) to see if an upstream proxy/firewall is returning an HTML 401/403/502 page.
3. In the OIC REST Adapter wizard, verify the **Response Media Type** matches the server's header (or set **Custom Media Type** / **Unstructured / Binary** if the server sends a non-standard header).

### 14. What is an Asynchronous Integration?
A fire-and-forget (one-way) integration where the caller sends a request and immediately receives an HTTP `202 Accepted` (or acknowledgment) without waiting for processing to finish. Suitable for long-running processes (greater than 300 seconds, which is OIC's synchronous timeout limit), batch jobs, or event-driven pipelines.

### 15. Parameters / Key columns present in Opportunities file (Import Management / FBDI)
*(In Oracle CX Sales, Opportunities are loaded via **Import Management CSV**, often referred to loosely as FBDI.)* Key fields/parameters include:
* **Identifiers:** `OptyNumber`, `Name`, `TargetPartyId` / `CustomerPartyNumber` (Account)
* **Ownership & Org:** `OwnerResourcePartyId` / `OwnerEmailAddress`, `BUOrgId` / `BusinessUnitName`
* **Sales Pipeline:** `SalesMethod`, `SalesStage`, `StatusCode` (`OPEN`, `WON`, `LOST`), `WinProb`, `EffectiveDate` (Close Date)
* **Financials:** `CurrencyCode`, `Revenue` (or child Revenue Lines: `ProductNumber`, `Quantity`, `UnitPrice`)
* **Import Job Parameters:** Import Object (`Opportunity`), Import Mode (`Create`, `Update`, `Create or Update`), Mapping Name, High-Volume Import flag.

### 16. Error codes to configure in Default / Fault Handler
* **HTTP Client Errors (4xx):** `400` (Bad Request), `401` (Unauthorized), `403` (Forbidden), `404` (Not Found), `409` (Conflict), `429` (Too Many Requests / Rate Limit).
* **HTTP Server Errors (5xx):** `500` (Internal Server Error), `502` (Bad Gateway), `503` (Service Unavailable), `504` (Gateway Timeout).
* **OIC Faults:** `APIInvocationError` (captures HTTP status code and response details), `remoteFault`, `bindingFault`, and `Default Handler` as the catch-all.

### 17. How do you run Parallel Action?
Available natively in **OIC Gen 3**:
1. Drag the **Parallel** action onto the canvas (creates 2 branches by default; click `+` to add up to **5 branches** maximum).
2. Place independent Invokes, Maps, Scopes, Switches, or Loggers inside each branch.
3. Optionally enable **Retry** on the Parallel action.
* **Key Limitations:** Cannot nest a Parallel action inside another Parallel action, `For-Each`, `While`, or `Stage File (Read in Segments)`; no synchronization of global variables across branches.

---

## Oracle Fusion CX — Set 1

### 1. I have all required roles but still not able to create Account/Lead/Opportunity — why?
1. **User is not a Resource:** User lacks an active Resource record or isn't assigned to a **Resource Organization**.
2. **Missing Business Unit (BU) / Data Security:** User is not mapped to a BU or lacks Data Security Policy / Access Group permissions.
3. **ESS Sync Jobs Not Run:** `Retrieve Latest LDAP Changes` and `Import User and Role Application Security Data` haven't run after role assignment.
4. **UI/Layout Restriction:** Application Composer page layout or VBS Business Rule has the Create button hidden or object set to read-only for that role.

### 2. Scheduled process to run if Resource is not coming in Owner dropdown
Ensure the user has a valid **Resource Role** and belongs to a **Resource Organization**, then run:
* `Retrieve Latest LDAP Changes`
* `Import User and Role Application Security Data`
* `Synchronize CRM Resource Directory` (or `Run User and Roles Synchronization Process`)
* `Publish Adaptive Search` (if using Workspace/Redwood search pickers)

### 3. What is Sales Catalog / Product / Product Groups?
* **Product (Item):** Individual sellable good or service defined in Product Information Management (PIM).
* **Product Group:** Hierarchical container/category that groups related products (e.g., *Hardware → Laptops → Enterprise Laptops*).
* **Sales Catalog:** The active root hierarchy of Product Groups published for use in Sales (Leads, Opportunities, Territories, Quotas, Forecasting).

### 4. How to enable additional fields for Territory Dimensions
1. Navigate to **Setup and Maintenance** → **Sales** → **Territories** → **Enable Dimensions and Metrics**.
2. Click **Actions → Edit** → enable the required standard or custom dimension (e.g., Auxiliary Classification, Custom Geography, Product, Account Type).
3. Map the custom field in **Manage Territory Dimension Members** / **Application Composer** if needed.
4. Run **Load and Activate** (triggers the ESS job to update Territory dimension metadata).

### 5. What are Inclusions, Exclusions, and Dimensions in Territory?
* **Dimensions:** Attributes used to segment territories (e.g., Geography, Industry, Account Size, Product, Sales Channel).
* **Inclusions:** Specific dimension values or explicit accounts **included** in a territory's coverage (e.g., *Include Country = India* or *Include Account = Acme Corp*).
* **Exclusions:** Specific exceptions **removed** from an otherwise included dimension (e.g., *Include Country = India, Exclude State = Karnataka*, or *Exclude specific named accounts*).

### 6. Advantages of multiple Business Units (BUs)
* **Data Segregation:** Separate Accounts, Opportunities, Service Requests, and Sales Catalogs across regions, legal entities, or lines of business.
* **Independent Processes:** Distinct currencies, working hours, SLAs/milestones, approval workflows, and territory hierarchies per BU.
* **Granular Security & Reporting:** Restrict users to their assigned BU(s) while allowing executives consolidated cross-BU reporting.

### 7. Where to enable Global Search?
**Setup and Maintenance** → **Manage Global Search Configurations** / **Manage Global Search Profile Options** (and **Configure Adaptive Search** to enable objects/fields for Global & Workspace Search).

### 8. If Product / Product Group is not coming in reports — how and what to check?
1. Check if the Product Group is **Active**, **Published**, and within valid **Effective Dates**.
2. Verify it is assigned under the active **Sales Catalog** root hierarchy.
3. Run the ESS job **`Refresh Denormalized Product Catalog Table for BI`** (OTBI reads from denormalized catalog tables).
4. Check the user's **BI Duty Roles** and BU visibility.

### 9. What are Service Assignment Rules and where to configure them?
Automated rule sets that assign incoming Service Requests (or Work Orders) to the right **Queue** or **Agent** based on attributes like Category, Severity, Product, Channel, or Account.
* **Where:** **Setup and Maintenance → Service → Communication Channels / Queues / Work Assignment → Manage Service Assignment Rules** (and **Manage Service Assignment Objects**).

### 10. Adaptive Search key concepts
* **What is it?** High-speed, Elasticsearch-based search engine powering **Workspace UI** and **Redwood** list pages, global search, and saved searches.
* **Setup:** **Configure Adaptive Search** → select Objects & Fields to index → **Quick Publish** (incremental metadata) or **Full Publish** (rebuilds full index).
* **Key Features:** Fuzzy matching, partial-word search, faceted filtering, role-based Saved Searches, and real-time incremental indexing.

### 11. What are Milestones in SR?
Time-bound SLA checkpoints on a Service Request (e.g., *First Response*, *Resolution*, *Next Response*) driven by **Standard Coverages / Entitlements**. They track **Due Date**, **Warning Thresholds** (triggering escalations/notifications), **Compliance Status**, and **Pause/Resume conditions** (e.g., pausing when SR status is *Waiting on Customer*).

### 12. What are Routines?
A **no-code automation framework** in Application Composer (replacing many simple Groovy + ESS batch jobs). Admins define **Trigger criteria** (scheduled or attribute-based rules) and **Actions** (field updates, sending email notifications, creating follow-up tasks) that execute automatically on standard or custom objects.

### 13. What is BPM Workflow?
**Oracle Business Process Management** — the approval engine used in Fusion for multi-stage approval routing (e.g., Opportunity/Quote discount approvals, Lead approvals, Knowledge publishing approvals). Configured in **BPM Worklist** (`Manage Approval Rules`) using rule conditions, supervisory hierarchies, approval groups, and FYI/actionable notifications.

### 14. Types of Triggers available (Application Composer)
* **Object Triggers:** `Before Insert`, `Before Update`, `Before Delete`, `After Insert`, `After Update`, `After Delete`, `Before Rollback`, `After Commit`, `Before Invalidate`.
* **Field Triggers:** Fire whenever a specific attribute's value changes on an object.

### 15. Which is best: Validation Rule or Before Update Trigger?
* **Use Validation Rules** for pure data validation (checking required/conditional rules and returning user-friendly error messages). They are declarative, easier to maintain, evaluate before commit, and don't risk infinite loops.
* **Use Before Update Trigger** when you need to **mutate/default field values**, perform cross-object lookups/updates, or execute complex Groovy logic before saving.

### 16. Questions on Access Groups
* **What are Access Groups?** A modern, rule-based data security framework in Oracle CX (in **Sales & Service Access Management**) that supplements traditional Territory/Team security without requiring complex custom Data Security Policies.
* **How they work:** Create an Access Group → add Members (dynamically via rules like *Job Role = Sales Rep* or manually) → define **Object Sharing Rules** (e.g., *Grant Read/Update access on Opportunities where Region = EMEA*) → run **`Perform Object Sharing Rule Assignment Processing`** ESS job to publish.

### 17. Difference between Job Role and Abstract Role
* **Job Role:** Represents a specific job function in an organization (e.g., *Sales Representative*, *Customer Service Manager*, *Sales Administrator*). Grants access to functional areas and data needed for that job.
* **Abstract Role:** Represents a user's general relationship with the enterprise, independent of their specific job (e.g., *Employee*, *Contingent Worker*, *Line Manager*). Grants self-service capabilities like viewing payslips, submitting expenses, or basic directory access.

### 18. RTF Templates using Data Model
1. Create a **BI Publisher Data Model** (SQL query against Fusion tables/views) and export a **Sample XML** file.
2. Open Microsoft Word with the **BI Publisher Desktop (Template Builder)** add-in installed.
3. Load the Sample XML, insert fields/repeating groups/tables/conditional formatting (`<?if:...?>`), and save as an `.rtf` file.
4. Create a **BI Publisher Report** linked to the Data Model, upload the `.rtf` template, and set output formats (PDF, Excel, HTML, etc.).

### 19. New Fusion application — what all should be configured for Service?
1. **Enterprise & Org Setup:** Business Units, Resource Organizations, Service Users & Roles, Stripes (`CRM`).
2. **Core Service Setup:** Categories (Product/Issue taxonomy), SR Statuses & Severities, Stripes/Channels (Email, Web, Chat, Phone).
3. **Queues & Assignment:** Create Queues, enable Omnichannel Routing, configure **Service Assignment Rules** and Capacity settings.
4. **SLAs & Milestones:** Business Hours/Calendars, Standard Coverages, Entitlements, Milestones, and Escalation Rules.
5. **Knowledge Management (KM):** Enable KM, configure Content Types, Categories, Authoring Workflow, and User Groups.
6. **Search & UI:** Configure & Publish **Adaptive Search**, enable Redwood Service Center pages via Profile Options, and configure Email Templates / Notifications.

---

## Oracle Fusion CX — Set 2

### 1. Website has a "Contact Us" button — when submitted, it should create an SR (not Chat component). What should be done?
Use the **Oracle Fusion Service Requests REST API** (`POST /crmRestApi/resources/latest/serviceRequests`):
* **Best Practice Architecture:** Never call Fusion REST directly from a public browser (exposes credentials and CORS issues). Instead, have the website form post to a secure middleware layer (**OIC REST Trigger**, **API Gateway**, or backend server) that validates/sanitizes input (e.g., reCAPTCHA), authenticates to Fusion using a dedicated **Integration/Proxy User** (OAuth 2.0), and invokes the `serviceRequests` `POST` endpoint (optionally looking up or creating the Contact/Account first).

### 2. 1000s of SRs are being created — what can be done to minimize it?
* **Knowledge Management (KM) & Self-Service (DCS):** Surface relevant Knowledge Articles on the customer portal (Digital Customer Service) and implement **Smart Deflection** (suggesting KB articles as the customer types their issue before submitting an SR).
* **Oracle Digital Assistant (ODA) / Chatbot:** Handle high-volume repetitive Tier-1 queries (order status, password resets, FAQs) automatically.
* **Proactive Notifications & Root Cause Analysis:** Use OTBI analytics on SR Categories to identify top recurring issues and fix root causes or send proactive outage alerts.

### 3. How do you make a field updatable only for a certain role?
* **In Redwood / VB Studio (Modern):** Create a **Business Rule** on the layout/form → set condition `User Roles` does not contain `<Role Code>` → set the field's **Read Only** property to `true`.
* **In Application Composer (Classic):**
  * *UI Level:* Create a **Role-based Page Layout** where the field is editable for that role and read-only on the default layout.
  * *Server/Data Level (for strict enforcement across REST/UI):* Add a **Field Updateable** Groovy expression on the field (`adf.context.securityContext.isUserInRole('ROLE_CODE')`) or a **Before Update Trigger / Validation Rule**.

### 4. How to make an SR read-only for a particular User / Role?
* **Data Security (Best & Most Secure):** Assign a custom Job Role / **Access Group** that grants only **Read** (not Update) privilege on the `Service Request` object.
* **UI Level (Redwood / VBS):** Configure a **Business Rule** checking the user's role or username to set the SR form/fields to **Read Only** and hide action buttons.
* **Application Composer (Classic):** Create a role-specific Detail Page Layout with all fields marked Read-Only, or use a **Before Update Trigger** that throws an error if the user has that role/username.

### 5. Does a Custom Object store in the same database as Standard Objects?
**Yes.** Custom objects are stored in the same Oracle Fusion Cloud database, but they are **not** created as separate physical tables per custom object. Instead, Fusion uses a **multi-tenant flexfield/extension architecture**—storing custom object records in shared generic base tables (such as `ZCA_REF_ENTITIES` / `ADF_EXTENSIBLE` tables) with metadata mapping your custom fields to generic columns.

### 6. What formats of reports can we make using a Data Model (BI Publisher)?
PDF, HTML, RTF, Excel (`XLSX` / `XLS`), CSV, XML, PowerPoint (`PPTX`), Word (`DOCX`), Plain Text (`TXT`), and eText (for bank/EDI fixed-width files).

### 7. CSM Migration — what will and will NOT go via CSM?
**Configuration Set Migration (CSM)** migrates customizations/configurations from Test/Dev to Prod (Application Composer objects/fields/scripts, Page Layouts, Sandboxes, Functional Setup Manager setups, BI reports).
* **What DOES NOT migrate via CSM:**
  * **Transactional Data:** Accounts, Contacts, Leads, Opportunities, Service Requests, Activities.
  * **User Accounts & Role Assignments:** Users, Resource hierarchies, and user-to-role mappings (though custom role definitions can be migrated via Security Console/FSM).
  * **OIC Integrations & VBCS / VB Studio Extensions:** Migrated via `.iar`/`.par` or Git/CI-CD pipelines.
  * **Scheduled Processes (ESS) schedules & Profile Option values** that are environment-specific (e.g., integration endpoint URLs, passwords/credentials).
  * **Knowledge Articles & Attachments.**

---

## Redwood & VB Studio

### 1. How do you create custom Foldouts?
In Redwood Sales/Service, **Foldout Panels** (horizontal scrollable panels on detail pages) are built using the `oj-sp-foldout-layout` / `oj-sp-foldout-panel-summarizing` patterns in **VB Studio**:
1. Open the target Redwood App UI (e.g., Account or Opportunity Detail) in **VB Studio**.
2. Locate the **Panel Container** / **Foldout Layout** dynamic container in the Page Designer.
3. Click **+ Section / + Panel** to create a new custom section/template (often backed by a **Fragment** or **Dynamic Form/Table** bound to a standard or custom object REST endpoint).
4. Add the new section to the active **Rule Set Layout** and set display conditions (e.g., by role or record type).

### 2. How to create Field Triggers (in Redwood / VBS)?
* **Client-Side (UI) Field Trigger in VBS:** Select the Dynamic Form / Layout → open the **Event Listeners** or **Field Events** (`onValueChanged` / `value` change event in VB Studio) → attach a **JavaScript Action Chain** to dynamically compute values, call REST APIs, or show notifications as the user types.
* **Server-Side Field Trigger:** Still created in **Application Composer** (Object → Server Scripts → **Triggers → Field Triggers** using Groovy), which automatically executes whenever Redwood saves/updates the field via Fusion REST APIs.

### 3. How to have Custom Buttons in Service Center?
1. Open the **Service Request** (or Service Center) page in **VB Studio** (Edit Page in Visual Builder).
2. Navigate to the **Action Bar** / **Smart Actions** or **Dynamic Container** for buttons.
   * **Option A (Smart Actions — Recommended):** Go to **Application Composer → Smart Actions** → create a new **UI-based** or **REST/Object Function-based** Smart Action for the `Service Request` object (with availability conditions/roles). It automatically appears in the Redwood Service Center Action Bar and Command Search.
   * **Option B (VBS Extension):** Add a custom `oj-button` inside an extensible **Template/Slot** in VB Studio and wire its `ojAction` event to an Action Chain.

### 4. How to extend a Custom Object in Redwood?
1. Ensure the Custom Object is created and published in **Application Composer** and enabled for **Adaptive Search** (if list/search views are needed).
2. In **VB Studio**, create an **App UI Extension** (or open the CX Sales/Service App UI).
3. Add a **Service Connection** (or use the built-in Fusion catalog) pointing to the Custom Object's REST endpoint (`/crmRestApi/resources/latest/<CustomObject_c>`).
4. Use Redwood **Page Templates** (`oj-sp-smart-search-page` for List view, `oj-sp-simple-create-edit` or `oj-sp-foldout-layout` for Detail/Create views) and bind **Dynamic Tables / Dynamic Forms** to the Custom Object's endpoints.

### 5. What is a Rule Set?
A **Rule Set** is a container of ordered **Layouts** and **Conditions** attached to a Dynamic Component (Dynamic Form, Dynamic Table, Dynamic Container) in VB Studio. At runtime, VB evaluates the rules from top to bottom and renders the **first layout whose condition evaluates to `true`** (falling back to the `default` layout if none match).

### 6. How to have Role-Based Navigation in Redwood?
* **Navigator / Springboard Icons:** Controlled via **Structure** (in a Sandbox) using EL expressions (e.g., `#{securityContext.userInRole['CUSTOM_ROLE_CODE']}`) or via **Security Console** privileges tied to the App UI route.
* **Inside a VB Studio App UI (Tabs, Foldouts, Sub-pages):**
  1. Use **Business Rules / Dynamic Container Rule Sets** with the condition `User Roles` contains `<Role Code>` to show/hide specific navigation tabs or sections.
  2. Configure **Route / Page Security** in VB Studio or conditionally render navigation items with `oj-bind-if` checking `$application.user.roles`.