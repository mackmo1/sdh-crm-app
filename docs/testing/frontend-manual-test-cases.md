# React frontend use cases and manual test cases

Run these checks in the Step360D CRM browser UI. Record Pass, Fail or Blocked against each test ID, with the browser, viewport and observed result for failures.

## Setup

- Start the migrated local backend and run `npm run dev` from `frontend/`. Open `http://localhost:5173`.
- Use disposable CRM data. Sign in as an admin unless the test specifies another account. Use a separate browser profile for staff accounts and signed-out checks.
- Prefix fixture names with a run identifier so they are easy to find. Create a contact, an unassigned lead, a project, and a published available Mumbai sale listing with a 2BHK configuration and a price of 15,000,000. The cases below explain how to create them through the UI.
- Enable the console mailer for password reset. Use a disposable account and open its reset link from the backend terminal.

## UC-01 · Sign in and manage account access

Staff sign in, resume work after a refresh, and recover access when they forget their password.

| Test | Browser steps | Expected result |
| --- | --- | --- |
| UI-01 | In a signed-out profile, open `/properties` on the frontend. Sign in with valid credentials and refresh. | The protected page first redirects to Sign in. After signing in, the CRM shell and its account menu are visible and the session survives refresh. |
| UI-02 | Enter a valid staff email with the wrong password and submit. | An invalid credentials message appears and the sign-in form remains available for another attempt. |
| UI-03 | Use Forgot password for the disposable account. Open the logged link, set a new password, and try signing in with the old and new passwords. | A reset request confirmation appears. After reset, the old password is rejected and the new password opens the CRM. |
| UI-04 | Open the account menu, choose **Sign out**, then revisit a protected frontend URL. | Sign in is displayed again. |

## UC-02 · Find work from the dashboard and navigation

Staff use the dashboard, header search, and overdue follow-up shortcut to open relevant work.

| Test | Browser steps | Expected result |
| --- | --- | --- |
| UI-05 | Enter a unique lead name in header search and press Enter. Search again with a value that does not match. | Leads opens with the search term applied. The fixture appears for its name and the second search displays **No matching leads**. |
| UI-06 | Create an overdue task using UI-25 and refresh. Click the header bell. Return to Dashboard and click **Due today**. | The bell opens the Overdue view and shows the outstanding task. The Due today tile opens the Today view. |
| UI-07 | As an authenticated user, open an unknown frontend route such as `/qa-missing-page`. | The CRM shows its not-found screen. |

## UC-03 · Manage a property listing

Listing staff save drafts, prepare listings for publication, and maintain availability and archive states.

| Test | Browser steps | Expected result |
| --- | --- | --- |
| UI-08 | In **Properties**, open the new listing form, choose Sale, fill the basic fields with a unique address and save as a draft. Reopen it. | The saved property shows Draft and the entered values persist. |
| UI-09 | Create a Rent listing with rent, deposit and furnishing. Reopen and edit a rental field, then save. | The rental form shows rental fields and the edited value persists on reopening. |
| UI-10 | Open a draft with an address, city and configuration but no price. Confirm **Publish**. Add the price through **Edit**, save, and publish again. | The first attempt shows missing Price and leaves the listing a draft. The second shows Published. |
| UI-11 | Unpublish a published listing and then publish it again. | The visible status changes to Unpublished and then back to Published. |
| UI-12 | On a sale listing, open **Change availability** and select Sold. Repeat with Rented on a rent listing. | The selection saves immediately and persists after refresh. Rented is disabled for Sale and Sold is disabled for Rent. |
| UI-13 | Archive a published property, then use the Archived status filter to find and restore it. | The property appears under Archived with Restore available. Restoring returns it to Published. |
| UI-14 | With a mix of draft and published sale and rent listings, combine a unique address search with listing type and status filters. Clear the filters. | Results satisfy all filters. Clearing them returns the broader list. |

## UC-04 · Group units in a project

Listing staff create projects and check which units belong to each development.

| Test | Browser steps | Expected result |
| --- | --- | --- |
| UI-15 | In **Projects**, choose **New project**, enter a unique name and city, and save. Open it and edit the price range. | The project is listed and its edited price range persists after refresh. |
| UI-16 | On a property form, select the project and enter unit identifier A-1203. Save, open the project and use **View units**. | The project inventory includes the unit. View units opens Properties filtered to that project. |
| UI-17 | Archive the project from the list. Enable **Show archived**, then choose **Restore** on the project. | The archived project is hidden in the default view. After restore it appears in the default list again. |

## UC-05 · Maintain contacts and leads

Lead staff maintain contact information, qualify enquiries, assign ownership, and track outcomes.

