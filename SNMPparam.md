***
## **SNMPparam**
  * **[SNMPparam Project](https://github.com/CW-Khristos/scripts/projects/5)**
  * **Current Validation** : **[Validated]**
  * Designed to configure / monitor SNMP configurations
***
## **Script Details :**
  * [SNMPparam](https://github.com/CW-Khristos/scripts/blob/master/SNMPparam.vbs)
  * **Command :** SNMPparam.vbs "[strMOD]" "[strSNMP]" "[strTRP]"
  * **Arguments :** 3, Required 3 to configure SNMP, Required 1 to clear / query SNMP
    * **[strMOD] - REQUIRED** - String, Sets the script "Mode", this must be the frist argument : **clear / modify / query**
    * **[strSNMP] - OPTIONAL** - String, Sets the SNMP Community String, this must be the second argument
    * **[strTRP] - OPTIONAL** - String, Sets the SNMP Trap Agent/s, this must be the third argument, separate multiple Trap destinations with a ","
***
## **Use** : 
   * **Scheduled Task** : 
     * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
     * Set administrative credentials if needed. Select "**SNMPparam**" for "**Repository Item**" field.
     * **REQUIRED** - Set optional parameter values as desired
       * **Parameters requirements vary based on function; but the first parameter [strMOD] is always required**
       * If you wish to simply query SNMP configurations; only pass "query" as the first parameter [strMOD]
         * `SNMPparam.vbs "query"`
       * If you wish to clear all SNMP configurations; only pass "clear" as the first parameter [strMOD]
         * `SNMPparam.vbs "clear"`
       * If you wish to install / configure SNMP; **all** parameters are required, pass "modify" as the first parameter [strMOD] and the SNMP Community String and SNMP Traps as the second [strSNMP] and third parameters [strTRP]
         * `SNMPpara.vbs "modify" "[strSNMP]" "[strTRP]"`
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script is fully automated and will delete ("**clear**"), read ("**query**"), or change ("**modify**") SNMP configurations via the registry. If SNMP is not installed, the script will install it prior to performing configurations.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\snmpparam.txt**".

   * **Command Prompt :**
     * Right-Click auto_plan.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * ```cscript.exe [path to script]\SNMPparam.vbs "[strMOD]" "[strSNMP]" "[strTRP]"```

   * **Automated Functions : **
     * Removes all current SNMP Registry settings
     * Reads SNMP Registry settings and displays them on-screen
     * Installs SNMP and configures SNMP settings via Registry (removes previous settings)