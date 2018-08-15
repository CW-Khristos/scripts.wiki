**[MSP_Config](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/MSP_Config.vbs)** - Designed to update the MSP Backup 'config.ini' file in a semi-automated fashion, currently can only add internal strings.
 - **Current Validation** : **[Validated]**
 - **Arguments** : 2, Required 2
   * "strHDR" - String, Identify which Section of 'config.ini' file to modify
   * "strCHG" - String, Line to add to 'config.ini' file
 - **Use** : 
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set RMMTech credentials, select "**MSP_Config**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Configure Arguments "**strHDR**" "**strCHG**" accordingly, replacing everything in quotes with the appropriate values.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\MSP_Config.txt**"
   * **Command Prompt** : 
     * Right-Click MSP_Config.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\MSP_Config.vbs "strHDR" "strCHG"**"
 - **Automated Functions** : 
   * Parses MSP Backup 'config.ini' file, locating "Section" to modify via strHDR
   * Parses MSP Backup 'config.ini' file, if strCHG is not found, will add strCHG as the last line under the specified "Section"