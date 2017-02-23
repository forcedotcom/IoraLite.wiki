The next step is to create a _connected app_ in your Salesforce org. Connected apps are supported with Group, Professional, Enterprise, Performance, Unlimited, and Developer Editions.

NOTE: You do **NOT need to repeat this process** for each of the orgs you would like to use with **`Iora Lite`**. You can reuse the same client ID/Consumer Key for multi-org access. To get an existing connected app's consumer key while using Lightning Experience Setup, click Apps, App Manager, then on the dropdown picker for the existing app, click View.

Please refer to the detailed [documentation](https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packagingGuide/connected_app_create.htm) should you need further details. This document provides you with **`Iora Lite`**-specific details that you need to create a connected app.

Following screenshot provides the values needed at a minimum while creating a connected app. If you are an advanced user, please feel free to review and customize as necessary.

![Connected App Instructions](../wiki/docs/images/install_guide/Connected_App_Sample.jpg?raw=true "Connected App Instructions")

Once done, please save and create the connected app. If successful, you now have a _consumer key_ and _callback URL_ available for the connected app. Please note these: They are marked #1, and #2 in the screenshot below.

![Connected App Consumer Secret](../wiki/docs/images/install_guide/Connected_App_ClientID.jpg?raw=true "Connected App Consumer Secret")

Next, configure **`Iora Lite`**with the clientID so that it can communicate.

Please navigate to the **`client`** directory under _`App Dir`_. Open **`login.html`** following the directory structure in the screenshot below.

![Login Code Navigation](../wiki/docs/images/install_guide/login_file_navigation_theme.jpg?raw=true "Login Code Navigation")

Once you open the file, please locate the line, where **`CONFIG`** variable is defined. Please substitute your consumer key against _`clientId`, and callback URL against _`callbackPath`, as shown in the screenshot.

![Connected App Consumer Secret](../wiki/docs/images/install_guide/ClientID_code_substituation.jpg?raw=true "Connected App Consumer Secret")

Now, the application configuration for **`Iora Lite`**connected app is complete. This enables you to use **OAuth** based authentication to run **`Iora Lite`**.

[[<< Previous Page |Application Configuration]] | [[Next Page >>|Gatekeeper Setup]]
