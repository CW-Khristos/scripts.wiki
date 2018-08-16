**[SNMPparam](https://github.com/CW-Khristos/scripts/blob/master/SNMPparam.vbs)** - Designed to configure / monitor SNMP configurations.
 - **[SNMPparam Project](https://github.com/CW-Khristos/scripts/projects/5)**
 - **Current Validation** : **[Not Validated]**
 - **Arguments** : 3, Required 3
   * "**strMOD**" - String, Sets the script "Mode", this must be the frist argument : **clear / modify / query**
   * "**strSNMP**" - String, Sets the SNMP Community String, this must be the second argument
   * "**strTRP**" - String, Sets the SNMP Trap Agent/s, this must be the third argument, separate multiple Trap destinations with a ","
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
     * Set administrative credentials if needed. Select "**SNMPparam**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script is fully automated and will delete ("**clear**"), read ("**query**"), or change ("**modify**") SNMP configurations via the registry. If SNMP is not installed, the script will install it prior to performing configurations.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\snmpparam.txt**".
   * **Command Prompt** : 
     * Right-Click auto_plan.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter " **cscript.exe //nologo <path to script>\SNMPparam.vbs "strMOD" "strSNMP" "strTRP"** "
 - **Automated Functions** : 
   * Removes all current SNMP Registry settings
   * Reads SNMP Registry settings and displays them on-screen
   * Installs SNMP and configures SNMP settings via Registry (removes previous settings)