**LSVperm** - Update MSP Backup service logon, restricts LSV permissions.
 - **[LSVperm Project](https://github.com/CW-Khristos/scripts/projects/10)**
 - **Current Validation** : **[Validated](https://github.com/CW-Khristos/scripts/pull/74)**
 - **Current Branch** : **[master](https://github.com/CW-Khristos/scripts/tree/master) (Validated)**


 - **Known Bugs** : 
   * [LSVperm.vbs - No Fix - Takeown Bug](https://github.com/CW-Khristos/scripts/issues/34) - Found that when running LSVperm manually (not as a scheduled task in NCentral), the "takeown" commands are issued as the user running the task, this was causing the local system to be the user "takeown" grants permissions to instead of passed user. Attempted to correct with switches to pass takeown the user as well, takeown doesn't really operate in this manner to give another user ownership. Due to this, LSVperm will need to be a scheduled task or run by a technician in a remote session, using the remote CMD shell in NCentral or MSP Connect will always result in takeown running as the system


 - **[LSVperm](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/LSVperm.vbs)**
   * LSVperm.vbs "[strLSV]" "[strUSR]" "[strPWD]" "[strOPT]"
   * **Arguments** : 4, Required 4
     * **"[strLSV]" - REQUIRED** - String, Path to MSP Backups Local SpeedVault
     * **"[strUSR]" - REQUIRED** - String, Username to  set ownership / lock permissions, should be RMMTech
       * If Domain; you **MUST** pass the Domain as part of the username; ie. "domain\username"
     * **"[strPWD]" - REQUIRED** - String, Target User Password for logon
     * **"[strOPT]" - REQUIRED** - String, Target 'Local' / 'Domain' Logon


 - **Use** : 
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**LSVperm**" for "**Repository Item**" field.
     * Configure Arguments "**[strLSV]**" "**[strUSR]**" "**[strPWD]**" "**[strOPT]**" accordingly, replacing everything in quotes with the appropriate values for the customer's setup (use our RMMTech for "**[strUSR]**" and "**[strPWD]**").
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 6+ hours, the script will be busy reassigning permissions for the MSP Backup LSV destination folder and files. The size of the backups is a consideration for this time, it may need to be extended or it may be more efficient to create a new folder, removing the previous one. This will re-sync the LSV with new files, but will require far less time.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\LSVperm.txt**"
   * **Command Prompt** : 
     * Right-Click LSVperm.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\LSVperm.vbs "[strLSV]" "[strUSR]" "[strPWD]" "[strOPT]"**"


 - **Automated Functions** : 
   * Stops "**Backup Service Controller**" service, updates service logon with **Username** and **Password** credentials
   * Takes ownership of **LSV Path**, removes all configured User permissions, assigns Full Control to **Username**
   * Restarts "**Backup Service Controller**" service with updated service logon.
     * **Note** : After executing script, if the "**Backup Service Controller**" service fails to start, RMMTech likely needs the "Logon as a Service" rights, see [SVCperm](https://github.com/CW-Khristos/scripts/wiki/SVCperm) for granting a user Service Logon permissions; for more info, [Grant Logon as a Service](https://www.morgantechspace.com/2013/11/Set-or-Grant-Logon-As-A-Service-right-to-User.html#ViaCommandLine)