Here are some example scenarios that demonstrate typical **`Iora Lite`** workflows.

### Admin Explores Org for Slow Dashboards and Reports
In this scenario, the admin of a Salesforce org uses **`Iora Lite`** to get an overview of the overall health of the dashboards and reports in the org.

1. Admin logs into Salesforce org using a web browser.
2. Admin starts a new browser window and launches **`Iora Lite`** in Selective mode.
3. On the _`Org Overview`_ page, admin sees in the _`Scalability Assessment`_ chart that there are many _`Critical`_ reports, and drills into those reports.
4. On the _`Org Reports`_ page, admin uses the _`Reports Assessments`_ chart configured to group the count of _`Critical`_ reports by user, sees that two users are responsible for the majority of _`Critical`_ reports.
5. Admin sends email to each user, requesting them to use **`Iora Lite`** to analyze their reports for tuning opportunities.

### Admin Identifies Common Design Flaws in Reports
In this scenario, the admin of a Salesforce org uses **`Iora Lite`** to learn that a certain report builder repeatedly uses suboptimal filter conditions that include negative operators and leading wildcard searches.

1. Admin logs into Salesforce org using a web browser.
2. Admin starts a new browser window and launches **`Iora Lite`** in Random mode.
3. On the _`Org Overview`_ page, admin sees in the _`Design Assessment`_ chart that there are many _`Suboptimal`_ reports, and drills into those reports.
4. On the _`Org Reports`_ page, admin uses the _`Reports Assessment`_ chart configured to group the count of _`Suboptimal`_ reports by user, sees that one user is responsible for the majority of _`Suboptimal`_ reports. Admin click on the bar that corresponds to this user.
5. The _`Reports Assessment`_ chart of the _`Org Reports`_ page updates to reveal that this user is repeatedly creating reports with filter conditions that do not follow best practices.
6. Admin sends email to user with link on report building best practices.

<img src="../wiki/docs/images/user_guide/image06.png" width="300" alt="Iora Lite In Practice">

### User Notified of Specific Reports to Tune
In this scenario, the admin of an org has notified a user of one or more reports that might benefit from tuning.

1. User logs into Salesforce org using a web browser.
2. User starts a new browser window and and launches **`Iora Lite`** in _`Selective`_ mode.
3. The user can find all reports in the collected set that he/she owns by going to _`Report`_ page, then using the _`Search`_ feature of the _`Org Reports`_ table below the charts. The user click on a report.
4. The user can use the _`Filters`_, _`Performance`_, and _`Tuning Advisor`_ tabs of the _`Report`_ page to learn more about the current structure of the report and suggestions for tuning its performance.
5. Using the other browser window, the user optimizes the report definition so that it executes faster.
6. The user logs out of and back into **`Iora Lite`** to reassess this report's performance (assuming it appears in the collected set of reports).

[[<< Previous Page |Warnings]] | [[Next Page >>|Install Guide]]