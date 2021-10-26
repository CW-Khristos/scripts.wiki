**[Disk_Usage](https://github.com/CW-Khristos/scripts/blob/master/disk_usage.vbs)** - Automates download and execution of X.Robot CMD Utility to perform analysis and reporting of disk usage, if no arguments are passed will write disk analysis to "C:\IT\Scripts"
 - **Current Validation** : **[Validated]**
 - **Current Branch** : **[master](https://github.com/CW-Khristos/scripts/tree/master) (Validated)**

 - * Disk_Usage.vbs "[strPATH]" "[strFORM]"
 - **Arguments** : 2, Optional 2
     * **"[strPATH]" - OPTIONAL** - String, Path to save the X.Robot disk report to; defaults as "C:\IT\Scripts"
     * **"[strFORM]" - OPTIONAL** - String, Format of X.Robot disk report; accepts "HTM", "CSV"; defaults as "HTM"

 - **Use** : 
   * **Note** : Script will always run in a command prompt.
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set administrative credentials if needed. Select "**Disk_Usage**" for "**Repository Item**" field.
     * Configure Arguments "**[strPATH]**" "**[strFORM]**" accordingly if desired, replacing everything in quotes with the appropriate values.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Set notifications as desired and run the scheduled task. Will write script output to "**C:\temp\disk_usage**"
   * **Command Prompt** : 
     * Right-Click **disk_usage.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\disk_usage.vbs**"
       * or
       * Enter "**cscript.exe //nologo <path to script>\disk_usage.vbs "[strPATH]" "[strFORM]"**"

 - **Automated Functions** : 
   * Download and executes X.Robot CMD Utility
   * Save X.Robot disk usage report as HTM or CSV file in specified path