# sf30-talentbridge

Day 1/30 — Meet Your Client: TalentBridge
🔹 Set up a fresh Developer org and set the time zone to Asia/Kolkata
🔹 Created the first client Accounts: Nimbus Software and Orbit Fintech
🔹 Started the public learning log: sf30-talentbridge
Catch: Two "India Standard Time" entries in the time zone list. Kolkata, not Colombo. Small detail, but it affects every date and time field later.
Takeaway: Check storage limits on day one. Recruitment data grows fast, and a 5 MB Developer org won't forgive sloppy design.

Day 2/30 — Job Openings

Built today:
🔹 Custom object Job Opening (Job_Opening__c) with reports, activities and search enabled
🔹 Fields: Client (Lookup to Account), Status (Open / On Hold / Closed) and Min Experience (years)
🔹 Three sample openings across Nimbus Software and Orbit Fintech
🔹 An Open Jobs list view filtered on Status = Open

Client is a Lookup to Account, not free text. That one choice puts each client's openings in its related list and keeps client names consistent, with no typos or duplicates.
Takeaway: The data model decides what you can report on later. Fields store data, relationships make it useful.


Day 3/30 - Candidates and Applications

Built today:
🔹 Custom objects Candidate and Application
🔹 Application as a junction object, with Master-Detail links to both Job Opening and Candidate
🔹 A Roll-Up Summary field, Applicant Count, on Job Opening
🔹 Sample candidates and applications. QA Engineer now shows 2 applicants

The Roll-Up Summary option was missing on Account when I tried to count its Job Openings. The reason is that Client is a Lookup, and roll-ups only work on Master-Detail relationships. Application is Master-Detail to Job Opening, so the roll-up works there.

Takeaway: Lookup vs Master-Detail is a design decision, not a detail. It decides what you can roll up, and what gets deleted along with the parent.

Day 4/30 — Rules That Protect the Data

Built today:
🔹 Validation rule on Candidate: Total Experience cannot be negative, with the error shown on the field
🔹 Validation rule on Application: new applications are blocked when the job is Closed (Sneha on Java Lead was rejected as expected ✅)
🔹 Formula field Meets Experience on Application, comparing the candidate's experience with the job's minimum, using cross-object fields

My first test of the closed-job rule passed when it should have failed. The cause was a mismatch in the Status value I was checking. Fixed it by matching the picklist value exactly.]

Takeaway: Use ISNEW() in the closed-job rule. Without it, closing a job would make every existing application on it fail validation on its next edit, so recruiters couldn't even update a candidate's stage.


Day 5/30 — Recruiters and Hiring Managers

Built today:
🔹 A Hiring Manager test user on the Standard User profile
🔹 Stage on Application set to Visible and Read-Only through field-level security
🔹 Permission set TB Hiring Manager with Read access on Job Opening, Candidate and Application
🔹 Permission set TB Recruiter with Read, Create and Edit on all three objects, plus Edit access on Stage
Tested as the user: Logged in as the Hiring Manager. Stage was locked. After assigning TB Recruiter it became editable, then I removed the permission set again.
Problem I hit: The Login link was missing next to the user. I found Setup > Login Access Policies, which lets administrators log in as any user.
Takeaway: Keep the profile minimal and grant access through permission sets. It scales better than creating a new profile for every role.


Day 6/30 — Interview Reminders with Flow

Built today:
🔹 Record-triggered Flow Interview Reminder on Application, firing when Stage is updated to Interview
🔹 Creates a High-priority Task, "Schedule interview", assigned to the job's owner
🔹 Due date set with a formula resource: today + 2 days
🔹 Tested by moving Priya's application to Interview ✅

I ran Debug on Arjun's application (Stage: Applied). The entry condition was not met, so the Flow stopped before the Create Records element and no task was created.

Takeaway: The "only when a record is updated to meet the condition" setting prevents duplicates. Saving the record again does not create a second task, because the Stage was already Interview.


Day 7/30 — Import Day: Your First Apex 

Built today:
🔹 Enabled the Developer Console and ran my first Apex in Execute Anonymous
🔹 Reproduced the failure: a plain insert saved none of the three candidates
🔹 Rewrote it with Database.insert(records, false) so good rows save and bad rows are reported
🔹 Created Applications for the saved candidates. Salesforce Developer's Applicant Count is now 3 ✅

Kiran's row had -1 years of experience and the validation rule blocked it. With a plain insert, one bad row rolled back the whole batch, so Rahul and Anita were lost too. A partial save fixed that, and I added Kiran by hand with the correct 1 year.

1️⃣ What failed: The candidate load, because one row had negative experience.
2️⃣ Why nothing saved: A standard insert is all-or-nothing. One validation error rolls back the entire transaction.
3️⃣ What I changed: Used a partial save, logged the failed row, created applications only for saved candidates, and corrected Kiran's data manually.

Takeaway: Validation rules protect data in code too, not just in the UI. Plan for bad rows before you load, not after.


Day 8/30 — Duplicate Candidates 

