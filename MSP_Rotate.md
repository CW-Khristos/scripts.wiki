**[MSP_Rotate.vbs](https://github.com/CW-Khristos/scripts/blob/dev/MSP%20Backups/MSP_Rotate.vbs) "strLSV" "intAGE" "blnRUN"** - Designed to archive and rotate MSP Backup Debug Logs and LSV Destination storage.
 - **[MSP_Rotate Project](https://github.com/CW-Khristos/scripts/projects/9)**
 - **Current Validation** : **[Validated](https://github.com/CW-Khristos/scripts/issues/26)**
 - **Current Branch** : **[dev](https://github.com/CW-Khristos/scripts/tree/dev) (Validation Development)**
 - **Arguments** : 3, Required 1, Optional 2
   * **"strLSV" - REQUIRED** - String, LSV Destination path, can be blank ("") as script will attempt to locate LSV Destination
   * **"intAGE" - OPTIONAL** - Integer, Age (in days) of files / folders to retain, those modified **after** this period will be archived and deleted.
   * **"blnRUN" - OPTIONAL** - Boolean, **"true / false"**  to set whether files / folders should be archived and deleted
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**MSP_Rotate**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 4+ hours, the script will recursively search LSV Destination and MSP Backup Debug Log locations for files / folders which have not been modified since target Age, files / folders "older" than this will be archived and deleted.
     * Configure Arguments "**strLSV**" "**intAGE**" "**blnRUN**" accordingly, replacing everything in quotes with the appropriate values.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\MSP_Rotate.txt**"
   * **Command Prompt** : 
     * Right-Click **MSP_Rotate.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\MSP_Rotate.vbs "strLSV" "intAGE" "blnRUN"**"
 - **Automated Functions** : 
   * Recursively searches MSP Backup LSV Destination for files / folders not modified in specified days, files / folders will be archived and deleted
   * Recursively searches MSP Backup Debug Log directories for files / folders not modified in specified days, files / folders will be archived and deleted