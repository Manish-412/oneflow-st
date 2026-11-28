# OneFlow project and testing overview

## What OneFlow does

OneFlow is a web application for managing projects, assigning tasks, and recording work hours. Project managers can track assignments and progress, team members can log time against their work, and administrators can approve new accounts. The dashboard summarizes active projects, completed and pending tasks, and hours logged. The application also includes reporting, product management, and financial screens for expenses, orders, invoices, and vendor bills.

The React and TypeScript frontend communicates with a Node.js and Express API. PostgreSQL stores records and enforces relationships between them. A timesheet entry, for example, belongs to a project and a task and contributes to dashboard totals. That connection makes testing important at several levels. An API can accept an entry correctly while a project view displays it under the wrong task or a dashboard calculation loses part of the recorded time.

## Testing approach and overall results

The project uses Node.js to run **20 automated test suites**. The 11 black-box suites check behavior through HTTP responses or production build output. The nine white-box suites examine backend code paths, source files, configuration, or database state. Database-backed suites use temporary PostgreSQL schemas so their test records are isolated from regular application data.

The documented full run used Node.js 26.13.1 and PostgreSQL 18.7. **Fourteen suites passed, three failed on application behavior, and three stopped during test setup.** The passing integration suite included one case marked TODO. The tables below give the scope and result of each suite in that run. [OneFlow Project and Testing Report](OneFlow%20Project%20and%20Testing%20Report.docx)

## Black-box tests

| Test suite | What it checks | Why it matters to OneFlow | Recorded outcome |
| --- | --- | --- | --- |
| Integration (`integration`) | Loads the sign-in page, checks the frontend API proxy, signs up and approves a member, then creates a project, completes a task, and logs two hours. | Confirms that the frontend reaches the API and that work recorded after account approval is reflected in dashboard totals. | Passed with approval-status polling marked TODO. |
| Boundary values and equivalence partitioning (`black-box`) | Tries hour values at and around the limits, representative valid hours, missing hours, and February 30. The valid range is greater than 0 and up to 24 hours. | Protects time records from invalid input while preserving small valid entries such as 0.01 hours. | 8 passed, 1 failed. February 30 returned HTTP 500 instead of HTTP 400. |
| State-based testing (`state-based`) | Creates, blocks, resumes, completes, and deletes a task. Checks repeated task completion and how completing and reopening a project affects the active project count. | Protects task progress and keeps dashboard counts consistent as work changes state. | 5 passed, 1 failed. Updating a deleted task returned HTTP 500 instead of HTTP 404. |
| Performance (`performance`) | Validates project-list and dashboard responses while sending 40 timed requests per endpoint in batches of five. Measures the 95th-percentile (p95) response time against a 500 ms local budget. | Provides a repeatable baseline for two frequently used screens. | 2 passed. The saved local run recorded p95 values of 7.78 ms for projects and 5.48 ms for the dashboard. |
| Production build (`build`) | Compiles the React app and checks the generated HTML, asset manifest, and nonempty JavaScript and CSS bundles. | Checks that the frontend produces the files needed to serve the application. | 2 passed. The compiler reported warnings. |
| System testing (`system`) | Creates two projects with separate tasks and time entries, then retrieves records by project and task. | Checks that logged work is visible in the right views and that one project's records stay out of another project's results. | Setup stopped before either of the 2 checks could run. |
| Acceptance testing (`acceptance`) | Checks the approved-user role filter for project assignment, the pending-user queue, and administrator approval. | Tests the workflow administrators need to review registrations and choose eligible users for projects. | Setup stopped before any of the 3 checks could run. |
| Regression testing (`regression`) | Changes the billable flag without supplying hours or date, rejects a zero-hour edit without changing saved hours, and checks that a second deletion returns HTTP 404. | Protects saved timesheet values during partial edits and verifies what users see when an entry has already been removed. | Setup stopped before any of the 3 checks could run. |
| Internationalization (`internationalization`) | Saves and retrieves Unicode profile names, project names, descriptions, and tags, including Devanagari and mixed-script text. | Verifies that the API and database preserve the characters people use in their names and project records. | 2 passed. |
| HTTP contract (`http-contract`) | Checks the JSON health response, HTTP 404 for a missing project, and HTTP 401 with the expected error body for a signed-out task request. | Gives the frontend predictable responses for normal operation, missing records, and requests that require sign-in. | 3 passed. |
| Concurrency (`concurrency`) | Creates four tasks in parallel and edits the title and progress of the same task in separate parallel requests. | Checks that simultaneous actions produce distinct tasks and preserve both edits to different fields. | 2 passed. |

