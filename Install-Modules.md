The next step in the installation process is to install the necessary modules using the package managers. 

#### Server/Back-End Modules

1. Navigate to the directory where you downloaded **`Iora Lite`**from GitHub. Henceforth, this guide refers this directory as _`App Dir`_.
2. Execute the following command: 

> **`npm install`**

You might require **`sudo`** access depending on your privileges. Expect this to take a few minutes while it fetches the necessary modules and dependencies. 

After the execution without any errors, navigate to **`node_modules`** directory that was created under _`App Dir`_. You should see folders that each represent the required modules downloaded by the **npm** package manager.

#### Web/Front-End Modules

1.  Navigate to **`client`** directory under _`App Dir`_.  
2.  Execute the following command: 

>  **`bower install`**

You might require **`sudo`** access depending on your privileges. Expect this to take a few minutes while it fetches the necessary modules and dependencies. 
3. After the execution without any errors, navigate to **`bower_components`** directory that was created under **`client`**. You should see folders that each represent the required modules downloaded by the **bower** package manager.
 
These steps should complete the necessary install steps. However, there are some application configuration steps to be completed before you try to run the application.

[[<< Previous Page |Package Managers]] | [[Next Page >>|Application Configuration]]