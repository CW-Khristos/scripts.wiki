**(WIP) [Auto_Plan](https://github.com/CW-Khristos/scripts/blob/Auto_Plan/auto_plan.vbs)** - Script is designed to automate / provide consistency with setup of protection plan setup options. This will require technicians to provide "customized" options during execution of script, each "Stage" of Auto_Plan is focused on applying specific settings which are either required or at least beneficial to setup within N-Central or in support of monitoring by N-Central or the Windows Probe Software installed at customer site, "Stages" are meant to be run in the order they are presented; with some circumstances which will require running the same "Stage" a second time.
 - **[Auto_Plan Project](https://github.com/CW-Khristos/scripts/projects/3)**
 - **Proof of Concept** : [**Workgroup Environment**](https://computerwarriors.sharepoint.com/:v:/s/BizClass/EUJleN6U61FPnPHpKLqS3iEBYvNe7j3YsKjBy76kDxDv-g?e=51TaAf) -- [**Domain Environment**](https://computerwarriors.sharepoint.com/:v:/s/BizClass/EayQhXv3zmhOgFjbcqgO45sBOK-4IwkZo6VLlMCbiBA0mQ?e=WQJcku)
 - **Current Validation** : **[Not Validated](https://github.com/CW-Khristos/scripts/issues/6)**
 - **Current Branch** : **[Auto_Plan](https://github.com/CW-Khristos/scripts/tree/Auto_Plan) (Isolated Development)**
 - **Arguments** : 
   * Does not accept arguments at this time
 - **Use** : 
   * **(WIP) Scheduled Task** : 
     * Create new "Scripting" scheduled task in N-Central, give the task a meaningful name
     * Set administrative credentials if needed. Select "**Auto_Plan**" for "**Repository Item**" field.
     * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
     * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script is not fully automated and will require technician interaction to configure / provide download sources / perform installation setups.
     * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\auto_plan.txt**".
   * **Command Prompt** : 
     * Right-Click auto_plan.vbs, select "**Properties**"
     * Ensure script is not **blocked**;
       * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
     * Run **Command Prompt as Admin**
       * Enter "**cscript.exe //nologo "path_to_script\auto_plan.vbs"**"
 - **Automated Functions** : 
   * Changes power plan to High Performance
   * Disables hibernation options and starts and configures Network Discovery services to "auto" start
   * Allows for renaming computer with reminder regarding using appropriate naming standard (CO Initial - Device Class - Person / Purpose)
   * Creates / updates (**Local**) RMMTech user, adding to (**Local**) Administrators group
   * Creates / updates (**Domain**) RMMTech user, adding to (**Local** and **Domain**) Administrators group, will prompt for whether device is on domain and will join device to domain with provided credentials (re-run this stage to create RMMTech after joining to domain)
   * Downloads and uses SVCperm.vbs script to grant Service Logon rights to RMMTech user, reminds technician to configure RMMTech administrative credentials in N-Central
   * Downloads and executes SNMPparam.vbs script to install and configure SNMP services, reminds technician to configure SNMP monitoring device settings and configure Customer SNMP profile
   * Downloads and executes installs for protection plan setup (Windows Agent, Windows Probe)
   * Downloads and executes installs for latest MSP Backup Client, MSP Backup Virtual Drive (can configure LSV and run LSVperm.vbs script, configure MSP Backup Archive schedule, run SVCperm.vbs script to configure Backup Service Controller service)
   * **(WIP) Downloads and executes installs for Protection Plan setup (AV Defender, MSP Backup Virtual Drive with custom Drive Letter)
   * Prompts reminders to enable specific monitors / service templates within N-Central (AV Defender, Patching, MSP Backup LSV, MSP Backup Archives, Windows Agent, Windows Probe, AV Update Server, Patch Cache Server).