Built today:
🔹 Created a deliberate duplicate: Priya S, with Priya Sharma's email in capitals
🔹 Apex class CandidateDuplicates that groups candidates by email using a Map<String, List<Candidate__c>>
🔹 A second method, duplicateEmails, that returns a Set of emails appearing more than once
🔹 Ran it on all candidates: Priya's email showed up once in the log ✅

Problem I hit: My first check treated the capitalised email as a different person. Normalising it before grouping fixed it.

🔹 trim() and toLowerCase() make sure spaces and capitals don't hide a match, so "PRIYA@X.COM " and "priya@x.com" become the same key.
🔹 A Set holds each email only once, so the result is a clean list of duplicated emails, with no repeats even if three records share one.

Takeaway: Pick the right collection for the job. A Map groups, a Set de-duplicates, and a List keeps the order.

Day 9/30 — Questions the Client Asks 

Built today:
🔹 Open jobs with zero applicants, filtering on the Applicant Count roll-up from Day 3
🔹 Interview-stage candidates with their job and client, using __r relationships two levels up
🔹 A parent-to-child subquery: every job with its applications and candidate names
🔹 Applications per stage, using COUNT and GROUP BY in Apex

The Client column showed [object Object] in the Query Editor. That is only how it displays a field two lookups away. The query was right, and System.debug in Execute Anonymous printed the real name.

Bonus challenge: I wrote a query with Decimal minYears = 2; and Total_Experience__c >= :minYears. Bind variables are safer because the value is treated as data, never as part of the query text, so it blocks SOQL injection.

Takeaway: __r walks up to parents and a subquery walks down to children. Once the relationships are right, one query replaces a spreadsheet.



Day 10/30 — The Client Sends the Sheet Again

Built today:
🔹 Made Candidate Email an External ID
🔹 Upserted a candidate sheet matched on email: Rahul updated (2 → 2.5 years), Meena created ✅
🔹 Moved all Applied applications for QA Engineer to Screening with one query, one loop and one update
🔹 Deleted Meena, found her in the Recycle Bin, and restored her with undelete using ALL ROWS

My query for the deleted record returned nothing. A normal query skips deleted records, so I added ALL ROWS to find Meena.

I recreated Priya S with Priya Sharma's email and ran an upsert. It failed because the email matched more than one record, and Salesforce can't tell which one to update. An external ID only works as a match key when each value points to a single record. I deleted Priya S again afterwards.

Takeaway: Upsert is insert and update in one statement, decided by an external ID. Clean, unique keys come first.


Day 11/30 — Hitting the Limits

Built today:
🔹 Loaded 150 candidates and 150 applications with just three DML statements: no query or insert inside a loop
🔹 Ran a "previous developer's" report that queried inside a loop and broke it on purpose
🔹 Fixed it with one relationship query: Candidate__r.Total_Experience__c
🔹 Used Limits.getQueries() to confirm: 1 query instead of 150

The report failed with "Too many SOQL queries: 101". The line querying Candidate inside the loop ran once per application, so it crossed the limit of 100. Pulling the parent field into the main query fixed it.

I rewrote it a second way: collect the candidate Ids in a Set, run one query into a Map<Id, Candidate__c>, then loop and read from the Map. I would need this version when there is no relationship to query through, for example in a trigger where Trigger.new only gives me Ids, or when the Ids come from another source and I must look up related records myself.

Takeaway: Bulkification means never putting a query or DML inside a loop. Query once, then loop.



Day 12/30 — Your First Trigger 

Built today:
🔹 Handler class ApplicationTriggerHandler with blockDuplicates and closeFilledJobs
🔹 One trigger, ApplicationTrigger, that only routes to the handler
🔹 Duplicate check using one query and a Set of candidate and job keys. It also catches two copies inside the same batch
🔹 Tested in the app: Arjun's second application for QA Engineer was blocked ✅ Priya moved to Hired and Salesforce Developer became Closed ✅

The Day 4 validation rule can only look at the record being saved, so it could not catch duplicates. A trigger can query other records, so the duplicate check moved there, written bulk-safe with no query or DML inside a loop.

🔹 The trigger holds no logic so it stays thin and readable. The handler is reusable, easier to test, and keeps the logic for an object in one place.
🔹 closeFilledJobs compares with oldMap so it only acts when Stage changes to Hired, not every time an already-hired application is edited.

Takeaway: One trigger per object, logic in a handler, bulk-safe from the start.

Day 13/30 — Prove It Works: Test Classes

Built today:
🔹 Test class ApplicationTriggerTest with shared test data in @TestSetup
🔹 One test per rule: a duplicate application is blocked, and hiring closes the job
🔹 A 200-record bulk test confirming the trigger stays inside governor limits
🔹 All three tests passed ✅ Coverage on ApplicationTriggerHandler: 79%

The hiring test failed with a "fields being inaccessible on Application" error. Updating the queried record sent the Job Opening field back too, and it can't be changed on a master-detail child. Updating a fresh record with only the Id and Stage fixed it.

I changed 'Hired' to 'Offered' in closeFilledJobs on purpose. hiringClosesTheJob failed, because the job stayed Open when it should have been Closed. The assertion showed Expected: Closed, Actual: Open. I put the code back afterwards.

