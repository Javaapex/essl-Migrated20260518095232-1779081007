**Test Plan for Migrated Java Project**

**Unit Test Inventory**

1. `AttendanceController`:
	* `buildSummary` method: assert correct label and count formatting
	* `sendAttendanceEmailHtml` method: assert email content and attachments
2. `AttendanceCronPM`:
	* `sendDailyEmail` method: assert email content and attachments
3. `AttendanceService`:
	* `getAttendanceRecords` method: assert correct attendance records retrieval
4. `WeeklyAttendanceReportService`:
	* `generateWeeklyReport` method: assert correct report generation
5. `SoapClient`:
	* `sendSoapRequest` method: assert correct SOAP request sending
6. `SoapParser`:
	* `parseSoapResponse` method: assert correct SOAP response parsing

**Automated Test Plan**

1. Integration tests:
	* Test attendance record creation and retrieval
	* Test weekly attendance report generation
	* Test SOAP client and parser functionality
2. API checks:
	* Test attendance API endpoints (e.g., GET /api/attendance, POST /api/attendance)
	* Test weekly attendance report API endpoint (e.g., GET /api/attendance/report)
3. Regression suite:
	* Test attendance record creation and retrieval with different input scenarios
	* Test weekly attendance report generation with different input scenarios
	* Test SOAP client and parser functionality with different input scenarios

**Manual Test Cases**

1. Top user flows:
	* Create attendance record and verify it is stored correctly
	* Generate weekly attendance report and verify its content
	* Send daily attendance email and verify its content
2. Edge cases:
	* Test attendance record creation with invalid input
	* Test weekly attendance report generation with invalid input
	* Test SOAP client and parser functionality with invalid input

**Version-Migration Focus**

1. Tests likely to break due to dependency/runtime version changes:
	* `SoapClient` and `SoapParser` tests (SOAP API changes)
	* `AttendanceService` tests (database schema changes)
	* `WeeklyAttendanceReportService` tests (report generation logic changes)
	* `AttendanceCronPM` tests (cron job scheduling changes)
2. Additional tests to consider:
	* Test attendance record creation and retrieval with different database schema versions
	* Test weekly attendance report generation with different report generation logic versions
	* Test SOAP client and parser functionality with different SOAP API versions