## White-box tests

| Test suite | What it checks | Why it matters to OneFlow | Recorded outcome |
| --- | --- | --- | --- |
| Unit testing (`unit`) | Calls backend handlers directly to check administrator access, invalid signup email, a missing project deadline, a missing task assignee, and hours above 24. | Gives fast feedback on the individual rules that protect access and keep project, task, and time records valid. | 6 passed. |
| Dashboard controller coverage (`white-box`) | Uses controlled database responses to check numeric totals, fractional hours, project query arguments, aggregation results, and query failures across three handlers. | Verifies the calculations and error paths behind the figures managers use to track work. | 6 passed, 1 failed. The controller returned 2 hours for a 2.50-hour sum. |
| Static testing (`static`) | Runs the TypeScript checker and parses the backend JavaScript with Node.js. | Finds type and syntax errors before the application runs. | 2 passed. The syntax check covered 28 backend JavaScript files. |
| Documentation testing (`documentation`) | Checks that the main README's development command starts both components and that the schema setup instructions refer to an existing SQL file with transaction and error-stop options. | Makes local setup easier to reproduce for someone evaluating or contributing to the project. | 2 passed. |
| Data integrity (`data-integrity`) | Rejects a nonexistent project manager and unsupported project and task statuses. Verifies that deleting a project removes its expenses while preserving another project's records. | Protects relationships and limits the scope of cascading deletes. | 3 passed. |
| Finance scenario (`finance-scenario`) | Checks that an invoice survives deletion of its sales order and that marking a vendor bill paid preserves its purchase-order link and decimal amount. | Protects financial history and amount precision at the database layer. | 2 passed. |
| Transaction recovery (`recovery`) | Forces an invalid task insert, checks that rollback removes a partially created project, and uses a savepoint to commit a corrected task. | Checks that a failed write can be undone and a corrected write can still be saved consistently. | 2 passed. |
| Configuration testing (`configuration`) | Checks that the frontend proxy matches the backend port, that local database settings are present and valid in form, and that a token-signing secret is configured. | Detects common setup issues that can prevent the frontend from reaching the backend or the backend from connecting and signing tokens. | 3 passed. |
| Account validation (`account-validation`) | Rejects a five-character password without saving an account, accepts a six-character password, normalizes email case, and rejects a duplicate. | Protects the user list from rejected registrations and duplicate accounts created through different email capitalization. | 2 passed. |

## What the results show

- **Incorrect API errors affect users.** An impossible timesheet date and an update to a deleted task both returned HTTP 500, which indicates a server error. HTTP 400 would identify invalid input, and HTTP 404 would identify a missing task. These distinctions let the frontend give users an appropriate explanation. [Timesheet test output](testing/black-box/results.txt) · [Task lifecycle test output](testing/black-box/state-based/results.txt)
- **Coverage and correctness answer different questions.** The runner reported 100% line, branch, and function coverage for the dashboard controller, yet the fractional-hours assertion failed. The test caught a reporting error even though every measured part of that controller was exercised. [Dashboard test output](testing/white-box/results.txt)
- **The approval workflow has a gap.** Signup, administrator approval, and subsequent login passed. The separate polling check is marked TODO because the pending-approval screen requests an endpoint the API does not register. This leaves automatic updates on the pending screen unverified. [Integration test](testing/black-box/integration/localhost.test.cjs)
- **Setup failures leave behavior unverified.** The system, acceptance, and regression suites tried to use shared test data before asynchronous setup finished. Their recorded results leave eight workflow assertions unverified. [OneFlow Project and Testing Report](OneFlow%20Project%20and%20Testing%20Report.docx)

The performance figures describe a small workload on the same machine as the API. The finance scenarios exercise PostgreSQL records directly, and the build suite checks generated files. The documented run therefore provides evidence about local latency, selected financial relationships, and build output. Browser interaction, payment integrations, and production capacity are outside that scope. [Performance test output](testing/black-box/performance/results.txt)

## Reproducing the tests

Use Node.js 22 or later and install both the frontend and server dependencies. For the full run, start local PostgreSQL and run `npm run dev`. The database role in `server/.env` needs permission to create schemas. From a second terminal at the project root, run the suite list, the full run, or a single suite by its ID.

```sh
node testing/run-suites.cjs --list
node testing/run-suites.cjs
node testing/run-suites.cjs state-based
```

The `build` suite file is ignored by Git and may be absent in a fresh checkout. In that case, `npm run build` still checks frontend compilation. [Local setup](README.md) · [Testing guide and saved results](testing/README.md)
