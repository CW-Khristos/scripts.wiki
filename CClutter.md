***
# **CClutter**
  * **[CClutter Project](https://github.com/CW-Khristos/scripts/projects/20)**
  * **Current Validation : [Validated](https://github.com/CW-Khristos/scripts/issues/77)**
  * **Current Branch : [master](https://github.com/CW-Khristos/CW_MSI/tree/master) (Validated)**
  * Removes designated folders and contents, Will write logfile to "C:\temp\cclutter.txt"
***
## **Script Details :**
  * **[CClutter](https://github.com/CW-Khristos/scripts/blob/master/CClutter.vbs)**
  * **Command :** `cscript.exe CClutter.vbs "[blnLOG]" "[strFOL]"`
  * **Arguments :** 2, Optional 2
    * **[blnLOG] - OPTIONAL** - Boolean, **"true" / "false"** to write output to logfile
    * **[strFOL] - OPTIONAL** - String, String to set target folder for cleanup
***
## **Use :**
   ```
   Note : Script will always run in a command prompt.
   Note : Integrated into Self-Healing options for Server, Workstation, and Laptop service templates.
   ```
   * **Scheduled Task :**
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set administrative credentials if needed. Select "**CClutter**" for "**Repository Item**" field.
     * **REQUIRED** - Set optional parameter values as desired
       * **Parameters are optional**
       * If you do not wish to create a logfile or target a specific folder delete all parameters after "CClutter.vbs"
         * `CClutter.vbs`
       * Otherwise; set **[blnLOG]** and **[strFOL]** in "**Command Line Parameters**" field
         * `CClutter.vbs "true" "c:\IT"`
       * If you do not wish to target a specific folder **only** pass the first parameter **[blnLOG]**
         * `CClutter.vbs "true"` or `CClutter.vbs "false"`
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 4+ hours, the script is fully automated and will recursively search target directories attempting to delete files and sub-folders.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\cclutter.txt**", if enabled.

   * **Command Prompt :**
     * Right-Click **cclutter.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * ```cscript.exe [path to script]\cclutter.vbs "[blnLOG]" "[strFOL]"```

   * **Automated Functions :**
     * Attempts to delete files from targeted directories
***
##  **Directories Targeted :**
```
    # THESE FOLDERS REQUIRE RETRIEVAL FROM ENVIRONMENTAL VARIABLES
    C:\Windows\Temp
    C:\Windows\Logs\CBS
    C:\Windows\SoftwareDistribution
    # THESE FOLDERS ARE NORMAL FOLDER PATHS
    C:\temp
    C:\Program Files\N-able Technologies\NablePatchCache
    C:\Program Files\N-able Technologies\UpdateServerCache
    C:\Program Files (x86)\N-able Technologies\NablePatchCache
    C:\Program Files (x86)\N-able Technologies\UpdateServerCache
    C:\ProgramData\N-able Technologies\AutomationManager\Logs
    C:\ProgramData\N-able Technologies\AutomationManager\temp
    C:\ProgramData\N-able Technologies\AutomationManager\ScriptResults
    C:\ProgramData\GetSupportService\logs
    C:\ProgramData\GetSupportService_N-Central\logs
    C:\ProgramData\GetSupportService_N-Central\Updates
    C:\inetpub\logs\LogFiles\W3SVC2
    C:\inetpub\logs\LogFiles\W3SVC1
    # EXCHANGE LOGGING FOLDERS
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\Diagnostics\AnalyzerLogs
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\Diagnostics\CertificateLogs
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\Diagnostics\CosmosLog
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\Diagnostics\DailyPerformanceLogs
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\Diagnostics\Dumps
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\Diagnostics\EtwTraces
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\Diagnostics\Poison
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\Diagnostics\ServiceLogs
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\Diagnostics\Watermarks
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\MailboxAssistantsLog
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\MailboxAssociationLog
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\MigrationMonitorLogs
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\RpcHttp\W3SVC1
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\RpcHttp\W3SVC2
    C:\Program Files\Microsoft\Exchange Server\V15\Logging\HttpProxy\RpcHttp
    # (WIP) Accepting passed directory via CMD
```