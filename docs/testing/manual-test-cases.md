# Manual test cases

## Setup

1. Use a disposable local PostgreSQL database such as `crm_dev`. Set `DATABASE_URL` for the backend and run `npm run db:migrate` from `backend/`.
2. Run `npm run admin:create` from `backend/` to create the test admin. Set `EMAIL_TRANSPORT=console` in the backend environment and start the API with `npm run start`. Start the UI with `npm run dev` from `frontend/`. The default URLs are `http://localhost:3000` for the API and `http://localhost:5173` for the UI.
3. Create disposable lead-only and property-only data users in Staff. Use separate browser profiles or API cookie jars for each account and a fresh unauthenticated session for public requests.
4. Use fresh fixtures for each case. Where a check expects exact totals, use clean case data. Capture the IDs of records you create. Use the same signed-in session for API checks and send JSON bodies with `Content-Type: application/json`. In the steps below, API paths are relative to the backend URL.
5. For a complete sale draft, use `{"listingType":"SALE","city":"Mumbai","address":"Andheri West","rooms":"2BHK","price":15000000}` with `POST /api/properties` or enter the corresponding fields in Properties. Change the address as needed to distinguish fixtures. For DB checks, inspect only the disposable database.
6. Record Pass, Fail or Blocked against each case ID. For failures, retain the input, response status and observed result.

The console mailer prints reset links for registered accounts. Its API response reports `delivered: false`; use the browser confirmation and backend log for the manual checks.

## Application smoke checks

Source suite. [app.e2e-spec.ts](../../backend/test/app.e2e-spec.ts)

### APP-01 · exposes a health endpoint

- **Preconditions** — No session
- **Steps** — Open `GET /api/health`.
- **Expected** — 200 with status ok.

### APP-02 · rejects unauthenticated access to protected endpoints

- **Preconditions** — No session
- **Steps** — Send `GET /api/properties`.
- **Expected** — 401.

## Authentication and access

Source suite. [auth.e2e-spec.ts](../../backend/test/auth.e2e-spec.ts)

### AUTH-01 · signs in with valid credentials and returns the current user

- **Preconditions** — Active admin
- **Steps** — Sign in with the correct email and password, then send `GET /api/auth/me` with the session.
- **Expected** — 200 with the account ID, name, email, role and module.

### AUTH-02 · rejects a wrong password

- **Preconditions** — Active admin
- **Steps** — Submit the admin email with an incorrect password on Sign in.
- **Expected** — 401 with “Invalid email or password”.

### AUTH-03 · gives the same answer for an unknown account

- **Preconditions** — Unused email
- **Steps** — Submit the unused address with a password on Sign in.
- **Expected** — 401 with the same “Invalid email or password” message.

### AUTH-04 · rejects a deactivated account

- **Preconditions** — Deactivated test staff account
- **Steps** — Submit its previously valid credentials on Sign in.
- **Expected** — 401.

### AUTH-05 · requires a session for protected endpoints

- **Preconditions** — No session
- **Steps** — Send `GET /api/auth/me`.
- **Expected** — 401.

### AUTH-06 · revokes the session on logout

- **Preconditions** — Signed-in account
- **Steps** — Confirm `GET /api/auth/me` returns 200. Sign out and send it again.
- **Expected** — POST /api/auth/logout returns 204 and the final check returns 401.

### AUTH-07 · allows an administrator to reach the property module

- **Preconditions** — Admin
- **Steps** — Open Properties.
- **Expected** — The property list loads and GET /api/properties returns 200.

### AUTH-08 · blocks a data user assigned to a different module

- **Preconditions** — Lead-only data user
- **Steps** — Send `GET /api/properties` using the lead-only session.
- **Expected** — 403 with a module access error.

### AUTH-09 · allows a data user assigned to the property module

- **Preconditions** — Property-only data user
- **Steps** — Open Properties.
- **Expected** — The property list loads and GET /api/properties returns 200.

### AUTH-10 · resets a password through the emailed token and revokes open sessions

- **Preconditions** — Disposable active account signed in in one browser profile
- **Steps** — In a second profile, request a reset from Forgot Password. Open the console link and set a new password. Check the original session with `GET /api/auth/me`, then try signing in with each password.
- **Expected** — The reset returns 204, the old session and password return 401, and the new password works.

