**MSP_Archive** - Designed to update the MSP Backup 'config.ini' file in a semi-automated fashion, currently can only add internal strings.
 - **[MSP_ArchiveProject](https://github.com/CW-Khristos/scripts/projects/23)**
 - **Current Validation** : **[Validated](https://github.com/CW-Khristos/scripts/pull/74)**
 - **Current Branch** : **[master](https://github.com/CW-Khristos/scripts/tree/master) (Validated)**


 - **[MSP_Archive](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/MSP_Archive.vbs)**
   * MSP_Archive.vbs "[name]" "[active]" "[active]" "[datasource]" "[days]" "[months]" "[time]" "[execute]"
   * **Arguments** : 7, Required 7
     * "**[name]**" - String, Archive Schedule Name, should not contain special characters
     * "**[active]**" - Integer (0 - disabled / 1 - enabled - default)
     * "**[datasource]**" - String for any available MSP Backup datasource (ie. FileSystem, SystemState, All)
     * "**[days]**" - Integer (multi), Can be a single day (ie. "1") or multiple comma separated combinations (ie. "1,15,Last") or "All"
     * "**[months]**" - String (multi), Can be any 3 character month abbreviation, comma separated combination of month abbreviations, or "All"
     * "**[time]**" - String, Can be set to any 24-hour format time (ie. 22:00 = 10pm)
     * "**[execute]**" - Boolean ("true" / "false" - default), Set script execution to apply configurations


 - **Use** : 
     * A System "Default" was pushed once using - msp_archive.vbs "CW_DEFAULT_MSPARCHIVE" "1" "All" "1,15,Last" "All" "22:00" "true"
   * **Scheduled Task** : 
     * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
     * Set administrative credentials if needed, select "**Set_MSPArchive**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Configure Arguments "**[name]**" "**[active]**" "**[datasource]**" "**[days]**" "**[months]**" "**[time]**" "**[execute]**" accordingly, replacing everything in quotes with the appropriate values for the customer's setup
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\set_msparchive.txt**"
   * **Command Prompt** : 
     * Right-Click **set_msparchive.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter " **cscript.exe //nologo <path to script>\set_msparchive.vbs "[name]" "[active]" "[datasource]" "[days]" "[months]" "[time]" "[execute]"** "


 - **Automated Functions** : 
   * Configures MSP Backup Archive Schedule via the MSP Backup ClientTool.exe utility