| Test | Browser steps | Expected result |
| --- | --- | --- |
| UI-18 | In **Contacts**, choose **Add contact**, enter a name, category and unique phone, and save. Search for the contact and update its city in detail. | Search finds the contact and the city change survives refresh. |
| UI-19 | Try adding a second contact with the same phone number. | The form displays a duplicate contact error and no second record appears. |
| UI-20 | In **Leads**, create a lead with a unique name and phone and choose the existing contact. Leave the owner unassigned. Find it with the **Unassigned** filter and open it. | The lead appears in the filtered list with New stage and shows the linked contact in detail. |
| UI-21 | On the lead detail, use **Assign** to choose an active staff member. Edit the lead’s priority and save. | The assigned staff member and new priority appear in detail and persist after reload. |
| UI-22 | Use **Change stage** to move an open lead to Contacted. In **Pipeline**, move its card to On hold and enter a reason when prompted. | The card moves to On hold and the new stage is visible on the lead after refresh. |
| UI-23 | Use **Close lead** and select Lost. Try to submit without a reason, then enter one and save. Choose **Reopen lead** and provide a reason. | The form requires a loss reason. After saving, the lead shows Lost, and reopening returns it to an open stage. |
| UI-24 | Use **Log interaction** to record a Phone call with a unique summary. Reload the lead. | The interaction is visible in the lead’s activity timeline. |

## UC-06 · Match requirements and manage follow-ups and visits

Lead staff shortlist suitable listings and record the next actions on an enquiry.

| Test | Browser steps | Expected result |
| --- | --- | --- |
| UI-25 | From a lead, choose **Add task**, give it a unique title and set the due date to yesterday. Open **Follow-ups** and choose **Overdue**. Complete the task. | The task appears under Overdue before completion. It moves to the **Completed** view afterward. |
| UI-26 | Add a Buy requirement to a lead for Mumbai, 2BHK, and a budget of 10,000,000–20,000,000. Open the matching properties dialog, shortlist the matching fixture, then remove it. | The published fixture appears in the dialog and the shortlist reflects both changes. |
| UI-27 | Add a second requirement with budget minimum above budget maximum and submit. | The dialog displays a budget validation error and the requirement is not added. |
| UI-28 | From a lead, choose **Schedule**, select a published listing and enter a future time. Open **Site visits**, reschedule it, then mark it Complete with feedback. Switch to **All**. | The visit appears with the selected lead and property. Its new date is visible after rescheduling and it shows Completed in All. |
| UI-29 | Schedule another visit. In **Site visits**, select **No show** and confirm. | The visit shows No show in the unfiltered list and is absent from Upcoming. |

## UC-07 · Review reports and transfer data

Staff review CRM performance. Administrators preview imports and download records.

| Test | Browser steps | Expected result |
| --- | --- | --- |
| UI-30 | Open **Reports**, select a date range and enter the city of a lead fixture within that range. Change the city to one without matching fixtures. | The report refreshes as filters change and its figures reflect the selected scope. |
| UI-31 | As admin, open **Import / export**, select Contacts under Export, and click **Download CSV**. Open the downloaded file. | The browser downloads a CSV with a header and the matching contact data. |
| UI-32 | Create a contact named Taylor Example with phone +919820000811. Under Import choose Contacts and upload the sample below. Preview and then import the valid row. | Preview shows one valid row, one duplicate and one invalid row. The summary shows one imported, one skipped and one failed. Search for Casey Sample in Contacts to verify the import. |

```csv
name,category,phone,email
Casey Sample,BUYER,+919820000812,casey@example.test
Taylor Example,SELLER,+919820000811,taylor@example.test
Invalid Sample,NOT_A_CATEGORY,+919820000813,invalid@example.test
```

## UC-08 · Administer staff accounts

Administrators create and deactivate staff accounts with module-specific access.

| Test | Browser steps | Expected result |
| --- | --- | --- |
| UI-33 | In **Staff**, choose **Add staff**. Create a `data_user` with module `lead`, then sign in as that account in a separate profile. Open Leads and then Properties. | Leads loads. Properties shows an access error. Staff and Import / export are absent from the navigation. |
| UI-34 | As admin, deactivate the test staff account from **Staff**. In the staff profile, refresh a protected page, then try to sign in again. | The protected page requires sign-in again and the inactive account cannot sign in. |

## Frontend source

- Browser routes and page components. [App.tsx](../../frontend/src/App.tsx) · [pages](../../frontend/src/pages)
- Navigation, account menu and header shortcuts. [AppShell.tsx](../../frontend/src/components/AppShell.tsx)
- API and persistence checks are documented separately. [Backend manual test cases](manual-test-cases.md)
