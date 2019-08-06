**[Re-Agent](https://github.com/CW-Khristos/CW_MSI/blob/dev/reagent.vbs) "strCID" "strCNM" "strSVR"** - Designed to automate download and install of CW Windows Agent software.
 - **[Re-Agent Project](https://github.com/CW-Khristos/CW_MSI/projects/1)**
 - **Current Validation** : **[Validated](https://github.com/CW-Khristos/CW_MSI/issues/11)**
 - **Current Branch** : **[master](https://github.com/CW-Khristos/CW_MSI/tree/master) (Validated)**
 - **Arguments** : 2, Required 1, Optional 1
   * **"strCID" - REQUIRED** - Integer, N-Central Customer ID
   * **"strSVR" - OPTIONAL** - String, N-Central Server Address
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**Re-Agent**" for "**Repository Item**" field.
     * **REQUIRED** - Set "**customer ID**" in Command Line Parameters field.
     * **OPTIONAL** - Set "**server address**" in Command Line Parameters field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script will download and run Customer Specific Windows Agent EXE installer and re-configure Windows Agent if already installed.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\REAGENT**".
   * **Command Prompt** : 
     * Right-Click **reagent.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter " **cscript.exe path_to_script\reagent.vbs "strCID" "strSVR"** "
 - **Automated Functions** : 
   * Checks script version and downloads latest version, if needed
   * Downloads Customer Specific Windows Agent EXE install package
   * Runs Customer Specific Windows Agent EXE install package silently with passed arguments, with verbose logging
   * (OBSOLETE : EXE Installer does not allow for verbose logging) Windows Agent MSI Installer verbose install log will output to "**C:\temp\agent_install.txt**" on local device.