Takeaway: A test that can fail is worth more than a coverage number. I proved it by breaking the code on purpose.



Day 14/30 — Break-Fix Lab: The Bulk Hire 

Built today:
🔹 Reproduced the incident by updating 150 load-test applications to Hired in one transaction
🔹 Found two problems in the teammate's code and restored the bulk-safe handler
🔹 Added a test, hiring150AtOnceClosesTheJob, with 150 applications and one bulk update
🔹 Re-ran the bulk update: it now succeeds ✅

Problem I hit: The error was "Too many SOQL queries: 101". The teammate's code had two flaws:
1️⃣ A query and an update inside a loop, so it ran once per record and hit the governor limit.
2️⃣ No check against oldMap, so it acted on every save of an already-Hired application, not only when Stage changed to Hired.

My Day 13 tests still passed because they only hired one record, and one record never reaches a limit.

Incident note for TalentBridge:
1️⃣ What failed: Bulk hiring of 150 applications threw a governor limit error.
2️⃣ Root cause: A query and DML inside a loop, plus no check for a real Stage change.
3️⃣ Prevention: A new 150-record test now fails the build if the logic stops being bulk-safe.

Takeaway: A test with one record proves the code works, not that it scales.


Day 15/30 — Each Client Sees Only Its Own Jobs

Built today:
🔹 Set Job Opening org-wide default to Private. Application follows its parent
🔹 Created an Apex Sharing Reason, Hiring Manager, and a Hiring Manager lookup on Account
🔹 Wrote JobSharing, an Apex class that shares each job with its client's hiring manager, bulk-safe with one query and one insert
🔹 Logged in as the Hiring Manager: only Nimbus jobs are visible ✅

Job_Opening__Share would not compile until the default was Private, because that object only exists for private records. Setting the sharing model first fixed it.

Bonus challenge: I switched with sharing to without sharing and back.
🔹 with sharing makes the class respect the running user's record access. without sharing ignores sharing and sees every record.
🔹 Use with sharing by default. Use without sharing only when code must see all records, such as a system-level job, and keep it small and deliberate.

Takeaway: Lock everything down first, then open access back up only where it is needed.


Day 16/30 — When Things Go Wrong 

Built today:
🔹 Custom object Error Log with Source, Severity and Message fields
🔹 A custom exception, ApplicationException, and a Logger class that saves the type, message and stack trace
🔹 StageService, which validates the stage and catches failed saves
🔹 Tested two failures: an unknown stage ("Interviewing") gave a clear message, and a deleted application returned 0 and created an Error Log record ✅

One bad record in moveAll made the whole update fail, so a single deleted application blocked the other valid ones. A plain update is all-or-nothing, so I log the failure and return 0. For production I would switch to Database.update(apps, false) and log only the failed rows.

🔹 Logger is without sharing so the log can be written even when the current user has no access to Error Log records, such as a hiring manager.
🔹 The log survives because the exception is caught and the method ends normally, so the transaction commits. If I threw the exception again after logging, the whole transaction would roll back and take the log record with it.

Takeaway: Catch only what you can handle, log the details for developers, and show users a clear message.


Day 17/30 — Settings the Client Can Change 

Built today:
🔹 Custom Metadata Type Recruiting Setting with Max Active Applications and Stale After Days
🔹 RecruitingSettings class that reads the Default record, cached, with safe fallback values if the record is missing
🔹 A bulk-safe limitActiveApplications check in the trigger handler: one aggregate query, no query inside a loop
🔹 Tested: Arjun was blocked at limit 1, allowed at limit 2, with no code change ✅

Inside one batch, several applications for the same candidate each saw the same database count and all slipped through. I kept a running count in the Map and incremented it per record, so the limit holds within a single insert.

Custom Metadata records are metadata, so they deploy together with the type from a test org to production. Custom Setting data does not travel with a deployment, and a constant in the class needs a code release for every change. Reading metadata with getInstance also does not use up a SOQL query.

Takeaway: A business rule that changes belongs in configuration, with a safe default in code for when the configuration is missing.



Day 18/30 — Work in the Background 

Built today:
🔹 Profile Score field on Candidate, scored 0 to 100 on email, phone, experience and whether they have applied
🔹 CandidateScoringJob, a Queueable that scores candidates in bulk with one query and one update
🔹 Ran it by hand for all candidates and watched it go from Queued to Completed in Apex Jobs
🔹 CandidateTrigger (after insert) that enqueues the job for new candidates ✅

The score is only calculated at insert, so it goes stale. A candidate who later gets a phone number or their first application keeps the old score. For now I re-run the job by hand, and the next step would be a scheduled re-score.

🔹 The trigger runs only after insert because the job's own update people would fire an after-update trigger, which would enqueue the job again, and it would loop until Salesforce stopped it with a limit error.
🔹 I wrote a test that enqueues the job between Test.startTest() and Test.stopTest(), then asserts the score. The job only runs at stopTest, so the assertion has to come after it.

Takeaway: Move slow or growing work out of the user's transaction. Queueable takes objects, returns a job Id you can monitor, and can chain.
