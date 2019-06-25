**[Re-Probe](https://github.com/CW-Khristos/CW_MSI/blob/dev/reprobe.vbs) "strCID" "strCNM" "strPRB" "strUSR" "strPWD" "strSVR"** - Designed to automate download and install of CW Windows Probe software.
 - **[Re-Probe Project](https://github.com/CW-Khristos/CW_MSI/projects/2)**
 - **Current Validation** : **[Development](https://github.com/CW-Khristos/CW_MSI/issues/12)**
 - **Current Branch** : **[dev](https://github.com/CW-Khristos/CW_MSI/tree/dev) (Validation Development)**
 - **Arguments** : 6, Required 5, Optional 1
   * **"strCID" - REQUIRED** - Integer, N-Central Customer ID
   * **"strCNM" - REQUIRED** - String, N-Central Customer Name
   * **"strPRB" - REQUIRED** - String, N-Central Probe Type : **Workgroup / Domain**; this will be "translated" via the script to be passed as **Workgroup_Windows / Network_Windows** when calling the Probe MSI Installer.
   * **"strUSR" - REQUIRED** - String, Administrative User to use for Probe authentication; if Workgroup this **MUST** be the same user on **ALL** devices and it **MUST** be in the **Local Administrators** group **AND** have Service Logon permissions (Re-Probe utilizes SVCperm to apply service logon permissions)!
   * **"strPWD" - REQUIRED** - String, Administrative User Password
   * **"strSVR" - OPTIONAL** - String, N-Central Server Address
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**Re-Probe**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script will download and run Windows Probe MSI installer and re-configure Windows Probe if already installed.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\reagent.txt**".
   * **Command Prompt** : 
     * Right-Click **reprobe.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter " **cscript.exe <path to script>\reprobe.vbs "strCID" "strCNM" "strPRB" "strUSR" "strPWD" "strSVR"** "
 - **Automated Functions** : 
   * Checks script version and downloads latest version, if needed
   * Downloads and executes SVCperm.vbs to apply service logon permissions
   * Downloads Windows Probe MSI install package
   * Runs Windows Probe MSI install package silently with passed arguments, with verbose logging
   * Windows Probe MSI Installer verbose install log will output to "**C:\temp\probe_install.txt**" on local device.