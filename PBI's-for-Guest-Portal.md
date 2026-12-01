PBI-1: Branded Mobile Landing Page Layout

User Story: As a guest accessing the portal on a mobile device, I want a clean, branded mobile layout so that I can easily read the page and complete registration without zooming or horizontal scrolling.

Acceptance Criteria:

* Given a guest opens the portal on a phone-sized screen (e.g., 375px–430px width), when the page loads, then all branding elements, the ad slot, the email form, and the terms controls render cleanly without horizontal overflow or overlapping elements.

* Given the page is rendered on mobile, when the guest interacts with inputs, links, and the submit button, then touch targets are properly sized and accessible.

* Given a sprint demo is conducted, when viewed on a phone-sized screen or mobile emulator, then the full flow (valid and invalid submissions) displays as designed.

PBI-2: Guest Email Collection & Validation (FR-01)

User Story: As a guest, I want to enter my email address and receive immediate feedback if it is missing or invalid so that I can successfully submit my registration.

Acceptance Criteria:

* Given a guest enters a valid email address (and meets all other form requirements), when they submit the form, then the email address is saved and a confirmation state/feedback is displayed.

* Given the email field is left blank, when the guest attempts to submit, then the submission is rejected and a clear validation message is displayed.

* Given a malformed email address (e.g., missing @, missing domain, invalid characters), when the guest attempts to submit, then the submission is rejected, no record is saved, and an inline error message explains the issue.

PBI-3: Viewable Terms of Service (FR-02)

User Story: As a guest, I want to open and read the Terms of Service directly from the landing page so that I know what I am agreeing to before submitting my email.

Acceptance Criteria:

* Given a guest is on the guest portal landing page, when they view the form area, then a clearly visible link or control to view the Terms of Service is present.

* Given the guest clicks/taps the Terms of Service link, when it opens (e.g., modal, drawer, or dedicated view), then the full Terms of Service text is readable on a phone-sized screen.

* Given the guest has finished reading the terms, when they close or navigate back from the terms view, then they return to the landing page without losing any email address already entered.

PBI-4: Required Explicit Acceptance of Terms (FR-03)

User Story: As a platform owner, I want to require guests to explicitly accept the Terms of Service before submitting so that consent is captured prior to collecting their email.

Acceptance Criteria:

* Given the guest loads the landing page, when the form initially renders, then the Terms of Service acceptance control (e.g., checkbox) is unchecked by default.

* Given the guest has entered a valid email address but has not accepted the terms, when they attempt to submit, then submission is blocked (button disabled or rejected with clear feedback prompting acceptance) and no email is saved.

* Given the guest explicitly checks/toggles acceptance of the terms and enters a valid email, when they submit, then the submission is allowed to proceed.

PBI-5: Active Advertisement Display (FR-04)

User Story: As a business stakeholder, I want an active advertisement displayed on the guest portal landing page while excluding disabled ads so that guests only see currently approved promotions.

Acceptance Criteria:

* Given at least one advertisement is configured as enabled/active in the data source, when the guest loads the landing page, then the active advertisement is rendered in the designated mobile layout slot.

* Given an advertisement is configured as disabled/inactive, when the guest loads the landing page, then the disabled advertisement is excluded and not rendered.

* Given a test scenario with both an enabled test ad and a disabled test ad, when the page is loaded, then only the enabled test ad appears.

* Given no active ads exist, when the page loads, then the layout degrades gracefully without broken image icons or empty error states.