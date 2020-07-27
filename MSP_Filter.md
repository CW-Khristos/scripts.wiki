**MSP_Filter - Requires Admin / Elevation to enumerate other User Folders** - Designed to apply automated Inclusions and Exclusions. Always start with a "Full" Selection of C: Drive.

Local Operation :
[Inclusions](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/includes.txt) - 
[Exclusions](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/filters.txt)

Cloud Operation :

[Inclusions](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/cloud_includes.txt) - 
[Exclusions](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/cloud_filters.txt)


 - **[MSP_Filter Project](https://github.com/CW-Khristos/scripts/projects/21)**
 - **Current Validation** : **[Development](https://github.com/CW-Khristos/scripts/issues/76)**
 - **Current Branch** : **[dev](https://github.com/CW-Khristos/scripts/tree/dev) (Development)**


 - **[MSP_Filter](https://github.com/CW-Khristos/scripts/blob/dev/MSP%20Backups/MSP_Filter.vbs)**
   * MSP_Filter.vbs "[strOPT]" "[strEXCL]" "[strINCL]" "[strUSR]"
   * **Arguments** : 4, Required 1, Optional 3
     * **"[strOPT]" - REQUIRED** - String, Value to indicate 'Local' or 'Cloud' filter operation
     * **"[strEXCL]" - OPTIONAL** - String, Value to hold passed 'Filters'; Separate multiple 'Filters' via "|"
     * **"[strINCL]" - OPTIONAL** - String, Value to hold passed 'Inclusions'; Separate multiple 'Inclusions' via "|"
     * **"[strUSR]" - OPTIONAL** - String, Value to hold passed 'User Account' to exclude


 - **Use** : 
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**MSP_Filter**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Configure Arguments "**[strOPT]**" "**[strEXCL]**" "**[strINCL]**" "**[strUSR]**" accordingly, replacing everything in quotes with the appropriate values; for more information on the 'config.ini' file and a list of configurable "Internal Strings" and their possible values
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\MSP_Config.txt**"
   * **Command Prompt** : 
     * Right-Click MSP_Filter.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\MSP_Filter.vbs "[strOPT]" "[strEXCL]" "[strINCL]" "[strUSR]"**"


 - **Automated Functions** : 
   * Downloads 'Local / Cloud' "filters.txt" definition files for automated application of exclusions to MSP Backups Files & Folders datasource selections
   * Downloads 'Local / Cloud' "includes.txt" definition files for automated application of inclusions to MSP Backups Files & Folders datasource selections
   * Enumerates local device 'User Folders' under "C:\Users" to apply 'Unneeded / To Exclude' User Directory exclusions; this occurs on all User Folders found matching 'Unneeded / To Exclude' Users defined by 'arrEXCL()'; the "root" folder is included initially, and then all sub-folders are excluded (retaining user reg files etc), and finally the "desktop.ini" files in each sub-folder are included to retain original folder structure
   * Enumerates local device 'User Folders' under "C:\Users" to apply 'AppData' Directory exclusions defined by 'arrAPP()'; this occurs on all found User Folders with the exception of those matching the above 'Unneeded / To Exclude' Users and the 'Protected' Users defined by 'arrPUSR()'; which will be included in MSP Backups Files & Folders datasource selections
   * Additional 'Protected' Strings, Files, Extensions, and Directories can be expanded upon which will result in inclusion of matches to these in the MSP Backups Files & Folders data source selections; these are defined by 'arrPFOL()'