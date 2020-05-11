**SVCperm"** - Designed to configure Service Logon permissions for target user and optionally apply user logon credentials to target service.
 - **[SVCperm Project](https://github.com/CW-Khristos/scripts/projects/7)**
 - **Current Validation** : **[Validated](https://github.com/CW-Khristos/scripts/pull/74)**
 - **Current Branch** : **[master](https://github.com/CW-Khristos/scripts/tree/master) (Validated)**

 - **[SVCperm](https://github.com/CW-Khristos/scripts/blob/master/SVCperm.vbs)**
   * SVCperm.vbs "[strUSR]" "[strOPT]" "[strPWD]" "[strSVC]"
   * **Arguments** : 4, Required 2, Optional 2
     * **"[strUSR]" - REQUIRED** - String, Target User for Service Logon permissions
     * **"[strOPT]" - REQUIRED** - String, Target 'Local' / 'Domain' Logon
     * **"[strPWD]" - OPTIONAL** - String, Target User Password for logon
     * **"[strSVC]" - Optional** - String, Target Service to update with Target User Logon


 - **Use** : 
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**SVCperm**" for "**Repository Item**" field.
     * Configure Arguments "**[strUSR]**" "**[strOPT]**" "**[strPWD]**" "**[strSVC]**" accordingly, replacing everything in quotes with the appropriate values for the customer's setup (use our RMMTech for "**[strUSR]**" and "**[strPWD]**").
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1 hours, the script will modify the target devices' Security Policy and force a policy update to apply service logon permission for target user; and, if configured, will stop and restart the target service to update and apply the service's new logon credentials, this should complete within a few minutes.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\SVCperm.txt**"
   * **Command Prompt** : 
     * Right-Click **SVCperm.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\SVCperm.vbs "[strUSR]" "[strOPT]" "[strPWD]" "[strSVC]"**"


 - **Automated Functions** : 
   * Exports device User Rights Security Database to temporary file c:\temp\config.inf for editing
   * Modifies c:\temp\config.inf, adding target user to "SeServiceLogon = "; if user exists at both Local and Domain levels, script will add **both**
   * If user password and target service name are provided, script will stop and restart target service to update target service's logon credentials with supplied credentials.