**Welcome to the CW Scripts Wiki!**

A brief overview of each script available can be found below, as well as link to each script's respective project and wiki (if one is currently in progress / available) : 

 - **Protection Plans** : 
   - (WIP) [All_AV_Removal](https://github.com/CW-Khristos/scripts/blob/dev/all_av_removal.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/18) - AV Product Cleaner. (USE AT OWN RISK)
   - (WIP) [AVD_Removal](https://github.com/CW-Khristos/scripts/blob/dev/avd_removal.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/17) - AV Defender Product Cleaner. (USE AT OWN RISK)
   - (WIP) [Auto_Plan](https://github.com/CW-Khristos/scripts/blob/dev/auto_plan.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/3), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/Auto_Plan) - Automation of protection plan setup options, not yet fully automated, integrates Re-Agent and Re-Probe, does not accept parameters.
   - AVD_Latest_Tool - Archive with NRC AV Defender Uninstall and "RunMe_AVD_Removal" script.
   - [powerCFG](https://github.com/CW-Khristos/scripts/blob/master/powerCFG.vbs) - Turn Hibernation On / Off and set High Perf Power Plan
   - [qSMART](https://github.com/CW-Khristos/scripts/blob/master/qsmart.vbs) - Query Drive SMART Attributes
   - [Re-Agent](https://github.com/CW-Khristos/CW_MSI/blob/master/reagent.vbs), [Project](https://github.com/CW-Khristos/CW_MSI/projects/1), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/Re-Agent) - Automates download and install of CW Windows Agent.
   - [Re-Probe](https://github.com/CW-Khristos/CW_MSI/blob/master/reprobe.vbs), [Project](https://github.com/CW-Khristos/CW_MSI/projects/2), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/Re-Probe) - Automates download and install of CW Windows Software Probe.
   - [RMM_Logo](https://github.com/CW-Khristos/scripts/blob/dev/rmm_logo.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/11), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/RMM_Logo) - Automates download and setup of CW RMMTech User Logo
   - [SNMPparam](https://github.com/CW-Khristos/scripts/blob/master/SNMPparam.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/5), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/SNMPparam) - Designed to configure / monitor SNMP configurations.
   - [SVCperm](https://github.com/CW-Khristos/scripts/blob/master/SVCperm.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/7), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/SVCperm) - Designed to configure Service Logon permissions for target user and optionally apply user logon credentials to target service.

 - **MSP Backups** : 
   - [LSVperm](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/LSVperm.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/10), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/LSVPerm) - Update MSP Backup service logon, restricts LSV permissions.
   - [MSP_Config](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/MSP_Config.vbs), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/MSP_Config) - Allows for backend modification of MSP Backup 'config.ini' configuration file.
   - [MSP_LSV](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/msp_lsv.vbs) - Uses the MSP Backup ClientTool.exe utility to export LSV settings.
   - [MSP_PostBackup](https://github.com/CW-Khristos/scripts/blob/dev/MSP%20Backups/msp_postbackup.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/14), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/Pre---Post-MSP-Backup-Scripts) - Designed to restart Databases and Services.
   - [MSP_PreBackup](https://github.com/CW-Khristos/scripts/blob/dev/MSP%20Backups/msp_prebackup.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/14), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/Pre---Post-MSP-Backup-Scripts) - Designed to stop Services and Databases to allow file copy to "Offline" directory. Utilizes RoboCopy to "mirror" source to destination exactly. MSP Backups exclude "Online" directory and include "Offline" directory.
   - [MSP_Rotate](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/MSP_Rotate.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/9), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/MSP_Rotate) - Archives and rotates MSP Backup Debug Log and LSV Destination storage.
   - [MSP_SSHeal](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/MSP_SSHeal.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/1) - Self-Healing script to automate recovery of MSP Backup System State backups.
   - [MSP_Sync](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/MSP_Sync.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/15) - Designed to automate full Files & Folders Restore utilizing MSP Backup ClientTool CMD Utility; planned for on-demand or recurring task execution
   - [MSP_Update](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/MSP_Update.vbs) - Forces device to download and install latest MSP Backup Manager Client.
   - [Set_MSPArchive](https://github.com/CW-Khristos/scripts/blob/master/MSP%20Backups/set_msparchive.vbs), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/Set_MSPArchive) - Configures MSP Backup Archive schedule via MSP Backup ClientTool.exe utility

 - **MISC** : 
   - [AcctClean](https://github.com/CW-Khristos/scripts/blob/dev/AcctClean.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/16), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/AcctClean) - Designed to automate identifying and removing all unnecessary local user accounts from a target device.
   - [CClutter](https://github.com/CW-Khristos/scripts/blob/master/CClutter.vbs), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/CClutter) - Clears disk space by removing typical temp files.
   - CSize - Calculate approx size of user "Documents" directory.
   - [Disk_Usage](https://github.com/CW-Khristos/scripts/blob/master/disk_usage.vbs), [Project](https://github.com/CW-Khristos/scripts/projects/13), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/Disk_Usage) - Designed to automate analysis and reporting of Disk Usage statistics using X.Robot CMD Utility.
   - DrvMap - Map specified Network Share, specified Drive Letter, uses credentials.
   - [FastNet](https://github.com/CW-Khristos/scripts/blob/master/fastnet.vbs), [KB / Wiki](https://github.com/CW-Khristos/scripts/wiki/FastNet) - Automate download and execution of Fast SpeedTest CMD Utility for remote speed tests with logging.
   - Percent_Rename - Renames files / folders containing "%".
   - [PingTest](https://github.com/CW-Khristos/scripts/blob/master/pingtest.vbs) - Ping Test with Logging and Tracert
   - Reboot_Check - Identify and reboot devices with required reboots.
   - Rotate_TRX - Rotates TRX backup sets for Jacobi-Lewis.
   - Rotate_SPX (Obsolete) - Rotates SPX backup sets for Greg's Uniform's.
   - Rotate_Sage - Rotates Sage / Peachtree backup sets for Absolute Walls.
   - RunMe_AVD_Removal - Semi-Auto AV Defender Uninstaller.
   - SysNFO - Collect system information for plan setup / auditing.
   - [TaskKill_Force](https://github.com/CW-Khristos/scripts/blob/dev/TaskKill_Force.vbs)
   - [VSS_Fix](https://github.com/CW-Khristos/scripts/blob/master/VSS_Fix.vbs) - Re-registers VSS components.
   - WMI_Disk - Collects WMI Disk data, used as detailed report triggered by self-healing
   - [WMI_FIX_NORESTART](https://github.com/CW-Khristos/scripts/blob/master/WMI_FIX_NORESTART.vbs)
   - [WMI_FIX_NORESTART](https://github.com/CW-Khristos/scripts/blob/master/WMI_FIX_RESTART.vbs)
