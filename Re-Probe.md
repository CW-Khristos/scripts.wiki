**Re-Probe** - Designed to automate download and install of CW Windows Probe software.
 - **[Re-Probe Project](https://github.com/CW-Khristos/CW_MSI/projects/2)**
 - **Current Validation** : **[Validated](https://github.com/CW-Khristos/CW_MSI/pull/20)**
 - **Current Branch** : **[master](https://github.com/CW-Khristos/CW_MSI/tree/master) (Validated)**


 - **[Re-Probe - .EXE Method](https://github.com/CW-Khristos/CW_MSI/blob/master/exe_reprobe.vbs)**
   * exe_reprobe.vbs "[strCID]" "[strCNM]" "[strPRB]" "[strUSR]" "[strPWD]" "[strSVR]"
   * **Arguments** : 6, Required 5, Optional 1
     * **"[strCID]" - REQUIRED** - Integer, N-Central Customer ID
     * **"[strCNM]" - REQUIRED** - String, N-Central Customer Name
     * **"[strPRB]" - REQUIRED** - String, N-Central Probe Type : **Workgroup / Domain**; this will be "translated" via the script to be passed as **Workgroup_Windows / Network_Windows** when calling the Probe EXE Installer.
     * **"[strUSR]" - REQUIRED** - String, Administrative User to use for Probe authentication
       * If Domain; you **MUST** pass the Domain as part of the username; ie. "domain\username"
       * If Workgroup this **MUST** be the same user on **ALL** devices and it **MUST** be in the **Local Administrators** group **AND** have Service Logon permissions (Re-Probe utilizes SVCperm to apply service logon permissions)!
     * **"[strPWD]" - REQUIRED** - String, Administrative User Password
     * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address


 - **[Re-Probe - Activation Key .EXE Method](https://github.com/CW-Khristos/CW_MSI/blob/master/exe_reprobe_key.vbs)**
   * exe_reprobe_key.vbs "[strKEY]" "[strPRB]" "[strUSR]" "[strPWD]" "[strSVR]"
   * **Arguments** : 5, Required 4, Optional 1
     * **"[strKEY]" - REQUIRED** - String, N-Central Device Activation Key
     * **"[strPRB]" - REQUIRED** - String, N-Central Probe Type : **Workgroup / Domain**; this will be "translated" via the script to be passed as **Workgroup_Windows / Network_Windows** when calling the Probe EXE Installer.
     * **"[strUSR]" - REQUIRED** - String, Administrative User to use for Probe authentication
       * If Domain; you **MUST** pass the Domain as part of the username; ie. "domain\username"
       * If Workgroup this **MUST** be the same user on **ALL** devices and it **MUST** be in the **Local Administrators** group **AND** have Service Logon permissions (Re-Probe utilizes SVCperm to apply service logon permissions)!
     * **"[strPWD]" - REQUIRED** - String, Administrative User Password
     * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address


 - **[Re-Probe - .MSI Method](https://github.com/CW-Khristos/CW_MSI/blob/master/msi_reprobe.vbs)**
   * msi_reprobe.vbs "[strCID]" "[strCNM]" "[strPRB]" "[strUSR]" "[strPWD]" "[strSVR]"
   * **Arguments** : 6, Required 5, Optional 1
     * **"[strCID]" - REQUIRED** - Integer, N-Central Customer ID
     * **"[strCNM]" - REQUIRED** - String, N-Central Customer Name
     * **"[strPRB]" - REQUIRED** - String, N-Central Probe Type : **Workgroup / Domain**; this will be "translated" via the script to be passed as **Workgroup_Windows / Network_Windows** when calling the Probe EXE Installer.
     * **"[strUSR]" - REQUIRED** - String, Administrative User to use for Probe authentication
       * If Domain; you **MUST** pass the Domain as part of the username; ie. "domain\username"
       * If Workgroup this **MUST** be the same user on **ALL** devices and it **MUST** be in the **Local Administrators** group **AND** have Service Logon permissions (Re-Probe utilizes SVCperm to apply service logon permissions)!
     * **"[strPWD]" - REQUIRED** - String, Administrative User Password
     * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address


 - **[Re-Probe - Activation Key .MSI Method](https://github.com/CW-Khristos/CW_MSI/blob/master/msi_reprobe_key.vbs)**
   * msi_reprobe_key.vbs "[strKEY]" "[strPRB]" "[strUSR]" "[strPWD]" "[strSVR]"
   * **Arguments** : 5, Required 4, Optional 1
     * **"[strKEY]" - REQUIRED** - String, N-Central Device Activation Key
     * **"[strPRB]" - REQUIRED** - String, N-Central Probe Type : **Workgroup / Domain**; this will be "translated" via the script to be passed as **Workgroup_Windows / Network_Windows** when calling the Probe EXE Installer.
     * **"[strUSR]" - REQUIRED** - String, Administrative User to use for Probe authentication
       * If Domain; you **MUST** pass the Domain as part of the username; ie. "domain\username"
       * If Workgroup this **MUST** be the same user on **ALL** devices and it **MUST** be in the **Local Administrators** group **AND** have Service Logon permissions (Re-Probe utilizes SVCperm to apply service logon permissions)!
     * **"[strPWD]" - REQUIRED** - String, Administrative User Password
     * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address


 - **[Re-Probe - Customer-Specific .EXE Method - DEPRECATED](https://github.com/CW-Khristos/CW_MSI/blob/master/reprobe.vbs)**
   * reprobe.vbs "[strCID]" "[strCNM]" "[strPRB]" "[strUSR]" "[strPWD]" "[strSVR]"
   * **Arguments** : 6, Required 5, Optional 1
     * **"[strCID]" - REQUIRED** - Integer, N-Central Customer ID
     * **"[strCNM]" - REQUIRED** - String, N-Central Customer Name
     * **"[strPRB]" - REQUIRED** - String, N-Central Probe Type : **Workgroup / Domain**; this will be "translated" via the script to be passed as **Workgroup_Windows / Network_Windows** when calling the Probe EXE Installer.
     * **"[strUSR]" - REQUIRED** - String, Administrative User to use for Probe authentication
       * If Domain; you **MUST** pass the Domain as part of the username; ie. "domain\username"
       * If Workgroup this **MUST** be the same user on **ALL** devices and it **MUST** be in the **Local Administrators** group **AND** have Service Logon permissions (Re-Probe utilizes SVCperm to apply service logon permissions)!
     * **"[strPWD]" - REQUIRED** - String, Administrative User Password
     * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address
     * **DEPRECATED - May work, but it may cause the device to receive a new activation key and so should only be used as a last resort**


 - **Use** : 
   * **Scheduled Task** : 
     * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select desired version of "**Re-Probe**" for "**Repository Item**" field.
     * **REQUIRED** - Set "Customer ID, Customer Name, Activation Key, Probe Type, Username, Password, and Server Address" in Command Line Parameters field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script will download and run Windows Probe EXE / MSI installer and re-configure Windows Probe if already installed.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\reprobe.txt**".
   * **Command Prompt** : 
     * Right-Click **reprobe.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter " **cscript.exe [path to script]\reprobe.vbs "[strCID]" "[strCNM]" "[strPRB]" "[strUSR]" "[strPWD]" "[strSVR]"** "


 - **Automated Functions** : 
   * Checks script version and downloads latest version, if needed
   * Downloads and executes SVCperm.vbs to apply service logon permissions
   * Downloads Windows Probe EXE / MSI install package
   * Runs Windows Probe EXE / MSI install package silently with passed arguments, with verbose logging
   * Windows Probe EXE / MSI Installer verbose install log will output to "**C:\temp\probe_install.txt**" on local device.