### AUTH-11 · does not reveal whether an email address exists

- **Preconditions** — Console mailer and an unused email
- **Steps** — Submit both a registered and an unused email on Forgot Password. Compare the confirmations and inspect the backend console.
- **Expected** — Both requests return 200 and show the same confirmation. Only the registered address produces a reset link.

### AUTH-12 · rejects an expired or reused reset token

- **Preconditions** — Disposable account with a fresh console reset link
- **Steps** — Submit the link once with a new password, then submit the same token again through `POST /api/auth/reset-password` with another valid password.
- **Expected** — First reset returns 204 and reuse returns 401. This mirrors the suite’s reuse check.

## Properties

Source suite. [properties.e2e-spec.ts](../../backend/test/properties.e2e-spec.ts)

### PROP-01 · creates a sale draft together with its sale subtype

- **Preconditions** — Admin
- **Steps** — In Properties, save a sale draft with Price Negotiable enabled and ownership type Freehold. Read `GET /api/properties/{id}`.
- **Expected** — 201 on create. Detail shows SALE, DRAFT, AVAILABLE, the sale fields and null rent.

### PROP-02 · creates a rent draft together with its rent subtype

- **Preconditions** — Admin
- **Steps** — Save a rent draft with deposit, maintenance and furnishing populated. Read `GET /api/properties/{id}`.
- **Expected** — 201 on create. Rent fields match the inputs and sale is null.

### PROP-03 · allows an incomplete draft to be saved and read back

- **Preconditions** — Admin
- **Steps** — Save a sale draft with only its listing type and city. Reopen it.
- **Expected** — Draft loads with optional sale fields, bathrooms, area and project unset.

### PROP-04 · rejects rental-only fields on a sale property

- **Preconditions** — Admin
- **Steps** — `POST /api/properties` with the sale fixture plus depositAmount 50000.
- **Expected** — 400 mentioning rental fields. No listing is created.

### PROP-05 · keeps the legacy listing value the website reads

- **Preconditions** — One sale draft and one rent draft
- **Steps** — Look up the two IDs in the property table.
- **Expected** — Their legacy listing values are buy and rent respectively.

### PROP-06 · blocks publication while required data is missing

- **Preconditions** — Draft with city, address and rooms but no price
- **Steps** — Attempt Publish and reload detail.
- **Expected** — 400 with Price in missing. The listing stays DRAFT.

### PROP-07 · publishes, unpublishes and republishes without duplicating the subtype

- **Preconditions** — Complete sale draft
- **Steps** — Publish, unpublish and publish again in property detail. Check sale_property for this ID.
- **Expected** — States are PUBLISHED, UNPUBLISHED and PUBLISHED. Publication timestamp is set and exactly one sale subtype exists.

### PROP-08 · refuses to publish an already published property

- **Preconditions** — Published listing
- **Steps** — Repeat `POST /api/properties/{id}/publish`.
- **Expected** — 409.

### PROP-09 · refuses to unpublish a draft

- **Preconditions** — Draft listing
- **Steps** — `POST /api/properties/{id}/unpublish`.
- **Expected** — 409.

### PROP-10 · rejects concurrent publication of the same property

- **Preconditions** — Complete sale draft
- **Steps** — Send two `POST /api/properties/{id}/publish` requests concurrently using the admin session.
- **Expected** — One returns 200 and one returns 409. The listing has one sale subtype and zero rent subtypes.

### PROP-11 · refuses to publish when both subtypes exist

- **Preconditions** — Complete sale draft in a disposable database
- **Steps** — Insert a rent_property row with the same property_id using a database client, then `POST /api/properties/{id}/publish`.
- **Expected** — 409 mentioning both a sale and a rental. Remove the injected test row afterward.

### PROP-12 · allows SOLD on a sale property only

- **Preconditions** — Sale listing
- **Steps** — `PATCH /api/properties/{id}/availability` first with availabilityStatus SOLD, then RENTED.
- **Expected** — 200 and SOLD for the first request. The second returns 400.

### PROP-13 · allows RENTED on a rental property only

- **Preconditions** — Rent listing
- **Steps** — `PATCH /api/properties/{id}/availability` first with availabilityStatus RENTED, then SOLD.
- **Expected** — 200 and RENTED for the first request. The second returns 400.

