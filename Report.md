The _`Report`_ page, available once you drill down into a specific report from the _`Org Dashboards`_ or _`Org Reports`_ page, shows you detailed information about the report.

### General
The _`General`_ tab shows you general information about the report, including it's name, the owner, and when the report was last run.

### Structure
The _`Structure`_ tab show you structural information about the report definition, including fields and groups.

### Filters
The _`Filters`_ tab shows the filter conditions used to filter records that the report selects. Filters are the key thing to focus on when tuning the response time for the report. The page uses colored cells and tooltips to call attention to filter condition best practices when **`Iora Lite`**notices issues.

<img src="../wiki/docs/images/user_guide/image07.png" width="650" alt="Starting Iora Lite">

Also notice the filter logic, which shows how the filter conditions in the list form a compound Boolean filter condition.

### Performance
The _`Performance`_ tab shows an overview of the report performance, as well as details that show the underlying query execution plans Salesforce considers for executing the report. The first plan in the list is the chosen, most efficient plan. Often times, you can gain useful information by looking at the colored cells and tooltips in other plans.

<img src="../wiki/docs/images/user_guide/image11.png" width="650" alt="Starting Iora Lite">

### Tuning Advisor
The _`Tuning Advisor`_ tab collects and lists a concise set of observations about the report and corresponding best practices to follow that could possibly improve the response time of the report.

<img src="../wiki/docs/images/user_guide/image12.png" width="650" alt="Starting Iora Lite">

[[<< Previous Page |Org Reports]] | [[Next Page >>|Search]]