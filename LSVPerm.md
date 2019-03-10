**[LSVperm](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/LSVperm.vbs)** - Update MSP Backup service logon, restricts LSV permissions.
 - **[LSVperm Project](https://github.com/CW-Khristos/scripts/projects/10)**
 - **Current Validation** : **[Validated]**
 - **Known Bugs** : [LSVperm.vbs - No Fix - Takeown Bug](https://github.com/CW-Khristos/scripts/issues/34)
 - **Arguments** : 3, Required 3
   * "LSV Path" - String, Path to MSP Backups Local SpeedVault
   * "Username" - String, Username to  set ownership / lock permissions, should be RMMTech
   * "Password" - String, Password for User which will have permissions, should be RMMTech password.
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * **Must Set RMMTech credentials for LSVperm.vbs to execute [takeown](https://github.com/CW-Khristos/scripts/issues/34) correctly**, select "**LSVperm**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 6+ hours, the script will be busy reassigning permissions for the MSP Backup LSV destination folder and files. The size of the backups is a consideration for this time, it may need to be extended or it may be more efficient to create a new folder, removing the previous one. This will re-sync the LSV with new files, but will require far less time.
     * Configure Arguments "**LSV Path**" "**Username**" "**Password**" accordingly, replacing everything in quotes with the appropriate values for the customer's setup (use our RMMTech for "**Username**" and "**Password**").
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\LSVperm.txt**"
   * **Command Prompt** : 
     * Right-Click LSVperm.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\LSVperm.vbs "LSV Path" "Username" "Password"**"
 - **Automated Functions** : 
   * Stops "**Backup Service Controller**" service, updates service logon with **Username** and **Password** credentials
   * Takes ownership of **LSV Path**, removes all configured User permissions, assigns Full Control to **Username**
   * Restarts "**Backup Service Controller**" service with updated service logon.
     * **Note** : After executing script, if the "**Backup Service Controller**" service fails to start, RMMTech likely needs the "Logon as a Service" rights, see [SVCperm](https://github.com/CW-Khristos/scripts/wiki/SVCperm) for granting a user Service Logon permissions; for more info, [Grant Logon as a Service](https://www.morgantechspace.com/2013/11/Set-or-Grant-Logon-As-A-Service-right-to-User.html#ViaCommandLine)