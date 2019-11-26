**[AcctClean](https://github.com/CW-Khristos/scripts/blob/dev/AcctClean.vbs) "strUSR"** - Designed to automate identifying and removing all unnecessary local user accounts from a target device
 - **[AcctClean Project](https://github.com/CW-Khristos/scripts/projects/16)**
 - **Current Validation** : **[Development](https://github.com/CW-Khristos/scripts/issues/59)**
 - **Current Branch** : **[dev](https://github.com/CW-Khristos/scripts/tree/dev) (Validation Development)**
 - **Arguments** : 1, Optional 1
   * **"strUSR" - OPTIONAL** - String, Passed User Account to mark as "protected" from removal by AcctClean
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**AcctClean**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script will enumerate all local user accounts and remove accounts not including "protected" user account list 'arrUSR()' or passed 'strUSR' and will then enumerate all sub-folders of "C:\Users" and remove folders by the same criteria
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\AcctClean.txt**".
   * **Command Prompt** : 
     * Right-Click **AcctClean.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter " **cscript.exe <path to script>\AcctClean.vbs "strUSR"** "
 - **Protected User Accounts** : 
   * redim arrUSR(14)
   * arrUSR(0) = "rmmtech"
   * arrUSR(1) = "admin"
   * arrUSR(2) = "administrator"
   * arrUSR(3) = "owner"
   * arrUSR(4) = "cloud"
   * arrUSR(6) = "Guest"
   * arrUSR(7) = "Public"
   * arrUSR(8) = "All Users"
   * arrUSR(9) = "_ _ sbs _ netsetup _ _" (without spaces, these were included to stop mark-down formatting)
   * arrUSR(10) = "Default"
   * arrUSR(11) = "Default User"
   * arrUSR(12) = "DefaultAccount"
   * arrUSR(13) = "WDAGUtilityAccount"
   * arrUSR(14) = "UpdatusUser"
 - **Automated Functions** : 
   * Checks script version and downloads latest version, if needed
   * Enumerates current Local User Accounts and removes Accounts not including "protected" user account strings
   * Enumerates "C:\Users" user sub-folders and removes folders not including "protected" user account strings