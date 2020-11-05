**[FastNet](https://github.com/CW-Khristos/scripts/blob/master/fastnet.vbs)** - Automates download and execution of Fast SpeedTest CMD Utility, Will write logfile to "C:\temp\fastnet"
 - **Current Validation** : **[Validated]**
 - **Arguments** : None
 - **Use** : 
   * **Note** : Script will always run in a command prompt.
   * **Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set administrative credentials if needed. Select "**FastNet**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\fastnet**"
   * **Command Prompt** : 
     * Right-Click **fastnet.vbs**, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo <path to script>\fastnet.vbs**"
 - **Automated Functions** : 
   * Download and executes Ookla SpeedTest CLI Utility, with logging
   * Captures ISP, Latency, Jitter, U/L, D/L, Packet Loss, and SpeedTest Result URL