**[MSP_PreBackup.vbs](https://github.com/CW-Khristos/scripts/blob/dev/MSP%20Backups/msp_prebackup.vbs)** - Designed to stop Services and Databases to allow file copy to "Offline" directory. Utilizes RoboCopy to "mirror" source to destination exactly. MSP Backups exclude "Online" directory and include "Offline" directory.

**[MSP_PostBackup.vbs](https://github.com/CW-Khristos/scripts/blob/dev/MSP%20Backups/msp_postbackup.vbs)** - Designed to restart Databases and Services.
 - **[Pre / Post MSP Backup Scripts Project](https://github.com/CW-Khristos/scripts/projects/14)**
 - **Current Validation** : **[Not Validated](https://github.com/CW-Khristos/scripts/issues/52)**
 - **Current Branch** : **[dev](https://github.com/CW-Khristos/scripts/tree/dev/MSP%20Backups) (Validation Development)**
 - **Known Bugs** : 

   * 
 - **Arguments** : 

   * 

 - **Use** : From time to time it may be necessary to make use of "Pre / Post-Backups" scripts with MSP Backups to prevent service interruption / data corruption with certain software installation, typical these types of software make use of VSS components themselves or have an underlying database service which maintains a "lock" on the database files. In these instances, MSP Backups can either cause conflicts or actual corruption of the database files if an attempt to backup the files is made while they are actively in use by the software or while data is being written to the database.


 - **Attached Documentation** :
   * Pre-Backup - Pre-Backup Script Template, rename "pre-backup.cmd", copy and paste into MSP Dashboard
   * Post-Backup - Post-Backup Script Template, rename "post-backup.cmd", copy and paste into MSP Dashboard
   * JDC_MSP_PreBackup - JDC Pre-Backup Script, rename "jdc_msp_prebackup.vbs"
   * JDC_PreBackup_OutPut - Sample output of JDC's pre-backup script
   * JDC_MSP_PostBackup - JDC Post-Backup Script, rename "jdc_msp_postbackup.vbs"
   * JDC_PostBackup_OutPut - Sample output of JDC's post-backup script
   * RNDDS_MSP_PreBackup - RNDDS Pre-Backup Script, rename "rndds_msp_prebackup.vbs"
   * RNDDS_PreBackup_OutPut - Sample output of RNDDS's pre-backup script
   * RNDDS_MSP_PostBackup - RNDDS Post-Backup Script, rename "rndds_msp_postbackup.vbs"
   * RNDSS_PostBackup_OutPut - Sample output of RNDDS's post-backup script

 - **Typical symptoms include** :
   * **Loss of software services** - This can include users being logged out of application to a complete loss of application functionality
Inability to access file dependencies - This is usually reported by the affected software and usually occurs during backup times, MSP Backups can sometimes prevent the software processes from accessing / writing to files on which the software is dependent.
   * **Data corruption** - This usually occurs with other "VSS Aware" software, typically the software has a built-in VSS component which provides data "backup" functionality with the software. Politely explain that this feature does not protect the data outside of the "scope" of the server (meaning if the data on the server is lost for any reason, these backups could be lost as well). As MSP Backups provide remote backup capability, this is more important to data and backup integrity and availability failsafe methods.

 - **Customers with Pre / Post-Backup Scripts** : DO NOT restart the backup controller service / backups or change exclusions (files or folders to be / not be backed up) or other backup settings without first obtaining approval. Running a backup (or restarting the backup service) will cause the scripted backups to halt customer services!
   * **Robert Nyberg DDS - RNDDS-SRV-ADSRV** - [T20170806.0050](https://ww3.autotask.net/Mvc/ServiceDesk/TicketDetail.mvc?workspace=False&ids%5B0%5D=43015&ticketId=43015), [T20190116.0105](https://ww3.autotask.net/Autotask/AutotaskExtend/ExecuteCommand.aspx?Code=OpenTicketDetail&TicketID=174741)
   * **Johnson Drug - JDCSrv**
   * **Signature Smiles - SS-SV-Midserver1**
   * **Signature Smiles - SS-SV-DC01**

 - **Configuring Pre / Post-Backup Scripts** :
   * Functional script "templates" have been created and are in production on 2 of our customers' servers. Script templates are attached, scripts will need to be modified to be appropriate to the customer's specific needs and then uploaded to the MSP MaxBackup dashboard on the local device running MSP Backups. Once uploaded, set backups to make use of pre / post-backup script as needed.

   * **Special Note** : Pre / Post-Backup Scripts are run for EACH backup source and should be configured to be run ONLY for the "Files & Folders" backup source. This must be done in the backup scheduling (create a new "custom" backup profile for the MSP Backup device), then create a separate schedule to provide backups for the remaining backup sources.

 - **Possible Errors** : 
   * Unable to create process (impersonated): A required privilege is not held by the client - Caused by Windows Local and Group Policy, the account used for authentication by the scripts will need the following privileges to allow the MSP Backup software to execute scripts on a device or the network. Both can be assigned via the Local Security Policy or Group Policy Management consoles, see [Microsoft Technet : Required Privilege Not Held](https://social.technet.microsoft.com/forums/azure/en-US/22a72821-9b2c-4301-a366-4861f024eca5/a-required-privilege-is-not-held-by-the-client) :
   * **SE_INCREASE_QUOTA_NAME** - "Adjust memory quotas for a process"
   * **SE_ASSIGNPRIMARYTOKEN_NAME** - "Replace a process level token"

 - **Related Articles** :
   * [MSP Backup Manager Setup SOP](https://ww3.autotask.net/autotask/Knowledgebase/knowledgebase_view.aspx?isPopUp=1&objectID=4)