### PROP-14 · blocks availability changes on archived properties

- **Preconditions** — Archived listing
- **Steps** — `PATCH /api/properties/{id}/availability` with availabilityStatus ON_HOLD.
- **Expected** — 409.

### PROP-15 · archives without destroying the master or the subtype

- **Preconditions** — Published available sale listing
- **Steps** — Archive with reason “Withdrawn by owner”. Inspect property, sale_property and property_archive for the listing ID.
- **Expected** — Status becomes ARCHIVED. Master and subtype remain. The archive event records the admin, reason, previous PUBLISHED and AVAILABLE states, and a snapshot with the original ID and address.

### PROP-16 · restores a property to its previous publication state

- **Preconditions** — Published sale listing
- **Steps** — Archive and restore from property detail.
- **Expected** — Status returns to PUBLISHED and sale data is retained.

### PROP-17 · restores a never-published draft back to draft

- **Preconditions** — Never-published draft
- **Steps** — Archive and restore from property detail.
- **Expected** — Status returns to DRAFT.

### PROP-18 · records a second archive event after a restore

- **Preconditions** — Sale draft
- **Steps** — Archive, restore, then archive again. Inspect property_archive for this ID.
- **Expected** — Two archive events exist.

### PROP-19 · prevents editing an archived property

- **Preconditions** — Archived listing
- **Steps** — `PUT /api/properties/{id}` with address “New address”.
- **Expected** — 409 mentioning Archived. Address stays unchanged.

### PROP-20 · archives through DELETE without destroying the record

- **Preconditions** — Sale draft
- **Steps** — Send `DELETE /api/properties/{id}` twice. Inspect the database for the listing ID.
- **Expected** — First returns 200 with ARCHIVED and leaves the master, subtype and one archive row. Second returns 409.

### PROP-21 · refuses to archive twice without restoring

- **Preconditions** — Sale draft
- **Steps** — `POST /api/properties/{id}/archive` twice with an empty JSON object.
- **Expected** — First returns 200 and second returns 409.

### PROP-22 · links a unit to an existing project

- **Preconditions** — Project Sunrise Residency
- **Steps** — Create a sale unit linked to the project with unit identifier A-1203. Read the API detail and inspect property.project.
- **Expected** — Project ID, project name and unit identifier match. The legacy project text is Sunrise Residency.

### PROP-23 · rejects a duplicate unit identifier inside the same project

- **Preconditions** — Project with unit A-1203
- **Steps** — Create another property in that project with the same unit identifier.
- **Expected** — 409.

### PROP-24 · rejects an unknown project

- **Preconditions** — Admin and an unused project ID
- **Steps** — `POST /api/properties` with the sale fixture and projectId set to that ID.
- **Expected** — 400.

### PROP-25 · calculates aggregate availability through queries

- **Preconditions** — Project with three sale units
- **Steps** — Publish two units and set one of those to SOLD. Leave the third as an available draft. Compare `GET /api/projects/{id}/inventory` with `GET /api/projects`.
- **Expected** — Inventory counts three units, two AVAILABLE and one SOLD. The project list shows unitCount 3 and availableCount 1.

### PROP-26 · filters by listing type and paginates on the server

- **Preconditions** — Exactly two sale listings and one rental
- **Steps** — Filter to Rent in Properties. Then send `GET /api/properties?pageSize=2&page=1` and repeat with page=2.
- **Expected** — The filter returns one RENT listing. Page 1 has two rows and totalPages 2 with total 3. Page 2 has one row.

### PROP-27 · searches across address and city

- **Preconditions** — Listings with distinct cities and addresses, including one in Pune
- **Steps** — Search Properties for Pune, then for a unique address fragment.
- **Expected** — The city search returns the Pune listing and the address search returns its matching listing.

### PROP-28 · rejects an invalid page size

- **Preconditions** — Admin
- **Steps** — Send `GET /api/properties?pageSize=500`.
- **Expected** — 400.

### PROP-29 · rejects a stale update

- **Preconditions** — Editable draft
- **Steps** — Read updatedAt from `GET /api/properties/{id}`. PUT a new address with expectedUpdatedAt set to that value. PUT a different address with the original timestamp again.
- **Expected** — First update returns 200. Second returns 409 with a message that someone else changed the property.

