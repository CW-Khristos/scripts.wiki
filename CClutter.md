**[CClutter](https://github.com/CW-Khristos/scripts/blob/master/CClutter.vbs)** - Removes designated folders and contents, Will write logfile to "C:\cclutter.txt"
 - **Current Validation** : **[Validated]**
 - **Arguments** : 
   * Does not accept arguments at this time
 - **Use** : 
   * **Note** : Script will always run in a command prompt.
   * **Note** : Integrated into Self-Healing options for Server, Workstation, and Laptop service templates.
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set administrative credentials if needed. Select "**CClutter**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script is fully automated and will recursively search target directories attempting to delete files and sub-folders.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\cclutter.txt**".
   * **Command Prompt** : 
     * Right-Click cclutter.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\cclutter.vbs**"
 - **Automated Functions** : 
   * Attempts to delete files from targeted directories
 - **Directories Targeted** : 
   * "C:\Windows\Temp"
   * "C:\Windows\Logs\CBS"
   * "C:\Windows\SoftwareDistribution"
   * "C:\Program Files (x86)\N-able Technologies\NablePatchCache"
   * "C:\Program Files\Microsoft\Exchange Server\V15\Logging" (Sub-Directory Logs)
   * "C:\inetpub\logs\LogFiles" (Sub-Directory Logs)
   * (WIP) Accepting passed directory via CMD