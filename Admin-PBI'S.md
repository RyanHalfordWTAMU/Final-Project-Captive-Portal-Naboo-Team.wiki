PBI 1 · Admin Sign-In and Sign-Out
Issue Description

As a portal administrator, I want to securely sign in and out so that only authorized staff can manage advertisements and access collected guest emails. (Story Points: 5)

Task Details
1. Set up the admin login page using Routes.AdminLogin and IAdminAuthService.ValidateAsync.
2. On successful sign-in, create an admin session using AuthNames.AdminRole and redirect to a valid local ReturnUrl or the admin dashboard.
3. Verify that protected admin pages and the email download require an authenticated admin session.
4. Use the shared contract’s login rate limit and lockout settings. Set up sign-out through Routes.AdminLogout as a POST action.
Acceptance Criteria
- An administrator can sign in with valid credentials and reach the admin dashboard or the local admin page they originally requested.
- Invalid credentials display an error and leave the user signed out. Repeated attempts follow the configured rate limit and lockout rules.
- A signed-out user who opens a protected admin page or the direct email download URL is prompted to sign in.
- Signing out ends the session and prevents further access to protected admin pages until the user signs in again.
Requirement: FR-05

PBI 2 · Upload Advertisements
Issue Description

As a portal administrator, I want to upload advertisement images so that I can promote WTAMU programs and events on the guest portal. (Story Points: 5)

Task Details
1. Add an upload form on Routes.AdminAds with a title, image file, optional click-through URL, and an option to activate the ad immediately.
2. Pass the submission to IAdService.UploadAsync using AdUpload.
3. Use the shared AdFormats and Limits definitions for supported formats, file size, and image dimensions.
4. Show the upload result on the admin page and display the new ad in the list after a successful upload.
Acceptance Criteria
- An administrator can upload supported square, wide, and tall images that meet the configured limits.
- A successful upload appears in the ad list with the submitted title and the selected activation status.
- Unsupported file contents, images exceeding the configured limits, and click-through URLs using a scheme other than HTTP or HTTPS display a clear error and create no ad record.
- The implementation uses the shared format definitions pending Dr. Humpherys’ confirmation of what “jiff” means in the assignment.
Requirement: FR-06

PBI 3 · Enable and Disable Advertisements
Issue Description

As a portal administrator, I want to turn advertisements on and off so that I can control which promotions are available to guests. (Story Points: 3)

Task Details
1. Display each ad’s current IsActive status on Routes.AdminAds.
2. Connect the enable or disable action to IAdService.ToggleAsync.
3. Coordinate with the guest portal and data teammates to verify that an admin change is reflected on the guest page.
Acceptance Criteria
- An administrator can enable an inactive ad and disable an active ad.
- The updated status is visible after reloading the admin page.
- A disabled ad is excluded on the next guest-page load.
- When exactly one ad is active, the guest page displays that ad.
Requirements: FR-07 and FR-04

PBI 4 · Download Collected Guest Emails
Issue Description

As a portal administrator, I want to download collected guest emails so that authorized WTAMU staff can use the records for approved follow-up. (Story Points: 3)

Task Details
1. Add a download control to Routes.AdminEmails and connect it to Routes.EmailCsvDownload.
2. Use ISubmissionService.GetAllForExportAsync and IEmailExportService.Export to retrieve and export the records.
3. Use EmailExportColumns.All for the current prototype’s column order.
4. Verify the download using a test subscriber created through the guest portal.
Acceptance Criteria
- An authorized administrator can download the CSV from the Subscribers page. A signed-out visitor is prompted to sign in when opening the direct download URL.
- A test subscriber saved through the guest portal appears in the export.
- The prototype export includes all subscriber rows sorted by email and uses the shared column order.
- Spreadsheet formula characters at the start of exported values are escaped according to the shared contract.
Requirement: FR-08
Product owner decision: Confirm the final export format, fields, and whether a date filter is needed.

PBI 5 · Admin Dashboard, Navigation, and Branding
Issue Description

As a portal administrator, I want a consistent desktop layout so that I can find the admin tools and see whether my actions succeeded. (Story Points: 3)

Task Details
1. Use _AdminLayout across the admin pages and provide navigation from the dashboard to Ads and Subscribers.
2. Apply the shared WTAMU brand styles and configure the official logo through Brand:LogoPath when the approved asset is available.
3. Display action feedback through TempDataKeys.Success and TempDataKeys.Error.
Acceptance Criteria
- On a desktop browser, an administrator can reach Ads and Subscribers from the dashboard and find the sign-out control.
- The admin pages use the shared layout and WTAMU brand colors. The approved logo displays when configured, and the university name displays when the logo path is empty.
- Upload and toggle actions show feedback that tells the administrator whether the action succeeded or failed.
Requirements: QR-02 and QR-03

Team handoff: Teammate 2 owns the admin pages and layout. Teammate 3 owns the shared service implementations and persistence. Use the names and constants from PortalContract.cs. If a shared value changes, update the code and the shared contract in the same PR and tag the other two areas for review.