### PROP-30 · exposes only published listings and hides sold ones from search

- **Preconditions** — Complete published available listing, complete published sold listing and draft
- **Steps** — Without signing in, send `GET /api/public/properties` and `GET /api/public/properties/{soldId}`. Unpublish the available listing and repeat the list request.
- **Expected** — Only the available published fixture appears initially. Sold detail returns 200 and SOLD. The unpublished listing disappears and the draft stays hidden.

## CRM workflows

Source suite. [crm.e2e-spec.ts](../../backend/test/crm.e2e-spec.ts)

### CRM-01 · creates and lists contacts

- **Preconditions** — No contact with the fixture phone
- **Steps** — Create Anita Desai as a Seller with phone +919820000010 and email anita@example.test. Open Contacts.
- **Expected** — Contact appears with the Seller category and zero linked leads.

### CRM-02 · rejects a duplicate phone number

- **Preconditions** — Existing contact with phone +919820000011
- **Steps** — Save a second contact with the same phone and a different name and category.
- **Expected** — 409 with an existing contact message.

### CRM-03 · updates a contact

- **Preconditions** — Existing seller
- **Steps** — Edit the contact city to Pune and reopen the contact.
- **Expected** — City persists as Pune.

### CRM-04 · creates a lead with an initial stage history entry

- **Preconditions** — Admin
- **Steps** — Create a lead from Leads and inspect `GET /api/leads/{id}`.
- **Expected** — Stage is NEW and stageHistory contains one entry into NEW.

### CRM-05 · lists unassigned leads

- **Preconditions** — One unassigned test lead
- **Steps** — Filter Leads to Unassigned or send `GET /api/leads?assignment=unassigned`.
- **Expected** — The unassigned fixture is listed.

### CRM-06 · assigns a lead and records assignment history

- **Preconditions** — Unassigned lead and active lead staff account
- **Steps** — Assign the lead to the staff member. Inspect the lead detail, then repeat `POST /api/leads/{id}/assign` with the same assignedTo.
- **Expected** — Assignee name appears and one assignment is recorded. Repeated assignment returns 409.

### CRM-07 · moves a lead between stages and requires a hold reason

- **Preconditions** — Open lead
- **Steps** — Move it to Contacted. `POST /api/leads/{id}/stage` with stage ON_HOLD and no reason, then add onHoldReason “Waiting for documents” and retry.
- **Expected** — CONTACTED saves, missing reason returns 400, and the retry saves the hold reason.

### CRM-08 · closes a lead as won and reopens it with a reason

- **Preconditions** — Open lead
- **Steps** — Close as Sale, repeat `POST /api/leads/{id}/close` with outcome SALE, then reopen with reason “Buyer returned”.
- **Expected** — The lead becomes WON with closureOutcome SALE and closedAt set. Repeated close returns 409. Reopen returns it to an open stage, sets reopenCount to 1 and leaves at least three history entries.

### CRM-09 · requires a loss reason when marking a lead lost

- **Preconditions** — Open lead
- **Steps** — `POST /api/leads/{id}/close` with outcome LOST, then retry with lossReason “Budget too low”.
- **Expected** — 400 without a reason. Retry returns 200 and sets stage LOST.

### CRM-10 · adds a requirement, matches published properties and shortlists one

- **Preconditions** — Lead and a published 2BHK sale in Mumbai priced within 10–30 million
- **Steps** — Add a Buy requirement for Mumbai, 2BHK and a budget of 10–30 million. Open matches, add the fixture to the shortlist, then remove it.
- **Expected** — The matching listing appears and shortlist membership changes after each action.

### CRM-11 · rejects an inverted budget range

- **Preconditions** — Open lead
- **Steps** — `POST /api/leads/{id}/requirements` with intent BUY, budgetMin 50000000 and budgetMax 10000000.
- **Expected** — 400.

### CRM-12 · records an interaction on the timeline

- **Preconditions** — Open lead
- **Steps** — Log a Call interaction with summary “Discussed budget” and outcome “Interested”. Reload lead detail.
- **Expected** — Timeline includes the call and summary.

### CRM-13 · creates a task, lists it as overdue and completes it

- **Preconditions** — Open lead
- **Steps** — Create a follow-up titled “Call back” due yesterday. Check the lead and the Overdue view. Complete it with notes “Spoke to the buyer”.
- **Expected** — Task appears in both views before completion and disappears from Overdue afterward.

