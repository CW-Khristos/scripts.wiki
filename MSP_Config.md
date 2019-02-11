**[MSP_Config](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/MSP_Config.vbs) "strHDR" "strCHG"** - Designed to update the MSP Backup 'config.ini' file in a semi-automated fashion, currently can only add internal strings.
 - **Current Validation** : **[Validated]**
 - **Arguments** : 2, Required 2
   * **"strHDR" - REQUIRED** - String, Identify which Header ("Section") of 'config.ini' file to modify
   * **"strCHG" - REQUIRED** - String, Line to add to 'config.ini' file
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**MSP_Config**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Configure Arguments "**strHDR**" "**strCHG**" accordingly, replacing everything in quotes with the appropriate values; for more information on the 'config.ini' file and a list of configurable "Internal Strings" and their possible values, please see [MSP Backup Config.ini](http://help.solarwinds.com/backup/documentation/Content/backup-manager/backup-manager-guide/configuration.htm) and [MSP Backup Misc. Settings](http://help.solarwinds.com/backup/documentation/Content/backup-manager/backup-manager-guide/config-misc-settings.htm)
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\MSP_Config.txt**"
   * **Command Prompt** : 
     * Right-Click MSP_Config.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\MSP_Config.vbs "strHDR" "strCHG"**"; for more information on the 'config.ini' file and a list of configurable "Internal Strings" and their possible values, please see [MSP Backup Config.ini](http://help.solarwinds.com/backup/documentation/Content/backup-manager/backup-manager-guide/configuration.htm) and [MSP Backup Misc. Settings](http://help.solarwinds.com/backup/documentation/Content/backup-manager/backup-manager-guide/config-misc-settings.htm)
 - **Automated Functions** : 
   * Parses MSP Backup 'config.ini' file, locating "Section" to modify via strHDR
   * Parses MSP Backup 'config.ini' file, if strCHG is not found, will add strCHG as the last line under the specified "Header"