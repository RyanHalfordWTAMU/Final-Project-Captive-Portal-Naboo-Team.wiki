
PBI 1 — Database Setup & Configuration
Priority: High

User Story:

As a developer, I want to establish a centralized database for the captive portal so that guest submissions and advertisements can be stored and accessed by the application.

Description:
- Configure SQLite as the project's prototype database.
- Establish database connection and configuration.
- Create initial database structure.
- Establish models/entities for guest submissions and advertisements.
- Ensure database initialization works when the application starts.
Acceptance Criteria:
- [ ] Application successfully connects to SQLite.
- [ ] Database tables are created successfully.
- [ ] Guest submission and advertisement entities are established.
- [ ] Database remains accessible after application restart.
- [ ] Other application components can access shared data services.
PBI 2 — Guest Email Submission Persistence
Priority: High

User Story:

As a system, I want to securely store guest email submissions so that WTAMU can retain visitor information for potential recruitment follow-up.

Description:
- Create a service responsible for handling guest submissions.
- Store submitted email addresses in the database.
- Validate incoming submission data.
- Handle missing or malformed email addresses.
- Make saved submissions accessible to authorized administrative functionality.
Acceptance Criteria:
- [ ] Valid email submissions are saved to the database.
- [ ] Invalid or missing email addresses are rejected.
- [ ] Submission data remains available after application restart.
- [ ] Guest portal receives appropriate success or failure feedback.
- [ ] Saved submissions can be retrieved by the application.
PBI 3 — Advertisement Data Management
Priority: High

User Story:

As an application, I want to store and retrieve advertisement information so that the guest portal can display advertisements managed by WTAMU administrators.

Description:
- Establish an advertisement data model.
- Store advertisement information and image references.
- Track whether advertisements are enabled or disabled.
- Create shared queries for retrieving active advertisements.
- Ensure advertisement status changes are reflected on the guest portal.
Acceptance Criteria:
- [ ] Advertisement records can be saved.
- [ ] Advertisement image references are stored.
- [ ] Advertisements can be enabled or disabled.
- [ ] Disabled advertisements are excluded from guest-facing queries.
- [ ] Enabled advertisements can be retrieved by the guest portal.
- [ ] Advertisement status persists after application restart.
PBI 4 — Shared Data Services & Application Integration
Priority: High

User Story:

As a developer, I want shared data services between the guest portal and admin dashboard so that both interfaces interact with the same centralized information.

Description:
- Establish reusable data access services.
- Provide submission retrieval functionality.
- Provide advertisement retrieval functionality.
- Connect guest portal components to shared services.
- Connect administrative components to shared services.
- Reduce duplicated database logic across the application.
Acceptance Criteria:
- [ ] Guest portal can retrieve active advertisements.
- [ ] Guest submissions are accessible through shared services.
- [ ] Admin functionality can retrieve stored submissions.
- [ ] Admin advertisement changes are reflected on the guest portal.
- [ ] Data services can be reused by multiple application components.
PBI 5 — Guest Email Data Export Integration
Priority: Medium

User Story:

As an authorized administrator, I want to retrieve collected guest email submissions in an exportable format so that WTAMU can use the information for potential recruitment follow-up.

Description:
- Create a data retrieval service for collected email submissions.
- Prepare submission records for administrative export.
- Coordinate with the admin developer on export format and fields.
- Ensure only authorized administrative functionality can access the export data.
Acceptance Criteria:
- [ ] Stored guest emails can be retrieved.
- [ ] Export data contains the agreed submission fields.
- [ ] Export includes previously saved submissions.
- [ ] Export functionality receives data from the shared data service.
- [ ] Unauthorized users cannot access protected submission data.
PBI 6 — Integration Testing & Demo Data
Priority: Medium

User Story:

As a development team, we want sample data and integration tests so that we can verify the guest portal, admin dashboard, and database work together correctly.

Description:
- Create sample guest submission records.
- Create sample advertisement records.
- Test database persistence.
- Test advertisement activation and deactivation.
- Verify email submissions flow from the guest portal into the database.
- Coordinate an end-to-end application demonstration.
Acceptance Criteria:
- [ ] Sample guest submissions can be created and retrieved.
- [ ] Sample advertisements can be created and retrieved.
- [ ] Database records persist after restarting the application.
- [ ] Advertisement changes appear on the guest portal.
- [ ] Guest submissions can be retrieved by the admin functionality.
- [ ] End-to-end integration testing is completed.