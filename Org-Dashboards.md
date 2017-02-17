The _`Org Dashboards`_ page, available from the sidebar menu and after you click on a dashboard-related bar in an Org Overview chart, shows you information about dashboards in your Salesforce org according to the page's top-level filters:

* Show all or a limited number of dashboards
* Limit the list by various design and scalability assessment dimensions (see Assessment Definitions)

Click on a bar in either chart of the _`Org Dashboards`_ page to drill down further into a specific dashboard or set of dashboards.

<img src="../wiki/docs/images/user_guide/image00.png" width="650" alt="Starting Iora Lite">

The _`Top Dashboards`_ chart shows you the top N tuning candidates for the current set of dashboards in focus, rated worst on the left to better on the right. In general, throughout **`Iora Lite`**, you can hover on a bar for summary information, and click on a bar to drill down into more detail.

The _`Dashboards Assessment`_ chart lets you group the current set of dashboards in the set of collected components by various dimensions (user, running user, folder) to provide you with an aggregate cost/count per group. These dimensions let you gain deeper insights into systemic tuning issues such as particular users that create many suboptimal dashboards/reports, common observations such as negative operators or unindexed fields, or the most unscalable types of dashboards. Use such insights to prevent reoccurrence of similar issues (e.g., train users in report building, archive historical records from large objects).

<img src="../wiki/docs/images/user_guide/image10.png" width="650" alt="Starting Iora Lite">

Below the charts, the _`Org Dashboards`_ page shows a table that contains a list of the current dashboards in the set of collected components. Use the table to drill down into dashboards, order by various dimensions, and search for specific dashboards.

[[<< Previous Page |Org Overview]] | [[Next Page >>|Dashboard]]