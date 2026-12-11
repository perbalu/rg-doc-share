# Appointment Form — component and Webflow editing guide

**Updated:** 10 December 2026  
**For:** content editors, Webflow designers and project owners  
**Component:** Appointment Form, in the Forms group  
**Code library:** Rentes Genevoises Appointment

Use this guide to understand what the component does, how to use it in Webflow, and where each kind of change belongs. For acceptance cases and detailed email/calendar checks, use the separate [tester handover](appointment-form-testing-handover.md).

> **Current staging behavior:** submitting an appointment creates a real, test-marked booking in the client's Microsoft calendar. The callback journey is currently connected to a test receiver and does not send notifications or arrange a real callback.

## Contents

1. [What the component is](#1-what-the-component-is)
2. [The two customer journeys](#2-the-two-customer-journeys)
3. [What happens when someone books](#3-what-happens-when-someone-books)
4. [Using the component in Webflow](#4-using-the-component-in-webflow)
5. [Where to make a change](#5-where-to-make-a-change)
6. [Complete Webflow property reference](#6-complete-webflow-property-reference)
7. [Common editing tasks](#7-common-editing-tasks)
8. [Defaults, empty values and configuration files](#8-defaults-empty-values-and-configuration-files)
9. [Microsoft and backend settings](#9-microsoft-and-backend-settings)
10. [Confirmation, emails and later changes](#10-confirmation-emails-and-later-changes)
11. [Publishing and updating](#11-publishing-and-updating)
12. [Current boundaries and pending work](#12-current-boundaries-and-pending-work)
13. [Reference files and further reading](#13-reference-files-and-further-reading)

## 1. What the component is

Appointment Form is one custom React component imported into Webflow as a **Code Component** through DevLink. Webflow owns the surrounding page: navigation, hero, normal page sections and footer. The component owns its interactive form, step navigation, validation, date/slot choices and success screens.

It is configured through **props**, meaning the named settings shown when the component instance is selected. Some props change visible content, such as a card title. Two props connect the component to its public API endpoints.

It is not a native Webflow Form Block. Submissions go to the project's API, then to the configured destination. They are not registered as ordinary submissions in Webflow Forms, and changing native Webflow form email settings does not change this component's notifications.

The form already contains its responsive behavior, custom dropdowns, transitions and Alaska font. Routine content editing does not require rebuilding the form or changing its layout.

## 2. The two customer journeys

### 2.1 Self-service appointment booking

The first card is **Prise de rendez-vous en ligne**. Here, “en ligne” means that the visitor makes a booking on the website; it does not mean that the appointment must be a video call.

The customer progresses through:

| Step                  | What the customer does                                                                                   |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Préférence de contact | Selects the self-service booking card                                                                    |
| Vos informations      | Enters Civilité, first/last name, birth date, email, phone, one or more products and an optional message |
| Vos disponibilités    | Chooses Teams or on-site, a date, an available time slot and privacy consent                             |
| Confirmation          | Sees the acknowledged appointment date/time, with an optional calendar-download button                   |

**Confirmer on step 3 submits the appointment.** Step 4 is the success screen, not an additional review/approval step.

### 2.2 Callback request

The second card is **Être contacté(e) par l'un de nos conseillers**. It lets the visitor express a preference to be called by the organisation.

| Step                  | What the customer does                                                                                               |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Préférence de contact | Selects the callback card                                                                                            |
| Vos informations      | Enters the shared contact details, products and optional message; birth date is not required/displayed for this flow |
| Vos disponibilités    | Selects one or more callback periods and privacy consent                                                             |
| Confirmation          | Sees acknowledgement of the callback request                                                                         |

The callback periods are **En matinée**, **En après-midi**, **Dès 17 heures** and **Dès que possible**. More than one can be selected. They are preferences, not reserved appointments.

This journey does not choose an exact date/time, block the Microsoft calendar or create a Teams meeting. The intended delivery path is through the callback API and future Zapier automation.

**At the current handover, callback delivery is in test mode.** The receiver can acknowledge a test submission, but it does not forward it to Zapier, notify staff, email the customer or queue the contact details for later automatic delivery. The website's callback success copy describes the intended business process; the automation still needs to be connected.

### 2.3 Shared form behavior

- No initial card is selected automatically.
- Civilité, names, email, phone and at least one product are required in both journeys.
- Birth date is additionally required for appointment booking.
- Message is optional and currently limited to 1,000 characters.
- Consent is required before either final submission.
- Previous navigation retains entered values while the form remains open.
- A full page reload does not restore all unsubmitted personal details.
- In the booking flow, changing meeting type clears the selected date and slot; changing a date clears the slot.
- The step indicator and URL change as the visitor progresses. Separate Webflow pages are not needed for the four screens.

For example, the availability screen can use
`?rdv-flow=online&rdv-step=disponibilites` on the same host page. These are form
states, not separate landing pages. A confirmation URL alone does not provide
access to a customer's booking. The component also exposes a step-view event for
analytics integration; the website's actual tracking and consent setup are
configured separately.

## 3. What happens when someone books

### 3.1 Choosing a meeting type selects a real service

The API has a separate Microsoft Bookings service for each meeting type:

| Customer choice                    | Result                                                                 |
| ---------------------------------- | ---------------------------------------------------------------------- |
| Aux Rentes Genevoises              | An on-site appointment at Place du Molard 11, 1204 Genève              |
| Visio-conférence (Microsoft Teams) | An online appointment with a Teams meeting link generated by Microsoft |

Both currently use **Permanence Conseillers – Rentes Genevoises** in the same booking calendar. The choice is more than a note for staff: it determines which service is used for availability and creation.

Selected products are interests only. They do not select a different advisor, calendar or meeting service.

### 3.2 Availability comes from the configured calendar

The form asks the API for available dates and times. The API reads Microsoft settings and staff/calendar availability, applies the supported booking rules and returns selectable slots.

The current service setup uses:

- One-hour appointments and one-hour start intervals.
- At least 72 hours' notice, measured as elapsed time rather than working days.
- A 60-day advance booking horizon.
- Europe/Zurich appointment times.
- No weekend availability under the present working hours.

These are calendar/service rules, not values changed by editing a card description in Webflow. Changing the words “1 heure” in a prop does not change the actual appointment duration.

A date without eligible slots can still be selected so the form can explain that no time is available. An occupied time slot cannot be selected. A slot displayed as free is not reserved merely by clicking it.

### 3.3 Confirmation creates the appointment

When the customer clicks Confirmer:

1. The form refreshes the selected slot's availability.
2. The API validates the details and checks the staff interval again.
3. For the Teams service, the API resolves or creates the native customer reference required by its capacity setting.
4. The API requests creation of the appointment in Microsoft Bookings.
5. The form displays success only after receiving an acknowledged matching appointment.

If the time has become unavailable, the form asks the customer to choose another. If the result cannot be established, it asks the customer to contact the organisation before booking again, because a booking may already exist.

### 3.4 Microsoft sends the appointment messages

Microsoft Bookings owns the native confirmation email, calendar invitation and Teams link. The custom API supplies the selected service, customer details, required answers, product summary and appointment notes.

The custom form does not operate a separate appointment-email sender. Editing the Webflow success message does not edit the Microsoft confirmation email.

The same staff member is used by both meeting types, so a booked interval is unavailable across both. The Teams service's capacity of two means **one booker, up to two participants** for the agreed flow. The form collects one customer's details; it has no companion-details field and does not separately invite a second participant.

## 4. Using the component in Webflow

### 4.1 Add or locate the existing instance

For the existing appointment page, select the current **Appointment Form** instance in the Navigator or canvas.

For a new page in a site where the library is installed, add **Appointment Form** from the **Components panel**, under its library/group, inside an ordinary page section or div.

Use **one form instance per page**. The component manages shared page-level step parameters and its own field identifiers; simultaneous independent copies on the same page are not supported.

Place it outside another **Form Block**: the component already renders its own forms.

### 4.2 Edit the instance's properties

1. Select the Appointment Form instance.
2. Use its property controls in the right panel.
3. Find the relevant group, such as **Step 2 – Products** or **Legal**.
4. Edit the values and check the page preview.
5. Publish the site to apply the content changes to the published page.

The editor needs permission to edit these properties and publish as appropriate. This guide describes the component's capabilities, not a guarantee that every Webflow role has every permission.

The existing page is:

[Webflow staging appointment page](https://rentesgenevoises-staging.webflow.io/prendre-rendez-vous)

### 4.3 Keep the component connected

The two **Integration** properties must point to the public API receiver. Their current staging values are documented below. Ordinary content changes should retain the existing connection.

The installed library is **Rentes Genevoises Appointment**, with library ID `rentes-genevoises-appointment`. Keep using that library for updates rather than replacing the form with an unrelated copy.

### 4.4 Page styling and internal styling are different

The page's normal Webflow elements remain editable in Designer. The form's internal fields, grids, dropdowns and animations are implemented in code and are not ordinary native form elements to rearrange in the Navigator.

Use the exposed props for content. Internal layout/style changes belong to the component's development workflow, based on the approved Figma design. Preserve existing responsive behavior, animation and surrounding Relume/Client-First structure when making page changes.

## 5. Where to make a change

| Desired change                                                       | Where it belongs                                                | Who normally handles it                 |
| -------------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------- |
| Card titles, descriptions, images and three benefit texts            | Component props in Webflow                                      | Content editor/designer                 |
| Step headings and introductory text                                  | Component props in Webflow                                      | Content editor/designer                 |
| Product question and product options                                 | Component props in Webflow                                      | Content editor/designer                 |
| Website success messages and main button labels                      | Component props in Webflow                                      | Content editor/designer                 |
| Existing-client link and privacy text/link                           | Component props in Webflow                                      | Content editor/designer                 |
| Show/hide the local Add to Calendar button                           | Component prop in Webflow                                       | Content editor/designer                 |
| Individual field labels, placeholders and validation/error wording   | `uiMessages.ts`                                                 | Developer                               |
| Initial phone country, display locale and calendar-download defaults | `operationalConfig.ts`, with any required coordinated changes   | Developer                               |
| Whether a field is required, a new field or a different flow         | Form, validation and API code; Microsoft mapping where relevant | Developer with business/Microsoft owner |
| Internal colors, spacing, field layout or animation                  | Component CSS/code and approved design                          | Developer/designer                      |
| Appointment duration, staff working hours, lead time and reminders   | Microsoft Bookings settings within supported policies           | Microsoft/calendar owner                |
| Calendar/service/staff destination, test mode and write switch       | Backend environment configuration                               | Developer/operator                      |
| Native appointment-email sender/template and Teams access policies   | Microsoft configuration                                         | Microsoft owner                         |
| Callback recipients, sender, notifications and CRM actions           | Future Zapier/automation configuration                          | Automation owner                        |

## 6. Complete Webflow property reference

There are currently **42 exposed props in 13 groups**. The group and display-name columns match the declaration used by Webflow. The internal names are included so a developer can locate the corresponding setting.

**Text** means plain text, not a Rich Text field. A prop value can change words without changing the associated validation, service or action.

### 6.1 Integration — technical connection

| Webflow name         | Internal prop       | Type | Purpose                                                                                     |
| -------------------- | ------------------- | ---- | ------------------------------------------------------------------------------------------- |
| Booking API base URL | `bookingApiBaseUrl` | Text | Public API base for availability, appointment creation and receipt recovery; ends in `/api` |
| Callback API URL     | `callbackApiUrl`    | Text | Full public callback receiver URL; ends in `/api/callback`                                  |

Current staging values:

```text
Booking API base URL
https://rentesgenevoises-staging.webflow.io/appointment-api/api

Callback API URL
https://rentesgenevoises-staging.webflow.io/appointment-api/api/callback
```

Both default to empty in a newly added unconfigured component. Missing/failed connections cannot produce a real success result in the Webflow component.

These are public endpoint addresses, not secrets. Microsoft credentials, private keys, a Zapier Catch Hook URL and recipient addresses do not belong in these props. The callback URL is the receiver endpoint, not the private Zapier webhook.

### 6.2 General — existing-client message

This message appears on the initial choice screen.

| Webflow name         | Internal prop             | Type | Purpose                                            |
| -------------------- | ------------------------- | ---- | -------------------------------------------------- |
| Lead                 | `existingClientLead`      | Text | Opening emphasis, default Déjà client ?            |
| Message              | `existingClientText`      | Text | Text introducing the existing-client portal        |
| Link label           | `existingClientLinkLabel` | Text | Visible portal-link text                           |
| Existing client link | `existingClientLink`      | Link | Actual destination; falls back to `/espace-assure` |

The link's wording and destination are separate settings. An existing-client link can use the provided link target; this is independent of the privacy link's forced new-tab behavior.

### 6.3 Step 1 – Choice

| Webflow name   | Internal prop         | Type | Purpose                               |
| -------------- | --------------------- | ---- | ------------------------------------- |
| Heading        | `choiceHeading`       | Text | Heading above the two initial cards   |
| Introduction   | `choiceIntroduction`  | Text | Optional introduction; empty hides it |
| Selected badge | `selectedChoiceLabel` | Text | Selection badge, default Votre choix  |

### 6.4 Step 1 – Online card

“Online card” is the self-service booking card, covering both Teams and on-site appointments later in the journey.

| Webflow name | Internal prop              | Type  | Purpose                                             |
| ------------ | -------------------------- | ----- | --------------------------------------------------- |
| Image        | `onlineChoiceImage`        | Image | Booking-card image; falls back to the bundled image |
| Title        | `onlineChoiceTitle`        | Text  | Card title                                          |
| Description  | `onlineChoiceDescription`  | Text  | Short description of the appointment offer          |
| Benefit 1    | `onlineChoiceBenefitOne`   | Text  | First benefit                                       |
| Benefit 2    | `onlineChoiceBenefitTwo`   | Text  | Second benefit                                      |
| Benefit 3    | `onlineChoiceBenefitThree` | Text  | Third benefit                                       |

### 6.5 Step 1 – Callback card

| Webflow name | Internal prop                | Type  | Purpose                                              |
| ------------ | ---------------------------- | ----- | ---------------------------------------------------- |
| Image        | `callbackChoiceImage`        | Image | Callback-card image; falls back to the bundled image |
| Title        | `callbackChoiceTitle`        | Text  | Callback-card title                                  |
| Description  | `callbackChoiceDescription`  | Text  | Explains the callback offer                          |
| Benefit 1    | `callbackChoiceBenefitOne`   | Text  | First benefit                                        |
| Benefit 2    | `callbackChoiceBenefitTwo`   | Text  | Second benefit                                       |
| Benefit 3    | `callbackChoiceBenefitThree` | Text  | Third benefit                                        |

Each card has three fixed benefit slots. Clearing a benefit's text does not introduce a new visibility rule for its row/icon. Adding/removing benefit slots or hiding an entire card requires a component change.

### 6.6 Step 2 – Personal details

Shared by both journeys.

| Webflow name | Internal prop                 | Type | Purpose                                         |
| ------------ | ----------------------------- | ---- | ----------------------------------------------- |
| Heading      | `personalDetailsHeading`      | Text | Heading above personal details                  |
| Introduction | `personalDetailsIntroduction` | Text | Optional introductory paragraph; empty hides it |

Individual labels such as Civilité, Date de naissance and E-mail are not these props; they are part of the central UI wording.

### 6.7 Step 2 – Products

| Webflow name | Internal prop      | Type | Purpose                                 |
| ------------ | ------------------ | ---- | --------------------------------------- |
| Question     | `productsQuestion` | Text | Question above the product choices      |
| Products     | `productsList`     | Text | Product names separated with semicolons |

These settings affect the choices in both journeys. The product list is not a Microsoft service selector or a CMS collection of appointments.

### 6.8 Step 3 – Online booking

Shared by the Teams and on-site selections.

| Webflow name | Internal prop         | Type | Purpose                               |
| ------------ | --------------------- | ---- | ------------------------------------- |
| Heading      | `bookingHeading`      | Text | Main meeting-type heading             |
| Introduction | `bookingIntroduction` | Text | Optional introduction; empty hides it |

The meeting-type labels, date heading, slot heading, date buttons and no-availability message are not exposed in this group.

### 6.9 Step 3 – Callback

| Webflow name | Internal prop          | Type | Purpose                                             |
| ------------ | ---------------------- | ---- | --------------------------------------------------- |
| Heading      | `callbackHeading`      | Text | Main callback-preference question                   |
| Introduction | `callbackIntroduction` | Text | Introductory text above the choices; empty hides it |

The four individual preference labels are maintained in the UI wording file.

### 6.10 Step 4 – Online confirmation

Shared by successful on-site and Teams bookings.

| Webflow name | Internal prop               | Type | Purpose                   |
| ------------ | --------------------------- | ---- | ------------------------- |
| Heading      | `onlineConfirmationHeading` | Text | Website success heading   |
| Message      | `onlineConfirmationMessage` | Text | Website success paragraph |

These props do not edit the native Microsoft email. The confirmed appointment date/time is generated from the acknowledged receipt, not typed into a prop.

### 6.11 Step 4 – Callback confirmation

| Webflow name | Internal prop                 | Type | Purpose                            |
| ------------ | ----------------------------- | ---- | ---------------------------------- |
| Heading      | `callbackConfirmationHeading` | Text | Website callback success heading   |
| Message      | `callbackConfirmationMessage` | Text | Website callback success paragraph |

Changing this message does not turn on callback delivery or notify an advisor.

### 6.12 Buttons

| Webflow name           | Internal prop              | Type       | Purpose                                                                       |
| ---------------------- | -------------------------- | ---------- | ----------------------------------------------------------------------------- |
| Next button            | `nextButtonLabel`          | Text       | Shared next-step label, default Suivant                                       |
| Previous button        | `previousButtonLabel`      | Text       | Shared previous-step label, default Précédent                                 |
| Confirm button         | `confirmButtonLabel`       | Text       | Shared submission label, default Confirmer                                    |
| Add to calendar button | `addToCalendarButtonLabel` | Text       | Local calendar-download label                                                 |
| Show add to calendar   | `showAddToCalendar`        | Visibility | Shows/hides the download button on the appointment success screen; default on |

Changing a button label does not change what the button does. The visibility toggle affects the website's local download only; Microsoft can still send its native calendar invitation.

### 6.13 Legal

Shared by both submission flows.

| Webflow name        | Internal prop             | Type | Purpose                                                            |
| ------------------- | ------------------------- | ---- | ------------------------------------------------------------------ |
| Text before link    | `privacyConsentPrefix`    | Text | Opening text, default J'accepte les                                |
| Link label          | `privacyConsentLinkLabel` | Text | Clickable words, default conditions relatives                      |
| Text after link     | `privacyConsentSuffix`    | Text | Remaining consent wording                                          |
| Privacy policy link | `privacyPolicyLink`       | Link | Actual policy destination; falls back to `/protection-des-donnees` |

The privacy link always opens in a new tab so the visitor can retain the form. Opening it does not tick consent.

Use a working policy destination. A relative path is resolved against the host page's origin when submitted; a full HTTPS URL is also supported. A `#` placeholder is not a valid submission policy URL. The current staging flow has been used with the existing site's [privacy policy](https://rentesgenevoises.ch/protection-des-donnees).

## 7. Common editing tasks

### 7.1 Add, remove or reorder product interests

1. Select the Appointment Form instance.
2. Open **Step 2 – Products**.
3. Edit **Products**, using `;` between names.
4. Update **Question** if required.
5. Check the form and publish.

Example:

```text
3ᵉ pilier A; 3ᵉ pilier B; Police de libre passage; Conseil en prévoyance; Autre demande
```

How the list is interpreted:

- Order in the prop sets the display order.
- Leading/trailing spaces are removed; repeated internal spaces are collapsed.
- Empty entries and duplicate names are ignored, keeping the first spelling.
- The list is not fixed to seven options.
- A semicolon is a separator and cannot be part of a single product name.
- A blank/separator-only list restores the seven defaults; it does not remove all products.
- At least one choice is still required. Removing the asterisk from the question does not make the selection optional.

The actual chosen labels are passed as text to the API. They appear in appointment notes and the separate product summary in the native confirmation. Future automation/CRM mappings must account for any label changes.

### 7.2 Change the card content

Use the relevant **Step 1 – Online card** or **Step 1 – Callback card** group. Replace the image, title, description and benefit texts, then check desktop and Mobile Portrait.

An image replacement uses the existing image frame/cropping behavior; it does not redefine the layout. There is no separate Webflow prop for changing the image aspect ratio, card animation or number of benefit rows.

### 7.3 Change a success message

Edit the appropriate **Step 4** group's Heading and Message.

This changes the page the customer sees after acknowledgement. It does not change the Bookings service name, the Microsoft confirmation text, delivery timing or whether callback automation is enabled.

### 7.4 Hide the optional calendar download

Set **Buttons → Show add to calendar** off and publish.

The booking still exists. Native Microsoft invitation delivery and Teams-link generation are unaffected.

### 7.5 Update the privacy destination

Change **Legal → Privacy policy link**, update its visible text separately if needed, and publish. The checkbox requirement remains in force.

### 7.6 Reuse the component on another page or site

Use the installed code library, configure the intended page instance and keep one form per page. Different instances on different pages can have different copy/products.

For another site/domain, installation alone is not enough: a developer/operator must confirm the API URLs, allowed website origin and intended booking destination. Do not copy the staging endpoints into a production site as an assumed production setup.

## 8. Defaults, empty values and configuration files

### 8.1 How defaults and props work

The code supplies default content. A Webflow instance supplies its prop values. The content resolver combines them.

For most Text props, an explicitly empty string remains empty; it is not automatically replaced by the default. Missing values use the default. The Introduction fields are deliberately hidden when empty.

There are specific fallbacks:

| Setting                                    | Empty/missing behavior                                  |
| ------------------------------------------ | ------------------------------------------------------- |
| Product question                           | Restores the default question                           |
| Product list                               | Restores default products if no usable entries remain   |
| Card image without a usable source         | Uses the bundled image                                  |
| Existing-client link without a destination | Uses /espace-assure                                     |
| Privacy link without a destination         | Uses /protection-des-donnees                            |
| Add-to-calendar visibility not supplied    | Defaults to shown                                       |
| Integration URLs empty                     | No real success for the corresponding unconfigured flow |

An empty text value is not a general “hide this whole section” feature. Use an exposed visibility control where one exists, or ask for a deliberate component change.

A developer changing a source default does not necessarily override an instance's saved prop value. After a library update, check the selected instance's actual properties. Use a single-property reset where appropriate rather than resetting all values and losing the working API connections.

### 8.2 The current configuration files

The component's content, UI wording and browser defaults are maintained in
**TypeScript files in the repository**. There is no exposed “upload a JSON config”
property or general JSON settings editor in Webflow. Build manifests such as
`webflow.json` describe the code library; they are not a customer-content upload
feature.

| File / setting layer                                                               | What it contains                                                                                                                            | How changes reach the site                                                                              |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| [formContent.ts](../src/appointment-form/formContent.ts)                           | Default editorial copy, images, links and the resolver for exposed props                                                                    | Developer changes code defaults and shares a component update; saved instance overrides can still apply |
| [uiMessages.ts](../src/appointment-form/uiMessages.ts)                             | Field labels/placeholders, progress labels, validation/loading/error messages, meeting-type labels, Civilité and callback-preference labels | Developer shares an updated component                                                                   |
| [operationalConfig.ts](../src/appointment-form/operationalConfig.ts)               | Browser locale, timezone setting, initial phone country, message length setting and local calendar-download metadata                        | Developer reviews dependent rules and shares an updated component                                       |
| [AppointmentForm.webflow.tsx](../src/appointment-form/AppointmentForm.webflow.tsx) | Which props Webflow exposes, their names/types/groups and initial defaults                                                                  | Developer changes the declaration and shares an updated component                                       |
| Form/validation/shared contract files                                              | Field structure, required rules, navigation and request/receipt behavior                                                                    | Coordinated component/API implementation change                                                         |
| Backend environment and Microsoft settings                                         | Real calendar destination, authentication, business rules and notifications                                                                 | Operator/Microsoft-owner workflow, separate from content props                                          |

Examples of changes that are **not routine prop edits**:

- Rename the Prénom placeholder Sofia: central UI wording change.
- Change the default phone country from CH: operational configuration change.
- Make birth date optional or add an address field: form, validation and API changes, with destination mapping reviewed.
- Add a third meeting type or a fifth callback preference: coordinated option/contract/logic change.
- Hide the callback card or Teams option: a component feature change; there is no current visibility prop for these.
- Increase message length: update and align both frontend and server validation.
- Switch the real scheduling timezone: coordinate the shared/API contract, Microsoft policy and display behavior; changing one browser constant is insufficient.

The UI label and an option's stored value are different things. Technical values such as `teams`, `onSite`, `monsieur` or callback preference codes should not be renamed as a copy-editing shortcut.

A complete language change also needs coordinated copy and formatting work.
Changing a locale constant does not translate the field labels, Webflow prop
values or Microsoft's native emails automatically.

### 8.3 Styling configuration

The component uses [AppointmentForm.module.css](../src/appointment-form/AppointmentForm.module.css), bundled assets and an Alaska font. Some colors read existing mapped Webflow CSS variables and fall back to component defaults. There are no normal content props for internal colors, widths, spacing or font size.

Changing a shared site variable can affect other components too. Internal styling changes need a reviewed design change rather than ad hoc overrides to make a content update fit.

The optional `--rg-form-font-family` hook is an implementation-level customization, not an exposed content setting. Its use should be coordinated by the developer/designer.

## 9. Microsoft and backend settings

### 9.1 What belongs to Microsoft

The client calendar/Microsoft owner manages the business/service/staff setup:

- Appointment duration, working hours, availability and busy calendar events.
- Minimum notice, booking horizon, buffers and reminder settings.
- Office location and other native service details.
- Staff assignment and its permissions.
- Teams enablement, host licences and external admission/lobby policies.
- Native customer-management and notification settings.

Our API reads supported settings and applies them. Not every possible Bookings policy is supported automatically; a change outside supported rules may need developer review. Ordinary new bookings or calendar changes are reflected through fresh availability reads, without editing Webflow content.

The Teams service is intentionally hidden on Microsoft's public service list while being usable through this custom form. Its visibility and two-attendee configuration should not be changed simply to match the old public on-site page.

### 9.2 What belongs to the backend environment

In **Webflow Cloud → RG Appointment API → main → Environment variables**, the operator maintains settings such as:

| Setting                                                                  | Meaning                                                |
| ------------------------------------------------------------------------ | ------------------------------------------------------ |
| APP_ENV                                                                  | Test versus production classification and test markers |
| BOOKING_WRITES_ENABLED                                                   | Whether new appointment creation is allowed            |
| BOOKING_PROVIDER                                                         | Which scheduling provider is used                      |
| ALLOWED_ORIGINS                                                          | Which website origins may call the receiver            |
| MS_BOOKINGS_BUSINESS_ID                                                  | Target Bookings calendar                               |
| MS_BOOKINGS_ONSITE_SERVICE_ID / MS_BOOKINGS_TEAMS_SERVICE_ID             | Mapping from the two meeting types to native services  |
| MS_BOOKINGS_STAFF_IDS                                                    | Configured native staff assignment                     |
| MS_BOOKINGS_CIVILITY_QUESTION_ID / MS_BOOKINGS_DATE_OF_BIRTH_QUESTION_ID | Mapping to the required native answers                 |
| MS_BOOKINGS_TEAMS_MAXIMUM_ATTENDEES / MS_BOOKINGS_TEAMS_ALLOW_HIDDEN     | Explicit handling of the agreed Teams setup            |
| CALLBACK_DELIVERY_MODE                                                   | Test reception versus future webhook delivery          |

Authentication, signing and webhook secrets are server configuration too, but their values must never be copied into component props or documentation.

Local developer configuration is separate from the hosted Cloud environment. Changing a local file does not update the deployed receiver. Hosted environment changes require backend deployment to take effect; the content editor's normal site Publish action is a different operation.

### 9.3 Callback notification ownership

Future callback emails, their sender, recipients and any CRM action belong to the automation configuration. There is no “send callback to this email address” prop in the form. The browser does not choose the internal recipient.

Connecting a Zapier URL also requires the agreed workflow and mappings; changing the website success message is not a substitute for that integration.

## 10. Confirmation, emails and later changes

### 10.1 What appears where

| Information                                           | Main destination                                                                      |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Selected appointment date/time                        | Website confirmation, Microsoft appointment, confirmation email and native invitation |
| Office address or Teams meeting location              | Native service/appointment and appointment messages                                   |
| Civilité and birth date                               | Required native answers; shown under Vos détails in the confirmation                  |
| All chosen product interests                          | Appointment-specific notes and Informations supplémentaires in the native email       |
| Optional customer message and test/submission markers | Appointment notes/internal booking context                                            |
| Email and phone                                       | Customer information associated with the appointment                                  |

The product block is deliberately separate from **Vos détails**. The original optional native product question is single-choice; the custom form keeps multiple product selections in the agreed extra summary.

Editing the Webflow product labels affects the text being sent. Editing the website confirmation Heading/Message does not redesign the Microsoft email or move sections inside it.

### 10.2 Refresh and later management

A successful appointment confirmation can be restored by refreshing its original browser tab/session. This restores the acknowledged receipt rather than creating another booking.

It is a record of the creation result, not a live booking-management dashboard. After native rescheduling or cancellation, use the latest Microsoft details; the original website receipt can still show its creation-time date.

Native rescheduling/cancellation belongs to Microsoft Bookings. Our form's availability should follow the changed calendar state after propagation and refresh.

### 10.3 The local calendar button

**Ajouter au calendrier** downloads a simple local `.ics` copy of the confirmed appointment. It does not create another booking or send another email.

The local copy does not contain the Teams joining link, RSVP workflow or a live update/cancellation connection. The native Microsoft invitation/email is the source for joining and later booking updates.

### 10.4 If something fails

An unavailable slot prompts the customer to choose another. A temporary availability/submission problem shows French feedback and retains the current form data while the component remains open.

An uncertain creation outcome is handled more conservatively: the customer is asked to contact the organisation before rebooking. A delayed invitation can still arrive. The application preserves information needed to check the original attempt rather than automatically creating a replacement.

Detailed failure-handling and operator checks are in the [tester handover](appointment-form-testing-handover.md).

## 11. Publishing and updating

Different changes use different delivery paths:

| Change                                                      | Required action                                                                   |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Edit exposed copy, products, image, link or visibility prop | Save the instance change and publish the Webflow site                             |
| Change component UI/configuration/CSS source                | Developer builds/shares the library update; designer accepts it; publish the site |
| Change backend code                                         | Deploy the Cloud API through its configured branch/environment                    |
| Change hosted backend environment variables                 | Save the values and redeploy the API                                              |
| Change supported Microsoft hours or native service details  | Microsoft owner updates Bookings; the form reads settings/availability again      |
| Edit documentation only                                     | Publish the repository documentation; no DevLink component refresh is required    |

### For a component code update

The developer uses the existing repository and code library. The project workflow has used:

```bash
npx webflow devlink import --skip-update-check
```

This is a developer/authorised-workspace action, not part of ordinary content editing. It updates **Rentes Genevoises Appointment**; the flag keeps the import from prompting an unrelated package upgrade during the tested workflow.

In Designer, review the installed library update under **Libraries → Installed libraries → Review changes → Accept all updates**, then publish the site. Library update acceptance requires the appropriate Designer access.

A Cloud API deployment and a component library update are independent. Updating backend code alone does not upload a new frontend component; publishing page content does not deploy new API credentials or server configuration.

### Instance values after a library update

Review the instance's actual values, especially Integration and Legal. A saved override can continue to win over a changed source default. Retain the current library connection so future updates can be received.

## 12. Current boundaries and pending work

At the 10 December 2026 handover:

- Teams and on-site booking through the published Webflow component have both succeeded, including native emails/invitations.
- Staging is still in test mode, but appointment submissions create real client-calendar entries and require test cleanup.
- Teams customer management has a known missing email entry point: [issue #9](https://github.com/perbalu/rentes-genevoises-appointment-form/issues/9). Its cause still needs service/API investigation; it is not corrected by editing a Webflow button label.
- Actual external Teams joining with the assigned host remains a separate acceptance check.
- Callback notification/CRM automation and production activation remain deferred.
- There is no editor prop to change required-field rules, replace the native email sender, add a companion field, select an arbitrary staff member, hide a whole flow or route products to different services.
- The component is not a CMS appointment-management interface, and there is no built-in editor page for listing, rescheduling or cancelling customers' bookings.

These boundaries describe the current component. New behavior can be implemented deliberately, with its validation, backend destination and user-facing copy kept consistent.

## 13. Reference files and further reading

### Project references

- [Tester handover and acceptance cases](appointment-form-testing-handover.md)
- [Application README](../README.md)
- [Webflow prop declaration](../src/appointment-form/AppointmentForm.webflow.tsx)
- [Editable content defaults and resolver](../src/appointment-form/formContent.ts)
- [Central UI wording](../src/appointment-form/uiMessages.ts)
- [Operational configuration](../src/appointment-form/operationalConfig.ts)
- [Callback integration and future automation](callback-integration.md)
- [Microsoft integration implementation notes](microsoft-bookings-integration.md)

### Webflow references

- [Code components](https://help.webflow.com/hc/en-us/articles/44650867960595-Code-components)
- [Component properties](https://help.webflow.com/hc/en-us/articles/33961219350547-Component-properties)
- [Libraries and accepting updates](https://help.webflow.com/hc/en-us/articles/33961343551763-Libraries)

The property catalog above follows the current component declaration. If Webflow's general documentation describes another property type, slot or visibility feature, that does not mean this specific component exposes it.
