**[Re-Agent](https://github.com/CW-Khristos/CW_MSI/blob/dev/reagent.vbs) "strCID" "strCNM" "strSVR"** - Designed to automate download and install of CW Windows Agent software.
 - **[Re-Agent Project](https://github.com/CW-Khristos/CW_MSI/projects/1)**
 - **Current Validation** : **[Validated](https://github.com/CW-Khristos/CW_MSI/issues/11)**
 - **Current Branch** : **[dev](https://github.com/CW-Khristos/CW_MSI/tree/dev) (Validation Development)**
 - **Arguments** : 3, Required 2, Optional 1
   * **"strCID" - REQUIRED** - Integer, N-Central Customer ID
   * **"strCNM" - REQUIRED** - String, N-Central Customer Name
   * **"strSVR" - OPTIONAL** - String, N-Central Server Address
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**Re-Agent**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script will download and run Windows Agent MSI installer and re-configure Windows Agent if already installed.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\reagent.txt**".
   * **Command Prompt** : 
     * Right-Click **reagent.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter " **cscript.exe //nologo <path to script>\reagent.vbs "strCID" "strCNM" "strSVR"** "
 - **Automated Functions** : 
   * Checks script version and downloads latest version, if needed
   * Downloads Windows Agent MSI install package
   * Runs Windows Agent MSI install package silently with passed arguments, with verbose logging
   * Windows Agent MSI Installer verbose install log will output to "**C:\temp\agent_install.txt**" on local device.