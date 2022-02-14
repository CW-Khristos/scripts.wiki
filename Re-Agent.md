***
# **Re-Agent**
 - **[Re-Agent Project](https://github.com/CW-Khristos/CW_MSI/projects/1)**
 - **Current Validation : [Validated](https://github.com/CW-Khristos/CW_MSI/pull/20)**
 - **Current Branch : [master](https://github.com/CW-Khristos/CW_MSI/tree/master) (Validated)**
 - Designed to automate download and install of CW Windows Agent software
***
## **Script Details :**
  * **[Re-Agent - .EXE Method](https://github.com/CW-Khristos/CW_MSI/blob/master/exe_reagent.vbs)**
    * **Command :** `cscript.exe exe_reagent.vbs "[strCID]" "[strCNM]" "[strSRV]"`
    * **Arguments :** 3, Required 2, Optional 1
      * **"[strCID]" - REQUIRED** - Integer, N-Central Customer ID
      * **"[strCNM]" - REQUIRED** - Integer, N-Central Customer Name
      * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address

  * **[Re-Agent - Activation Key .EXE Method](https://github.com/CW-Khristos/CW_MSI/blob/master/exe_reagent_key.vbs)**
    * **Command :** `cscript.exe exe_reagent_key.vbs "[strKEY]" "[strSRV]"`
    * **Arguments :** 1, Required 2, Optional 1
      * **"[strKEY]" - REQUIRED** - String, N-Central Device Activation Key
      * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address

  * **[Re-Agent - .MSI Method](https://github.com/CW-Khristos/CW_MSI/blob/master/msi_reagent.vbs)**
    * **Command :** `cscript.exe msi_reagent.vbs "[strCID]" "[strCNM]" "[strSRV]"`
    * **Arguments :** 3, Required 2, Optional 1
      * **"[strCID]" - REQUIRED** - Integer, N-Central Customer ID
      * **"[strCNM]" - REQUIRED** - Integer, N-Central Customer Name
      * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address

  * **[Re-Agent - Activation Key .MSI Method](https://github.com/CW-Khristos/CW_MSI/blob/master/msi_reagent_key.vbs)**
    * **Command :** `cscript.exe msi_reagent_key.vbs "[strKEY]" "[strSRV]"`
    * **Arguments :** 2, Required 1, Optional 1
      * **"[strKEY]" - REQUIRED** - String, N-Central Device Activation Key
      * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address

  * **[Re-Agent Customer-Specific .EXE Method - DEPRECATED](https://github.com/CW-Khristos/CW_MSI/blob/master/reagent.vbs)**
    * **Command :** `cscript.exe reagent.vbs "[strCID]" "[strSRV]"`
    * **Arguments :** 2, Required 1, Optional 1
      * **"[strCID]" - REQUIRED** - Integer, N-Central Customer ID
      * **"[strSVR]" - OPTIONAL** - String, N-Central Server Address
      * **DEPRECATED - May work, but it may cause the device to receive a new activation key and so should only be used as a last resort**
***
## **Use :**
  * **Scheduled Task :**
    * Create new "**Scripting**" scheduled task in N-Central, give the task a meaningful name
    * Set RMMTech credentials, select desired version of "**Re-Agent**" for "**Repository Item**" field.
    * **REQUIRED** - Set "**Customer ID, Customer Name, Activation Key, and Server Address**" in Command Line Parameters field.
    * Select the devices to target for script execution, set an appropriate schedule ("**Now**" is default)
    * Make sure to adjust "**Execution Timeout**" to 1+ hours, the script will download and run NCentral Windows Agent EXE / MSI installer and re-configure Windows Agent if already installed.
    * Set notifications as desired and run the scheduled task. Will write output to "**C:\temp\REAGENT**".

  * **Command Prompt :**
    * Right-Click **reagent.vbs**, select "**Properties**"
    * Ensure script is not **blocked**;
      * If you see a button in the lower right labelled "**UnBlock**", click this button  to **unblock** the file.
    * Run **Command Prompt as Admin**
      * `cscript.exe [path_to_script]\reagent.vbs "[strCID]" "[strSVR]"`

  * **Automated Functions :**
    * Checks script version and downloads latest version, if needed
    * Downloads Customer Specific Windows Agent EXE install package
    * Runs Customer Specific Windows Agent EXE install package silently with passed arguments, with verbose logging
    * (OBSOLETE : EXE Installer does not allow for verbose logging) Windows Agent MSI Installer verbose install log will output to "**C:\temp\agent_install.txt**" on local device.