### CRM-14 · schedules, reschedules and completes a visit

- **Preconditions** — Lead and published property
- **Steps** — Schedule a future visit, reschedule to a different date, then complete with feedback “Liked the flat” and next steps “Send price sheet”. Repeat `POST /api/site-visits/{id}/complete` with an empty object.
- **Expected** — Reschedule count becomes 1, status becomes COMPLETED, and repeated completion returns 409.

### CRM-15 · returns live metrics and staff performance

- **Preconditions** — Clean case data with one lead assigned to staff
- **Steps** — Close the lead as Sale. Open Dashboard and Reports or query `GET /api/dashboard` and `GET /api/reports/staff`.
- **Expected** — One total lead and one won lead, 100% win rate, at least one staff performance entry, and 200 with an array from the staff report.

### CRM-16 · creates a staff account that can sign in and is module-restricted

- **Preconditions** — Admin and a second browser profile
- **Steps** — Create a lead-only data user in Staff and sign in as that user in the second profile. Send GET requests to /api/leads, /api/properties and /api/staff. Deactivate the user from the admin account and retry /api/leads in the second profile.
- **Expected** — Leads returns 200 initially. Properties and Staff return 403. Deactivation revokes the staff session and Leads returns 401.

### CRM-17 · rejects a duplicate staff email

- **Preconditions** — Existing staff account
- **Steps** — Try creating another staff account with the same email.
- **Expected** — 409.

## Projects, data transfer and audit history

Source suite. [phase3.e2e-spec.ts](../../backend/test/phase3.e2e-spec.ts)

### PH3-01 · creates, updates and archives a project without deleting it

- **Preconditions** — Admin
- **Steps** — Create Skyline Heights in Pune at Baner. Edit the price range to “80L – 2.4Cr”, archive it, and compare `GET /api/projects` with `GET /api/projects?includeArchived=true`. Try `PUT /api/projects/{id}` with city Mumbai, then restore.
- **Expected** — Price range persists. Archived project appears only with archived records included. Edit returns 409 while archived. Restore makes it active again.

### PH3-02 · aggregates inventory by configuration and availability

- **Preconditions** — Project Green Meadows
- **Steps** — Link and publish two 2BHK and one 3BHK sale units in the project. Open inventory or query `GET /api/projects/{id}/inventory`.
- **Expected** — Unit count is three, with two 2BHK and one 3BHK.

### PH3-03 · exports contacts as CSV without sensitive fields

- **Preconditions** — Contact Anita Desai
- **Steps** — Export Contacts from Import/Export or `GET /api/data/export/contacts` and open the downloaded file as text.
- **Expected** — 200 with text/csv. The header includes name and the fixture is present. Password and token fields are absent.

### PH3-04 · reports invalid rows and duplicates in the preview

- **Preconditions** — Existing Anita Desai contact matching the contact CSV and no Meera Iyer fixture
- **Steps** — Preview the contact CSV in Import/Export.
- **Expected** — Three total rows, one valid, one invalid, one duplicate and two reported issues.

### PH3-05 · imports only the valid rows and reports a summary

- **Preconditions** — Same starting data as the preview case
- **Steps** — Import the contact CSV and check Contacts.
- **Expected** — One imported, one skipped and one failed. Meera Iyer is added, Anita remains a single record and Broken Row is absent.

### PH3-06 · imports leads from CSV

- **Preconditions** — No existing Nilesh Gupta fixture
- **Steps** — Import the lead CSV in Import/Export and check Leads.
- **Expected** — One imported lead and Nilesh Gupta appears in Leads.

### PH3-07 · records staff changes

- **Preconditions** — Admin
- **Steps** — Create a staff account and change its module from lead to all. Inspect crm_change_history for the account ID.
- **Expected** — At least two staff history entries capture creation and update.

## CSV fixtures

### Contacts

```csv
name,category,phone,email
Meera Iyer,LANDLORD,+919820000201,meera@example.test
Broken Row,NOT_A_CATEGORY,+919820000202,broken@example.test
Anita Desai,SELLER,+919820000010,anita@example.test
```

### Leads

```csv
name,phone,email,location
Nilesh Gupta,+919820000301,nilesh@example.test,Thane
```
