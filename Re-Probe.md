**[Re-Probe](https://github.com/CW-Khristos/CW_MSI/blob/master/reprobe.vbs)** - Designed to automate download and install of CW Windows Probe software.
 - **[Re-Probe Project](https://github.com/CW-Khristos/CW_MSI/projects/2)**
 - **Current Validation** : **[Validated](https://github.com/CW-Khristos/CW_MSI/issues/6)**
 - **Arguments** : 6, Required 6
   * "**Customer ID**" - N-Central Customer ID
   * "**Customer Name**" - N-Central Customer Name
   * "**Probe Type**" - N-Central Probe Type : **Workgroup_Windows / Network_Windows**
   * "**Domain**" - Domain Name of devices; if Workgroup, this argument is not used but **MUST** be passed!
   * "**Username**" - Administrative User to use for Probe authentication; if Workgroup this **MUST** be the same user on **ALL** devices and it **MUST** be in the **Local Administrators** group
   * "**Password**" - Administrative User Password
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
     * Set administrative credentials if needed. Select "**Re-Probe**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script will download and run Windows Probe MSI installer and re-configure Windows Agent if already installed.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\reagent.txt**".
   * **Command Prompt** : 
     * Right-Click reprobe.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter " **cscript.exe //nologo <path to script>\reprobe.vbs "customer id" "customer name" "probe type" "domain name" "username" "password"** "
 - **Automated Functions** : 
   * Checks script version and downloads latest version, if needed
   * Downloads Windows Probe MSI install package
   * Runs Windows Probe MSI install package silently with passed arguments, with verbose logging