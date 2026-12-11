# Appointment form — tester handover and acceptance guide

**Handover date:** 10 December 2026  
**Language:** English; the customer-facing form and Microsoft emails are in French.  
**Application baseline:** main commit [f213f50](https://github.com/perbalu/rentes-genevoises-appointment-form/commit/f213f50a4fb8da6f8d0e7a734eeefeb1c67b6b9b).  
**Test target:** [Published Webflow staging appointment page](https://rentesgenevoises-staging.webflow.io/prendre-rendez-vous).  
**Purpose:** test the current implementation with its disclosed limitations. This is a testing handover, not production release approval.

> **Staging bookings are real Microsoft bookings.** At handover, the hosted API uses `APP_ENV=test` and `BOOKING_WRITES_ENABLED=true` against the client's actual Rentes Genevoises Bookings calendar. Test mode adds test markers; it does not simulate or automatically remove appointments. A successful appointment can block a real staff calendar, create a customer contact, and send real invitations, confirmations and reminders.

## Contents

1. [Start here: practical test plan](#1-start-here-practical-test-plan)
2. [What is available and what remains open](#2-what-is-available-and-what-remains-open)
3. [System responsibilities](#3-system-responsibilities)
4. [Journeys, steps and navigation](#4-journeys-steps-and-navigation)
5. [Personal details and validation](#5-personal-details-and-validation)
6. [Appointment types and scheduling rules](#6-appointment-types-and-scheduling-rules)
7. [Selecting a slot and submitting](#7-selecting-a-slot-and-submitting)
8. [Success, refresh and calendar download](#8-success-refresh-and-calendar-download)
9. [Expected Microsoft emails](#9-expected-microsoft-emails)
10. [Checks inside the client's Bookings and staff calendar](#10-checks-inside-the-clients-bookings-and-staff-calendar)
11. [Rescheduling, cancellation and cleanup](#11-rescheduling-cancellation-and-cleanup)
12. [Callback journey: current scope](#12-callback-journey-current-scope)
13. [Test cases](#13-test-cases)
14. [Errors, uncertainty and duplicate prevention](#14-errors-uncertainty-and-duplicate-prevention)
15. [Known issue, limitations and deferred work](#15-known-issue-limitations-and-deferred-work)
16. [Evidence, bug reporting and triage](#16-evidence-bug-reporting-and-triage)
17. [Handover verification already completed](#17-handover-verification-already-completed)
18. [Technical reference for testers and developers](#18-technical-reference-for-testers-and-developers)
19. [Completion report template](#19-completion-report-template)

## 1. Start here: practical test plan

### 1.1 Run the checks that do not create bookings first

Start from the published staging URL above, without old `rdv-` query parameters. Check the initial choices, field validation, product selection, consent, mobile layout, calendar navigation and meeting-type switching. Opening dates, selecting a slot, clicking Previous and changing meeting type do **not** create an appointment.

Avoid using the standalone Netlify preview as evidence of the hosted Microsoft integration. That preview can use a demo gateway when no API URL is configured.

### 1.2 Use a small, traceable set of real test bookings

For a normal acceptance pass, plan one on-site booking and one Teams booking, then reuse those bookings for the lifecycle checks. An additional first-time-customer Teams case is useful if this path is part of the assigned test scope. Do not create a new appointment for every field-validation scenario.

Use a run identifier, for example `QA-1210-A`, in the test name and message. Use:

| Field             | Suggested test data                                                                       |
| ----------------- | ----------------------------------------------------------------------------------------- |
| Civilité          | Monsieur for one case; Madame for another                                                 |
| Prénom            | TEST                                                                                      |
| Nom de famille    | QA ONSITE QA-1210-A or QA TEAMS QA-1210-A                                                 |
| Date de naissance | 2000-01-01; synthetic data, not a customer's real birth date                              |
| Email             | An actual inbox controlled by the tester; required to verify delivery                     |
| Phone             | A valid international number controlled by the tester, or an agreed synthetic test number |
| Products          | Select at least two; include a label such as Conseil en prévoyance in one case            |
| Meeting type      | The type under test                                                                       |
| Date and time     | A free slot comfortably beyond 72 hours and within the displayed booking horizon          |

Replace the example run identifier for each deliberate new booking. Do not use another person's contact details. An address such as `example.invalid` is suitable for UI-only checks but cannot prove email delivery.

Suggested message, changing ONSITE to TEAMS as appropriate:

```text
TEST SUBMISSION — Webflow staging ONSITE booking test.
Test run: QA-1210-A
Please do not process as a real customer appointment.
Please delete after verification.
```

The API also adds its own `TEST SUBMISSION` markers. The tester's message makes the purpose understandable to the receiving staff.

### 1.3 Record and clean up each live write

For each submitted booking, record its type, name/run identifier, Swiss date/time, submission reference if available, email arrival times, and cleanup status.

Arrange access to a client calendar operator for internal checks and removal of tests that cannot be cancelled by the customer. Laurent has previously checked the internal booking details; Walid is the contact for Microsoft-side configuration.

**Known exception:** Teams confirmation currently lacks the visible customer booking-management action. Do not assume a Teams test can be removed from its confirmation email. Keep it marked and ask the calendar operator to cancel it after the required inspection. See [issue #9](https://github.com/perbalu/rentes-genevoises-appointment-form/issues/9).

## 2. What is available and what remains open

This is the status at handover; environment settings and calendar availability can change later.

| Area                                         | Current status                      | Meaning for testing                                                                     |
| -------------------------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------- |
| Published Webflow component and hosted API   | Connected and deployed from main    | Test the staging page, not localhost                                                    |
| On-site creation                             | Verified from Webflow               | Creates a real Bookings appointment                                                     |
| Teams creation                               | Verified from Webflow               | Uses a separate online service and generates a Teams link                               |
| Native confirmation and calendar invitation  | Received for both hosted routes     | Delivery must still be checked for each assigned test                                   |
| Civilité and birth date in confirmation      | Verified                            | Both appear in Vos détails                                                              |
| Multiple products in confirmation            | Verified                            | Listed in Informations supplémentaires by agreed design                                 |
| Shared staff occupancy                       | Verified                            | A booking blocks the staff interval for both meeting types                              |
| Confirmation refresh                         | Verified                            | Same-browser-tab refresh restores the acknowledged receipt                              |
| Desktop and Mobile Portrait                  | Developer checks completed          | Tester should still run their assigned browser/device pass                              |
| Native on-site reschedule/cancel             | Verified                            | Microsoft handles the management journey; our availability follows changes              |
| Teams customer reschedule/cancel entry point | Known open issue #9                 | Investigate service/API behavior; do not report the same symptom as a new unrelated bug |
| Actual external Teams joining with the host  | Not yet signed off in this handover | A delivered link alone does not prove guest admission and host participation            |
| Callback UI and receiver                     | Implemented; delivery mode is test  | Acceptance is test reception, not a real callback or email                              |
| Callback Zapier/email/CRM automation         | Deferred                            | Not expected to send anything in the current test mode                                  |
| Production activation                        | Deferred                            | Test mode and the staging domain remain in use                                          |

## 3. System responsibilities

The form is a custom React component embedded in a Webflow page. Its booking API runs in Webflow Cloud. Microsoft Bookings remains the appointment system.

| Responsibility                                            | Our form / API                                                               | Microsoft / client configuration                                        | What the tester should verify                                                |
| --------------------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Page shell and published placement                        | Webflow site and component integration                                       | —                                                                       | Correct page, functioning embedded form                                      |
| Fields, validation, steps, selections and French feedback | Yes                                                                          | —                                                                       | Usability and correct submitted values                                       |
| Mapping Teams/on-site to the correct service              | Yes                                                                          | Services must exist and be configured                                   | Correct native service and online/offline behavior                           |
| Scheduling configuration                                  | Reads and applies supported settings                                         | Business/service/staff hours, lead time, horizon and availability       | Displayed options agree with the intended service rules                      |
| Collision checks and submission recovery                  | Rechecks availability, coordinates our concurrent writes, stores the receipt | Native calendar is authoritative for external appointments              | No duplicate booking from repeated clicks/reload; occupied slots unavailable |
| Staff assignment                                          | Sends the configured staff assignment                                        | Staff membership, calendar and permissions                              | Correct staff and work-calendar entry                                        |
| Creation and persistence of native appointments           | Sends the validated Graph request                                            | Bookings creates/stores the appointment                                 | Exactly one expected native booking                                          |
| Teams link generation                                     | Selects the online service                                                   | Bookings/Teams generates the link; tenant controls admission            | Link in email/invitation; later verify external joining                      |
| Customer confirmation, meeting invite, reminders          | Requests native notification and supplies mapped data/products               | Microsoft templates, sender, delivery and service notification settings | Actual received messages and correct content                                 |
| Native email layout                                       | Supplies custom answers and extra product information                        | Microsoft renders the sections and buttons                              | Check content against the expectations below                                 |
| Reschedule/cancel page and notification                   | No custom management page is implemented                                     | Native Bookings handles these operations                                | Correct update/cancellation and corresponding availability changes           |
| Callback reception                                        | Validates and acknowledges the request                                       | Future Zapier workflow will deliver notifications/CRM actions           | Current test receipt only                                                    |
| Cleanup of real test appointments                         | Tester tracks the writes                                                     | Customer management or client operator cancels them                     | Slot released and test no longer active                                      |

A problem first seen in a Microsoft email or page is not automatically a Microsoft fault: our payload and service selection can affect it. Conversely, a correct form submission does not prove delivery, guest permissions or service configuration. Report the observed failure point; development and the Microsoft owner determine the cause.

## 4. Journeys, steps and navigation

### 4.1 The initial two choices

The first choice is between:

- **Prise de rendez-vous en ligne:** self-service booking. In this context, “en ligne” describes booking through the website; it includes both an on-site appointment and a Teams appointment.
- **Être contacté(e) par l'un de nos conseillers:** a callback request. This asks the organisation to contact the visitor; it does not reserve a calendar slot.

Initially neither choice is selected and **Suivant** is disabled. Selecting a card highlights/expands it and allows continuation.

### 4.2 Four steps

| Step label            | Self-service booking                            | Callback                                           |
| --------------------- | ----------------------------------------------- | -------------------------------------------------- |
| Préférence de contact | Choose the booking card                         | Choose the callback card                           |
| Vos informations      | Required customer details, including birth date | Customer details without a birth-date requirement  |
| Vos disponibilités    | Meeting type, date, exact slot and consent      | One or more preferred callback periods and consent |
| Confirmation          | Acknowledged appointment summary                | Acknowledged callback-request message              |

There is no separate review screen before creation. On step 3, **Confirmer is the live submission action**. Reaching step 4 requires an acknowledged successful result.

### 4.3 Navigation and state

- Previous and browser Back/Forward should respect required steps while the form is mounted.
- Returning to personal details retains entered values in the current form session. Going back to the initial choice is not a full reset.
- Changing the meeting type clears the selected date and slot, then loads that type's availability.
- Changing the date clears the slot. Changing the week clears the date and slot.
- Controls involved in a submission are locked while it is in progress.
- Once successful, the mounted form stays on confirmation when browser Back is used, preventing accidental re-submission.
- A full page reload before completion does not restore all entered personal details. It must not bypass validation or fabricate a success page.
- A completed appointment can be restored on the confirmation route in the same browser tab/session, as described in section 8. This does not make the URL a shareable customer lookup link.

Step changes are reflected in the page URL:

| Context                  | Parameters                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------ |
| Initial choice           | No form step parameters required                                                     |
| Personal details         | `rdv-flow=online&rdv-step=informations` or `rdv-flow=callback&rdv-step=informations` |
| Availability/preferences | `rdv-step=disponibilites` with the selected flow                                     |
| Acknowledged success     | `rdv-step=confirmation` with the completed flow                                      |

These parameters describe navigation, not a booking identifier or stored personal data. Typing a confirmation URL must not create an appointment or prove one exists.

## 5. Personal details and validation

| Field               | Booking flow       | Callback flow          | Expected behavior                                                                     |
| ------------------- | ------------------ | ---------------------- | ------------------------------------------------------------------------------------- |
| Civilité            | Required           | Required               | Monsieur or Madame; no automatic initial selection                                    |
| Prénom              | Required           | Required               | Blank/whitespace-only rejected                                                        |
| Nom de famille      | Required           | Required               | Blank/whitespace-only rejected                                                        |
| Date de naissance   | Required           | Not displayed/required | Valid calendar date, not later than today in Europe/Zurich                            |
| E-mail              | Required           | Required               | Basic email format validation; inbox ownership/delivery is not validated by the field |
| Numéro de téléphone | Required           | Required               | Country-aware possible-number validation; international value sent to the API         |
| Products            | At least one       | At least one           | Multiple selections allowed; toggle each independently                                |
| Message             | Optional           | Optional               | Maximum 1,000 characters                                                              |
| Privacy consent     | Required on step 3 | Required on step 3     | Confirmer remains disabled until selected                                             |

### Birth date

The approved desktop layout places birth date below Civilité, with email and phone on the same row under the two name columns. On mobile, fields stack.

The native date control can display different input formats depending on browser/OS locale. This is expected. The submitted API value is ISO `YYYY-MM-DD`; the native confirmation answer is formatted `DD.MM.YYYY`. For `2000-01-01`, expect **01.01.2000** in the email.

A valid leap date is accepted; a nonexistent or future date is not. No minimum adult age or other age-eligibility rule is implemented.

### Phone input

Switzerland (+41) is initially selected. The country dropdown supports a French country-name/calling-code search. It should open within the viewport, scroll, close with Escape/outside click and work by keyboard and touch.

Pasting a full international number can update the selected country. A country calling code alone or an impossible length must not pass. This is possible-number validation, not proof the number is assigned, reachable or SMS-verified.

### Product choices

Current defaults are:

- 3ᵉ pilier A
- 3ᵉ pilier B
- Police de libre passage
- Rente Certaine
- Revenu d'études
- Conseil en prévoyance
- Autre demande

The visible list and question can be edited in Webflow properties. Product choices are customer interests only. They do not choose a service, staff member, meeting type or a different availability calendar.

### Errors and consent

Clicking Suivant with invalid details keeps the visitor on step 2, shows French field errors and focuses the first invalid field. Previously entered valid fields remain.

The underlined **conditions relatives** link opens the privacy policy in a new tab. Returning to the original tab should preserve the in-progress form. The consent checkbox is separate from opening the link.

For API boundary testing, names are limited to 100 characters each, email to 254, and individual product labels to 200 with a maximum of 50 labels. These server bounds do not all have matching inline UI errors. Out-of-contract requests must be rejected; do not assume an unusual long-input case should create a booking.

## 6. Appointment types and scheduling rules

### 6.1 Current routes

| UI choice                          | Microsoft service                                                     | Location / result                                             |
| ---------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------- |
| Aux Rentes Genevoises              | Rendez-vous avec un conseiller dans les bureaux des Rentes Genevoises | Place du Molard 11, 1204 Genève                               |
| Visio-conférence (Microsoft Teams) | Rendez-vous avec un conseiller en visioconférence (Microsoft Teams)   | Réunion Microsoft Teams; automatically generated meeting link |

Both services use **Permanence Conseillers – Rentes Genevoises** in the same Bookings calendar.

The business/calendar identifier is **calendrierdepermanance@rentesgenevoises.ch**. The different **Permanence@rentesgenevoises.ch** address belongs to the assigned staff; it is not the business identifier. The spelling “permanance” in the calendar identifier is intentional here.

### 6.2 Current policy snapshot

| Rule                    | Configuration at handover                                            |
| ----------------------- | -------------------------------------------------------------------- |
| Scheduling timezone     | Europe/Zurich                                                        |
| Appointment duration    | 60 minutes                                                           |
| Start interval          | 60 minutes                                                           |
| Minimum notice          | 72 hours, a rolling elapsed-time limit                               |
| Advance booking horizon | 60 days                                                              |
| Pre/post buffers        | Zero for these configured services                                   |
| Weekend availability    | No bookable slots under the current hours                            |
| Staff selection         | Fixed by the integration; there is no customer-facing staff selector |

Availability is calculated using the current Microsoft business/service/staff settings and busy intervals. Do not hard-code a particular week's options in a test. Closures, holidays, working hours and existing bookings can legitimately change the result.

The 72-hour rule is not “three working days.” It can exclude a whole date or only earlier slots on the first eligible date. A partially available first date is expected.

Date buttons remain selectable for weekends and dates with no eligible slots in the displayed week. When the selected date has no candidates, the form displays:

> Il n’y a aucune disponibilité à cette date. Veuillez en choisir une autre.

This is not an API failure. Occupied individual time slots, where returned, appear unavailable and cannot be selected. Loading temporarily disables scheduling controls.

Week arrows respect the configured booking horizon. A fully booked or closed week must not prevent navigation to another permitted week.

### 6.3 Shared staff and the Teams capacity setting

Teams is configured with a maximum attendee count of two. The agreed business meaning is **one booker, up to two participants**, not two unrelated customers independently filling the same slot.

The form collects one person's details and creates one customer entry for the appointment. It has no additional-participant name/email field and sends no separate invitation to a companion.

The complete staff interval is treated as occupied once booked, across both services. A Teams booking must not leave the same time available to an on-site booker merely because its attendee capacity is two. The API does not add a second customer to an existing group appointment.

The Teams service is intentionally hidden on Microsoft's public service list. It can still be selected through the configured custom form. Its absence from the original public Bookings page is not itself a defect. The original public site offered on-site appointments only.

### 6.4 Timezone comparisons

The form uses Swiss appointment times. API receipts use UTC timestamps plus `Europe/Zurich`. Outlook or another calendar may display the event in the recipient's own calendar timezone.

For example, **14 January 2027, 09:00–10:00 Swiss time** corresponds to **08:00–09:00 UTC**. A one-hour difference between those representations is correct. Summer time has a different offset; do not apply January's offset throughout the year.

## 7. Selecting a slot and submitting

A selectable free slot is not a reservation. The “est disponible” message on step 3 is informational until Confirmer succeeds.

Confirmer requires valid details, a meeting type, selected date, available slot and consent. The sequence is:

1. The browser refreshes availability for the selected meeting type/week.
2. If the slot disappeared, became busy or changed, it clears the slot selection and asks for another time.
3. Otherwise, the API validates the request and signed slot, rechecks Microsoft settings/availability and coordinates staff occupancy with our other submissions.
4. For the capacity-two Teams route, it resolves or creates the native customer reference required by Bookings.
5. The API sends the appointment creation request and validates the response.
6. Only a matching acknowledged result opens the success page.

A new Teams customer can create a persistent Microsoft customer contact. Cancelling the appointment does not imply that this contact has been removed. Existing matching contacts are reused; the integration does not update the existing directory contact's details.

Our collision coordination covers requests through this API/database. It is not a universal Microsoft-side lock against every other booking page or manual calendar operation. External changes are checked through fresh reads, and concurrent acceptance testing should be controlled.

On a slot conflict, expect:

> Ce créneau n’est plus disponible. Veuillez sélectionner un autre horaire.

Keep the entered details, choose another time, and avoid submitting a second replacement appointment if the original result is uncertain.

## 8. Success, refresh and calendar download

### 8.1 Acknowledged appointment

The confirmation screen displays the acknowledged appointment date/time, not merely the last selection. The successful API response includes:

| Field                           | Meaning                                             |
| ------------------------------- | --------------------------------------------------- |
| `status: booked`                | The API acknowledged a matching created appointment |
| `submissionId`                  | Identifier for the attempt and diagnostics          |
| `reference`                     | Stable reference in the form `RDV-<submissionId>`   |
| `isTest: true`                  | The server classified the submission as a test      |
| `appointment.startsAt / endsAt` | UTC instants                                        |
| `appointment.timeZone`          | Europe/Zurich                                       |
| `appointment.location`          | Native configured service location                  |

The reference is available in the successful network response. It is not currently required to be visibly printed on the confirmation page.

### 8.2 Refresh behavior

After a successful booking, refresh the same confirmation tab twice. Expect the same acknowledged appointment/reference, with no second creation request.

The recovery operation uses **POST /api/bookings/status**. Despite being POST, it reads status; it does not create another appointment. Only **POST /api/bookings** is the appointment-submission route.

Recovery depends on identifiers saved in that tab's session storage. The form does not store the full customer form or receipt there. A shared URL, a new device or a lost browser session is not an equivalent recovery test. A deliberate visit to the base page without the confirmation parameters starts the normal journey.

**The success page is a creation-time receipt.** If the booking is later rescheduled or cancelled in Microsoft, this stored receipt is not a live management view and can still show the original date and booked status. Check the current appointment in Microsoft and its latest emails.

### 8.3 Ajouter au calendrier

Where enabled, this button downloads a local `rendez-vous-rentes-genevoises.ics` file containing the acknowledged start/end, service location and a stable event identifier. It does not create another Microsoft booking or send an invitation.

This local download is a simple calendar copy. It does not contain the Teams joining URL, RSVP workflow or a live update/cancellation connection to Bookings. Use the **native Microsoft invitation/email** for Teams joining and authoritative booking updates.

Importing the local file as well as accepting Microsoft's invitation can create two personal calendar entries representing one native booking. Assess booking duplicates in Bookings, not by counting imported personal-calendar copies. The downloaded copy also need not update after native rescheduling/cancellation.

## 9. Expected Microsoft emails

### 9.1 What should arrive

For a successful appointment, verify:

1. A native Bookings confirmation email.
2. A calendar invitation/event from the booking system.

The order and timing can differ. Tests observed delays of a few minutes between messages and between native page/calendar updates; this is an observation, not a delivery SLA. Record timestamps, check spam/junk if appropriate and investigate persistent missing delivery without repeatedly booking.

At handover, the observed sender is **Rentes Genevoises** from the Bookings calendar address **calendrierdepermanance@rentesgenevoises.ch**. Capitalisation and mail-client presentation can vary.

### 9.2 Confirmation content checklist

| Area                            | Expected result                                                                                 |
| ------------------------------- | ----------------------------------------------------------------------------------------------- |
| Greeting                        | Test customer's submitted name; a server-added TEST SUBMISSION prefix is expected in test mode  |
| Confirmation                    | Native successful-booking wording                                                               |
| Service name                    | Exact service matching on-site or Teams                                                         |
| Assigned staff                  | Permanence Conseillers – Rentes Genevoises                                                      |
| Date and time                   | Same appointment and duration as the acknowledged result, interpreted in the displayed timezone |
| On-site location                | Place du Molard 11, 1204 Genève                                                                 |
| Teams location                  | Réunion Microsoft Teams or the native equivalent, with a working meeting-join action/link       |
| Vos détails → Civilité          | Selected Monsieur or Madame, not blank                                                          |
| Vos détails → Date de naissance | Submitted date in DD.MM.YYYY format; 2000-01-01 becomes 01.01.2000                              |
| Informations supplémentaires    | All selected products under Produits qui vous intéressent :                                     |
| Native management action        | Available for the verified on-site flow; known missing for Teams under issue #9                 |
| Calendar attachment/invitation  | Correct event date, duration and type                                                           |

The product list preserves the chosen labels and their selection order. Product typography/capitalisation can follow the labels configured in the custom form.

**Separate product section is the accepted current design.** Products are intentionally in **Informations supplémentaires**, while Civilité and birth date remain in **Vos détails**. The original Microsoft product question is single-choice and optional; it is not used to discard all but one of the custom form's multiple selections.

Do not fail the current build because products are not under Vos détails, or because Conseil en prévoyance does not exist in the old native product dropdown.

Email and phone must be correctly associated with the appointment, but Microsoft is not required by this implementation to print them in the confirmation body. Likewise, the tester's message, submission marker and internal notes need to be checked inside Bookings; the custom form does not promise they will all be repeated in the customer-facing email.

### 9.3 Calendar invitation and Teams

Verify the invitation has the correct date/time, organiser/appointment context and location. Teams must include joining information; on-site must use the office address.

Accepting an invitation adds/responds to that existing event. It does not complete an unacknowledged form submission. Declining/removing a personal calendar event is not the cleanup procedure for the underlying Bookings appointment.

Actual external guest admission and the host's ability to run the meeting require a separate joint check with client staff. Tenant sign-in, lobby, licence and meeting policies are Microsoft/client responsibilities. Do not infer this acceptance from the presence of a link alone.

Reminder emails follow the service's configured reminders. Their scheduled delivery is not signed off just because confirmation arrived. Only keep a test booking for a reminder/meeting test if its purpose and later cleanup are tracked.

## 10. Checks inside the client's Bookings and staff calendar

A tester with only the external form/inbox cannot complete these checks alone. Ask the client calendar operator to find the test using its marked name, Swiss slot and submission reference if available.

| Check                  | Expected result                                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| Number of appointments | Exactly one for the deliberate test submission, including after double-click/confirmation refresh          |
| Service                | Correct Teams or on-site service                                                                           |
| Time                   | Same Swiss date/start/end and one-hour duration                                                            |
| Staff                  | Permanence Conseillers – Rentes Genevoises                                                                 |
| Work calendar          | Appointment appears and blocks the required interval                                                       |
| Customer               | Correct submitted name and controlled email address                                                        |
| Phone                  | Correct number stored on the appointment/customer information for that appointment                         |
| Required answers       | Correct Civilité and birth date                                                                            |
| Products               | Every selected interest visible in the appointment-specific notes                                          |
| Message                | Submitted test message retained                                                                            |
| Test marker            | TEST SUBMISSION visible in the marked customer/appointment context                                         |
| Submission trace       | Submission identifier available in appointment-specific notes/label                                        |
| Teams details          | Online appointment, meeting link present, one customer/filled attendee with the configured capacity of two |
| Staff notification     | Expected assigned-colleague notification received under client service settings                            |

A newly created standalone customer directory contact can have **no phone**, while the appointment correctly contains the phone in its customer fields. This is intentional current behavior following the verified minimal contact-creation path. Do not confuse an empty directory-contact phone with a missing appointment phone.

A test can reuse an existing native customer. Do not change or delete an established customer's directory entry to force a new-customer case.

## 11. Rescheduling, cancellation and cleanup

### 11.1 On-site management

Use the native booking-management action in the confirmation email or native invitation. On the Microsoft page:

1. Reschedule the existing appointment to another eligible slot.
2. Check the new Microsoft email, date/time and retention of customer details, answers, products and notes.
3. Reload availability in our form for both meeting types.
4. The new interval should be busy; the old interval should become available unless another appointment/rule blocks it.
5. Cancel the appointment using the native **Annuler la réservation** operation.
6. Check cancellation notification and subsequent slot release.

The Microsoft management page owns the rescheduling/cancellation rules and available choices. Those pages are outside the custom form's layout scope. Our integration responsibility is that created data is correct and new availability reflects the updated native state.

After a change, allow propagation and refresh the relevant week/type. Our confirmed-booking guard can bridge Microsoft propagation for up to about two minutes after creation; the native page also showed delayed refresh during testing. Record actual update timing rather than classifying an immediate stale view as a confirmed defect. Persistent discrepancies should be investigated.

### 11.2 Teams management: known issue

**Current observation:** the Teams confirmation has the join action but no visible booking-management/reschedule action. Customer cancellation through that missing entry point has not been completed.

Tracked in [#9 — Teams confirmation email is missing the booking-management action](https://github.com/perbalu/rentes-genevoises-appointment-form/issues/9). The shared API builder already requests `isCustomerAllowedToManageBooking=true`. The effective saved Microsoft value and service behavior still need investigation; root cause is not assigned to application code or Microsoft yet.

For Walid, the relevant setting to inspect is in **Bookings → Services → Teams service → Basic details**: **Let customers manage their appointment when it was booked by you or your staff on their behalf**. Do not change service visibility or its capacity of two as an assumed fix.

Until resolved, record Teams self-management as **known issue / blocked**. Ask the authorised calendar operator to cancel completed Teams tests in Bookings. Keeping a test for investigation is acceptable when recorded and assigned for later cleanup.

### 11.3 Cleanup record

Maintain a small list:

| Test/run            | Type             | Swiss date/time | Native booking checked | Cancelled by / when             | Slot released on both routes |
| ------------------- | ---------------- | --------------- | ---------------------- | ------------------------------- | ---------------------------- |
| Your run identifier | Teams or on-site | Selected slot   | Yes / pending          | Name/time or retained for issue | Yes / no / pending           |

Do not treat deleting an item from the tester's personal calendar as cancellation of the client booking. Contact records created for tests may require separate agreed cleanup; do not remove shared/existing contacts as part of appointment cleanup.

## 12. Callback journey: current scope

The callback card uses the same personal-details fields except birth date. Step 3 asks **À quel moment pouvons-nous vous appeler ?**

Available preferences are:

| French label     | API value |
| ---------------- | --------- |
| En matinée       | morning   |
| En après-midi    | afternoon |
| Dès 17 heures    | after17   |
| Dès que possible | asap      |

One or more preferences are allowed, including Dès que possible together with other choices. They express preferences, not reserved times. There is no exact date/slot booking, Microsoft meeting, Teams link or immediate staff-calendar block.

At handover, `CALLBACK_DELIVERY_MODE=test`:

- The receiver validates the request and exercises its duplicate-protection/storage metadata.
- A valid test can return `status: test-accepted` and a `RAPPEL-…` reference.
- It does **not** call Zapier, send confirmation/internal/CRM emails or arrange an actual callback.
- The success copy describes the intended future business journey; it must not be interpreted as proof that an advisor has received this test request.
- Submitted customer payloads are not queued in our database for later automatic delivery when Zapier is enabled.

UI validation, preference selection, consent, HTTP acknowledgement and the confirmation screen are testable now. Actual notification content, recipients, sender setup and CRM mapping are deferred automation work. These are not missing Bookings emails.

The callback's final end-to-end automation test remains pending; do not mark it signed off from the appointment booking results. Durable appointment confirmation refresh is also not a promised callback feature: callback identifiers are kept for retries of the currently mounted form, without the appointment's persistent status-recovery flow.

## 13. Test cases

Use the case IDs in reports. “Read-only” means the actions do not submit an appointment/callback; “Live” means the test deliberately writes to the configured system.

### 13.1 Form, validation and navigation

| ID    | Action                                                                                 | Expected result                                                           | Write     |
| ----- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | --------- |
| UI-01 | Open the base staging page                                                             | Neither card selected; Suivant disabled                                   | Read-only |
| UI-02 | Select each initial card                                                               | Correct highlight/expansion; Suivant enabled; no slot/appointment created | Read-only |
| UI-03 | Continue with empty personal details                                                   | Required French errors; remain on step 2                                  | Read-only |
| UI-04 | Correct one invalid field                                                              | Relevant error updates; other valid entries retained                      | Read-only |
| UI-05 | Test both Civilité values                                                              | Selection works by mouse/touch/keyboard                                   | Read-only |
| UI-06 | Enter valid, missing and malformed email values                                        | Required/basic format validation behaves correctly                        | Read-only |
| UI-07 | Test country search, valid international paste, calling-code-only and incomplete phone | Country/format updates; invalid number cannot continue                    | Read-only |
| UI-08 | Use valid leap birth date, future date and missing date in booking flow                | Valid past date accepted; missing/future rejected                         | Read-only |
| UI-09 | Select, remove and reselect multiple products                                          | At least one required; independent selection works                        | Read-only |
| UI-10 | Leave message empty, then enter up to its limit                                        | Optional, editable, limited to 1,000 characters                           | Read-only |
| UI-11 | Use Previous and browser navigation before submission                                  | Guarded steps, retained in-memory details, correct flow URL               | Read-only |
| UI-12 | Open privacy link                                                                      | New tab, correct policy, original form retained                           | Read-only |
| UI-13 | Switch callback → booking                                                              | Birth-date requirement applies when booking; no successful bypass         | Read-only |
| UI-14 | Load a step-3/confirmation URL in a fresh session without saved attempt                | No fabricated booking/confirmation and no bypass of required details      | Read-only |

### 13.2 Availability

| ID    | Action                                                          | Expected result                                                                     | Write     |
| ----- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------- | --------- |
| AV-01 | Enter booking step and select on-site                           | Current week's API availability loads                                               | Read-only |
| AV-02 | Select a date with no eligible slots, including a weekend       | Date selectable; explanatory no-availability message                                | Read-only |
| AV-03 | Check the rolling 72-hour boundary                              | Starts earlier than the deadline cannot be booked; partially eligible dates handled | Read-only |
| AV-04 | Check a known occupied slot                                     | Slot unavailable and unselectable                                                   | Read-only |
| AV-05 | Select a free slot, then change meeting type                    | Date/slot selection cleared; correct service availability reloads                   | Read-only |
| AV-06 | Change date/week                                                | Dependent selections cleared, available dates/slots match the new context           | Read-only |
| AV-07 | Navigate over a full/closed week and toward the 60-day boundary | In-range navigation allowed; horizon stops further navigation                       | Read-only |
| AV-08 | Leave type, date, slot or consent missing                       | Confirmer disabled                                                                  | Read-only |

### 13.3 Controlled submissions and lifecycle

| ID    | Action                                                                        | Expected result                                                                             | Write                                 |
| ----- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------- |
| BK-01 | Submit one marked on-site test                                                | Acknowledged correct slot; office location; native messages received                        | Live                                  |
| BK-02 | Submit one marked Teams test                                                  | Correct online service; native invite and confirmation include joining action               | Live                                  |
| BK-03 | For the controlled submission, click Confirmer rapidly twice                  | Submission locks; at most one native appointment for that submission                        | Live; reuse BK-01/02                  |
| BK-04 | Refresh the successful appointment page twice                                 | Same receipt/reference; status reads, no second create                                      | Read-only after initial booking       |
| BK-05 | Reopen the booked week for both types                                         | Same occupied staff interval unavailable on both                                            | Read-only after initial booking       |
| BK-06 | Reschedule BK-01 through Microsoft                                            | New native time/email; data retained; old time released and new time busy in both routes    | Changes real booking                  |
| BK-07 | Cancel BK-01 through Microsoft                                                | Native cancellation; slot released in both routes                                           | Cancels real booking                  |
| BK-08 | Try reaching Teams customer management from the existing confirmation         | Current known issue #9; record blocked and arrange operator cleanup                         | Read-only until operator cancellation |
| BK-09 | If assigned, book Teams with an unused controlled inbox                       | Successful native customer resolution/creation, appointment and email; phone on appointment | Additional live booking               |
| BK-10 | If jointly arranged, open Teams as external guest and join with assigned host | Expected admission/host participation; record tenant restrictions                           | Real meeting check                    |

An optional two-session collision case should use one explicitly chosen test slot and two marked attempts. At most one should create the staff booking; the losing submission should not show a false success. Check native appointment count and clean up the winner. Coordinate this case so it does not collide with a real customer. Do not run uncontrolled concurrency/load tests against the live tenant.

### 13.4 Callback and responsive/accessibility checks

| ID    | Action                                                    | Expected result                                                                       | Write                  |
| ----- | --------------------------------------------------------- | ------------------------------------------------------------------------------------- | ---------------------- |
| CB-01 | Choose callback and complete personal details             | No birth-date requirement                                                             | Read-only              |
| CB-02 | Select multiple callback preferences, including asap      | Valid independent choices; at least one required                                      | Read-only              |
| CB-03 | Leave preferences or consent missing                      | Confirmer disabled                                                                    | Read-only              |
| CB-04 | Submit a marked callback test                             | Test acknowledgement/confirmation; no Bookings appointment or outbound email expected | Test receiver metadata |
| UX-01 | Desktop and Mobile Portrait walkthrough                   | Fields/buttons usable, no unintended horizontal overflow or clipped content           | Read-only              |
| UX-02 | Open Civilité/country dropdown near viewport edge         | Options remain usable and scroll; keyboard/Escape/focus work                          | Read-only              |
| UX-03 | Tab through form, choose controls, submit invalid details | Logical focus, accessible labels/errors, visible state                                | Read-only              |
| UX-04 | Use touch with multiple products, dates, weeks and slots  | Correct selection and no accidental type/slot carry-over                              | Read-only              |

Tablet and additional browser/device checks are useful when assigned, particularly native date input and mobile dropdown behavior. Compare visual results with the approved current design. The added required birth-date layout is intentional; the surrounding Webflow header/footer are separate components.

## 14. Errors, uncertainty and duplicate prevention

### 14.1 Different outcomes require different actions

| Observation                                          | Meaning                                                       | Tester action                                                              |
| ---------------------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------- |
| No slots and normal no-availability text             | A legitimate closed/out-of-window date or no candidates       | Choose another permitted date                                              |
| Availability error banner / failed request           | Data could not be loaded                                      | Record the failure; do not interpret an error as a valid empty calendar    |
| SLOT_UNAVAILABLE                                     | Selected slot cannot be booked; the selection is cleared      | Choose another slot when no ambiguous prior creation is outstanding        |
| Ordinary known pre-creation rejection                | No acknowledged booking                                       | Capture details; retry only after the reason is understood/cleared         |
| REQUEST_IN_PROGRESS / verification message           | The original attempt is being checked                         | Wait for the bounded status check                                          |
| BOOKING_UNCERTAIN / contact-before-rebooking warning | Creation may have happened even though acknowledgement failed | Stop new booking attempts; check inbox and ask an operator to reconcile    |
| Booking success but emails delayed/missing           | Native delivery still needs verification                      | Check inbox/junk and native appointment; do not submit a replacement       |
| RATE_LIMITED / HTTP 429                              | Test traffic exceeded a configured limit                      | Respect Retry-After; coordinate testers instead of rapid retries           |
| BOOKING_NOT_CONFIGURED / writes disabled             | Environment or supported service settings are not ready       | Report to developer/operator; do not alter client settings as a workaround |

The important French uncertainty message is:

> La confirmation de votre rendez-vous n’a pas pu être vérifiée. Veuillez nous contacter avant de refaire une réservation.

A calendar invitation or confirmation can arrive after this warning. That is evidence to reconcile the original attempt, not a reason to submit again. Email absence also does not prove no booking exists.

The form can automatically read the original attempt's status for a bounded period, and restore an acknowledged booking after a same-tab reload. It does not automatically replay an ambiguous appointment creation. When status cannot be established, the warning and submission block are intentional.

Keep the original tab/session when investigating. Do not clear storage, change IDs, reopen incognito or create a fresh submission to bypass an uncertain result. An authorised operator must inspect Microsoft using the test marker/reference and settle the state. Routine testers should not edit database rows or staff claims.

If the browser cannot safely use session storage, booking is blocked with an explanatory message before appointment submission. This is preferable to an untraceable write.

### 14.2 Negative network tests

Most invalid-field checks can be performed without a write. Simulating a lost response after Confirmer, failing Microsoft or interrupting creation can leave a real appointment/customer or a held uncertain slot. Perform these cases only as an explicitly coordinated developer/operator test with reconciliation and cleanup available.

Callback uncertainty is separate: the UI asks the visitor to contact the organisation before resending. In future webhook mode, a successful HTTP acknowledgement will prove receiver acceptance, not delivery of all downstream emails or CRM actions.

## 15. Known issue, limitations and deferred work

| Item                                                               | Classification                              | Current handling                                                                       |
| ------------------------------------------------------------------ | ------------------------------------------- | -------------------------------------------------------------------------------------- |
| Teams confirmation missing customer management action              | Known defect / investigation #9             | Retest after service/API investigation; operator cleanup for retained tests            |
| Actual external Teams joining                                      | Pending acceptance check                    | Requires external tester and assigned client host                                      |
| Callback Zapier notifications and optional CRM delivery            | Deferred implementation/configuration       | Test mode does not dispatch them                                                       |
| Production domain/environment activation                           | Deferred rollout                            | Current deployment remains test; production values and origins need a separate rollout |
| Historical test bookings still in client system                    | Operational cleanup                         | Track and cancel only agreed test appointments                                         |
| Teams service hidden from native public page                       | Intentional setting                         | Custom form can use it; do not expose it as an assumed fix                             |
| Capacity two with one customer entry                               | Agreed scope                                | No automatic companion invitation or separate attendee form                            |
| Multiple products in separate email block                          | Accepted current presentation               | Informations supplémentaires, not the native single-choice product question            |
| Local .ics lacks Teams joining/management and live updates         | Current calendar-copy scope                 | Native invitation/email remains authoritative                                          |
| Success page retains creation-time values after native changes     | Current receipt scope                       | Use latest Microsoft details for current state                                         |
| Small propagation/delivery delays                                  | Observed provider behavior, not a fixed SLA | Refresh and record timing; investigate persistent discrepancies                        |
| Persistent receipt recovery across devices or lost session storage | Not implemented                             | Operator reconciliation; no public customer search                                     |
| Native booking/email/management-page visual customization          | Outside custom-form scope                   | Microsoft-owned UI; report relevant data/function failures                             |
| SMS, phone ownership or email ownership verification               | Not implemented by the form                 | Possible-number/basic email validation only                                            |

The handover does not assert production readiness or closure of the open items. Separate known limitations from regressions in the assigned test report.

## 16. Evidence, bug reporting and triage

For each defect, capture:

1. A clear title and case ID.
2. Staging page, browser/version, device and viewport/orientation.
3. Date/time of the test with timezone.
4. Meeting type, Swiss appointment slot and marked test run.
5. Exact reproduction steps, expected result and actual result.
6. Whether a success page, confirmation email, calendar invitation and native appointment exist.
7. Submission ID / RDV reference if available.
8. HTTP status and safe error code; developer-provided request/correlation IDs when available.
9. Cleanup status and whether a calendar operator has checked for a duplicate.

Example:

```text
Title: [Teams][QA-1210-A] Confirmation has no booking-management action
Environment: Webflow staging, APP_ENV=test
Browser/device: ...
Case: BK-08
Swiss slot: ...
Expected: Customer can reach native reschedule/cancel controls
Actual: Join action present, no management action visible
Booking/email/calendar: ...
Reference/submission ID: ...
Known issue: #9
Cleanup: retained for investigation / cancelled by ...
```

For an API failure, development can use Webflow Cloud runtime logs to identify `booking_failed` and its safe Microsoft operation/status/request IDs. A failure at `create-customer` differs from a failure at `create-appointment`. A health check alone cannot establish what happened.

Do not attach full request bodies or unredacted HAR files to public tickets. They can contain personal details and the per-attempt `recoveryToken`. Keep access tokens, private keys, secrets, private webhook URLs, recovery tokens, and Teams joining URLs/passcodes out of public reports. Redact screenshots as needed; the application test name and timing usually provide enough context for the initial report.

### Triage owner

| Symptom                                                     | First contact                             | Follow-up                                                         |
| ----------------------------------------------------------- | ----------------------------------------- | ----------------------------------------------------------------- |
| Field, layout, validation, selected type/slot or step error | Bálint / application developer            | Verify against component and request                              |
| Wrong/missing submitted value in native appointment         | Application developer + calendar operator | Compare payload mapping and native saved data                     |
| Staff/service/hours/Teams permission setting                | Walid / Microsoft administrator           | Developer assists with scoped diagnostics                         |
| Native booking missing, duplicate, or uncertainty           | Developer + client calendar operator      | Reconcile before another write                                    |
| Missing native email/management action                      | Microsoft owner + developer               | Check saved appointment and service settings; do not assume cause |
| Callback automation/email/CRM after future hookup           | Zapier/automation owner                   | Verify mappings, recipients and downstream execution              |
| Cleanup of client calendar tests                            | Tester + authorised calendar operator     | Record cancellation and slot release                              |

## 17. Handover verification already completed

The following are developer/operator checks, not a substitute for the tester's independent result.

- The code was merged into main and the API deployed to the staging Cloud mount.
- Hosted database tables and Microsoft configuration were checked.
- The real hosted availability endpoint returned valid on-site and Teams data.
- Developer browser checks verified the required birth-date layout, type switching, selection resets, weekend/no-slot messaging and unavailable slots.
- Hosted Teams submission received acknowledged booked status, native invitation and confirmation. Civilité, birth date and all selected products were visible as expected.
- The successful hosted Teams confirmation survived repeated same-tab refresh.
- Read-only availability checks showed that Teams booking's interval busy on both routes.
- Hosted on-site booking received confirmation/invitation with the office address.
- The operator reported the Mobile Portrait walkthrough as working.
- The operator cancelled the hosted on-site test; API checks showed the interval free again on both routes.
- Earlier local-to-Microsoft tests covered both routes, saved contact/answer/notes data, new and existing Teams customers, rescheduling and availability propagation. Laurent confirmed the internal data/notification checks for those earlier on-site and Teams tests.

### Specific recent test state at handover

| Marked test                          | Swiss slot                             | State on 10 December 2026                                                                       |
| ------------------------------------ | -------------------------------------- | ----------------------------------------------------------------------------------------------- |
| TEST SUBMISSION — TEST WEBFLOW TEAMS | Thursday, 14 January 2027, 09:00–10:00 | Confirmed; retained because customer-management action is missing; interval busy on both routes |
| Hosted Webflow on-site test          | Tuesday, 12 January 2027, 11:00–12:00  | Cancelled by operator; interval subsequently free on both routes                                |

These are historical facts, not slots for the tester to assume are currently available. Recheck before any new booking. Other older tests may remain; request the operator's list before cleanup.

Automated verification for the application baseline had passed: 169 frontend tests, 536 backend tests, 9 compiled runtime scenarios, frontend/API type checks and production build checks. Automated checks do not prove live email delivery, native calendar visibility, external Teams admission or future production configuration.

## 18. Technical reference for testers and developers

### 18.1 Public staging endpoints

The common API base is:

```text
https://rentesgenevoises-staging.webflow.io/appointment-api/api
```

| Endpoint under that base                              | Method | Purpose / side effect                                             |
| ----------------------------------------------------- | ------ | ----------------------------------------------------------------- |
| /availability?weekStart=YYYY-MM-DD&meetingType=onSite | GET    | Read a Monday-based week                                          |
| /availability?weekStart=YYYY-MM-DD&meetingType=teams  | GET    | Read Teams availability                                           |
| /bookings                                             | POST   | Submit a real appointment attempt                                 |
| /bookings/status                                      | POST   | Read-only lookup using the original attempt's recovery capability |
| /booking-health                                       | GET    | Booking storage/configuration/write-readiness status              |
| /callback                                             | POST   | Callback reception; current mode acknowledges tests only          |
| /health                                               | GET    | Callback receiver health, separate from booking health            |

Use the form for ordinary manual submission tests. Do not replay captured booking POSTs in tools as a routine test step.

At handover, booking health reports `ready=true`, `environment=test`, `storageReady=true`, `providerConfigured=true` and `writesEnabled=true`. Its `microsoftAccess=not-checked` field is expected: health checks configuration/storage, not live Graph access or email delivery. Successful availability and booking are separate evidence.

### 18.2 Server-owned destination mapping

| Item                | Identifier                                 |
| ------------------- | ------------------------------------------ |
| Bookings business   | calendrierdepermanance@rentesgenevoises.ch |
| On-site service     | 6cfea5b6-5863-491a-9926-5353e4d6188f       |
| Teams service       | 204b3fd9-5f60-4e73-8013-9ab4ac83b6ca       |
| Assigned staff      | 13ec0073-c5d3-413d-9810-aca8deb7a486       |
| Civilité question   | f5852496-82ac-4b2d-9fb0-f220220c6307       |
| Birth-date question | db580ff9-cc54-438d-9a83-3b60cc76155c       |

These are server settings, not customer-entered fields. Testers should not edit them or request broader Microsoft permissions to troubleshoot a UI symptom. No Microsoft credentials are needed in the form or browser to make a normal customer booking.

### 18.3 Current traffic limits

| Route                   | Per public IP / 10-minute window | Global / hour |
| ----------------------- | -------------------------------- | ------------- |
| Availability            | 60                               | 2,000         |
| Appointment submission  | 10                               | 200           |
| Booking status recovery | 30                               | 600           |
| Callback submission     | 10                               | 200           |

Invalid and duplicate attempts can consume limits. Multiple testers behind the same company network may share the public-IP bucket. Rapid week/type changes and repeated refreshes can exhaust reads without any booking. Rate limiting is not an invitation to switch networks or flood the service; space test cases and use the response's Retry-After guidance.

### 18.4 Data handling relevant to testing

- Submitted appointment details are sent to the configured Microsoft Bookings system.
- Our booking database stores operational identifiers/hashes/states, limited provider references and the acknowledged appointment receipt, not the submitted name, contact fields, birth date or free-text message.
- The birth date is a mapped custom answer, excluded from our receipt, general staff notes, logs and browser recovery storage.
- Browser session storage contains only opaque attempt/recovery identifiers, not the full customer form.
- Current callback test mode stores reception/deduplication metadata, without retaining a customer payload for future delivery.
- These implementation properties are not a tenant-wide data-retention or compliance statement. Microsoft and future automation storage are managed under the client's settings.

### 18.5 Further references

- [Application README](../README.md)
- [Booking API and durable recovery](booking-api.md)
- [Microsoft integration implementation notes](microsoft-bookings-integration.md)
- [Callback integration and future Zapier handoff](callback-integration.md)
- [Open Teams management issue #9](https://github.com/perbalu/rentes-genevoises-appointment-form/issues/9)
- [Microsoft: customer booking management](https://learn.microsoft.com/en-us/microsoft-365/bookings/customers-manage-booking?view=o365-worldwide)
- [Microsoft Graph: bookingAppointment resource](https://learn.microsoft.com/en-us/graph/api/resources/bookingappointment?view=graph-rest-1.0)

This dated handover defines the current staging test baseline. Some implementation/setup notes were written before the rollout and contain historical “not deployed” or “not yet verified” statements; use this guide's dated status for the present acceptance scope.

## 19. Completion report template

```text
Test run / tester:
Date and timezone:
Application commit / environment:
Browsers / devices:

Passed cases:
Failed cases and links:
Known issue #9: reproduced / not retested / resolved and verified
Deferred / blocked checks:
Callback tested in receiver-only mode: yes / no
External Teams joining with host verified: yes / no

Live appointments created:
- Run ID, type, Swiss slot, reference, native result, email result

Lifecycle:
- Reschedule result:
- Cancellation result:
- Shared availability after each change:

Cleanup:
- Cancelled tests:
- Tests retained, reason and cleanup owner:
- Any customer-contact cleanup agreed with operator:

Conclusion:
- Accepted for the assigned staging scope / accepted with stated issues /
  not accepted, with reasons.
- Production and deferred automation items remain separately tracked.
```
