This section is OPTIONAL, and applies to you, _IF and ONLY IF_:
- You are planning to expose **`Iora Lite`**for more than one of your end-users.
- You would like to restrict orgs with which users can use **`Iora Lite`**.
- You have never modified the **`ioraGateKeeper`** or you are seeing the error shown in the screenshot below.

![IoraGateKeeper Error](../wiki/docs/images/install_guide/unauthorized_org.png?raw=true "IoraGateKeeper Error")

The restriction is enabled at server level to avoid any possible browser manipulation or URL manipulation to get around the restrictions.

## How it works ?
There are two parameters or variables to be configured towards the **"Gate Keeper"** functionality.

1. **`strictPolicyEnforced`** flag - This boolean parameter signifies, if a stricter gatekeeper policy is enforced towards orgs running **`Iora Lite`**. 
2. **`ioraCustomers`** list - The list of Salesforce organization IDs that you would be potentially interested to run **`Iora Lite`**.

The value of these parameters determines which orgs can use your instance of **`Iora Lite`**. The following matrix outlines the behavior for various possible combinations of parameter values.

![IoraGateKeeper Flags](../wiki/docs/images/install_guide/gatekeeper_flags_explained.jpg?raw=true "IoraGateKeeper Flags")

To follow the best practice of being least restrictive and providing flexibility to admins, the default is chosen to essentially block all orgs.

## Where to update the parameters ?

Please navigate to the **`server`** directory under _`App Dir`_. Open **`ioraGateKeeper`** controller following the directory structure shown below.

![IoraGateKeeper Controller](../wiki/docs/images/install_guide/GateKeeper_Navigation.jpg?raw=true "IoraGateKeeper Controller")

###`strictPolicyEnforced`
After you open the controller, find the line that declares **`strictPolicyEnforced`** variable.

The purpose of this parameter is to control whether to enforce tighter org restriction. By default, it is "true" and hence "strictly enforced".

* If the _`ioraCustomers`_ list is **non-empty**, then only the org IDs that are added to "ioraCustomers" , can use **`Iora Lite`**.
* If the _`ioraCustomers`_ list is **empty**, then the behavior is based on the value of the flag _`strictPolicyEnforced`.

1.  If the variable is set to true, and the "ioraCustomers" list is empty, NO orgs can use **`Iora Lite`**.
2.  If the variable is set to false, then any org can use **`Iora Lite`**. Be CAREFUL and UNDERSTAND COMPLETELY the implications before turning this setting ON.

The screenshot with the code might help.

![IoraGateKeeper Parameters](../wiki/docs/images/install_guide/strict_policy_info.jpg?raw=true "IoraGateKeeper Parameters")

###`ioraCustomers`

After you open the controller, find the line that declares **`ioraCustomers`** variable. If the class is left as is, NO orgs are permitted to execute **`Iora Lite`**.

In the commented section below, a few examples are shown as to how to add orgs ID to the list. Once, the right orgIDs are specified and added, end-users are allowed to run **`Iora Lite`**ONLY on the orgs listed here and nothing else. Please note the example only shows three. Feel free to expand the list as the business demands within reasonable array size limits.

Please replace "ALLOW_ORG_ID_..." with your Salesforce ORGIDs 00D....

![IoraGateKeeper Allow Specific Orgs](../wiki/docs/images/install_guide/allow_specific_orgs.jpg?raw=true "IoraGateKeeper Allow Specific Orgs")

This completes the configuration of _`Iora Lite's`_ Gatekeeper functionality.

[[<< Previous Page |Connected App Setup]] | [[Next Page >>|Running Iora Lite]]
