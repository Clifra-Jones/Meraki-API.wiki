# Welcome to the Meraki-API wiki!

## Command Reference

Commands:

**Set-MerakiAPI**

* **Description**: Save configuration information in the user profile.
* **Parameters**:
* * **APIKey**: Meraki API Key 
* * **OrgID**: Organizational ID


**Get-MerakiOrganizations**

* **Description**: Retrieve the Organization information the user has access to.

* **Parameters**:

* * **APIKey**: Meraki API Key

  
**Get-MerakiNetworks**
* **Description**: Retrieve All networks in the Organization

**Get-MerakiNetwork**

* **Description**: Retrieve a specific network
* **Parameters**:
* * **NetworkID**: The ID of the network to retrieve
 

**Get-MerakiNetworkDevices**

* **Description**: Retrieve all devices in a network.
* **Parameters**:
* * **id**: Network ID
* * * Accepts Pipeline input

Examples:
Get devices in a specific network
>Get-MerakiNetworkDevices -id N-XXXXXXXXXXXXXXX

Get-Devices using the pipeline
>Get-MerakiNetworks | Get-MerakiDevices

**Get-MerakiNetworkDevice**
* Description: Get a specific Device.
* Parameters: 
*  * DeviceID: The device ID to retrieve
  
**Get-MerakiOrganizationDevices**
* **Description**: Get all devices in an organization

**Get-MerakiNetworkDeviceUplink**
* **Description**: Get uplink configuration for device
* **Parameters**:
* * networkId: Network ID
* * * Accepts value from pipeline
* * * serial: Serial number of the device



**Get-MerakiNetworkVLANS**
* Description: Get all VLANS in a Meraki Network
* Parameters:
* *  id: The network ID 
* * * Accepts Pipeline entry
* * NoProgress: Switch to no display progress bar.

Examples: 
Get VLANS in a network
>Get-MerakiNetworkVLANS -id N-XXXXXXXXXXXXXXX

Get VLANS in a Network using the pipeline
>Get-MerakiNetwork -NetworkID N-XXXXXXXXXXXXX | Get-MerakiNetworkVLANS 

Get VLANS from Multiple Networks without the progress bar
>Get-MerakiNetworks | Get-MerakiNetworkVLANS -NoProgress

**Get-MerakiNetworkVLAN**
* Description: Get a specific VLAN
* Parameters:
* *   NetworkID: Network ID
* *   id: VLAN ID

**Get-MerakiDeviceSwitchSettings**
* Description: Get switch settings for a network
* Parameters:
* * id: Network ID
* * * Accepts Pipeline input

**Get-MerakiDeviceSwitchPorts**
* Description: Get Switch port settings for a device
* Parameters:
* *   serial: Serial Number of the device

**Get-MerakiSSIDs**
* Description: Get SSID associated with a network
* Parameters:
* * id: Network ID
* * * Accepts pipeline input

**Get-MerakiNetworkContentFilteringRules**
* Description: Get content filtering rules for a network
* Parameters: 
* *   id: Network ID
* * *  Accepts Pipeline input
      
**Update-MerakiNetworkContentFiltering**
* Description: Update the networks content filtering rules
* Parameters:
* *   id: Network ID
* * * Accepts Pipeline input
* *   allowedURLPatterns: String array of URL patterns
* *   blockedURLPatterns: String array od URL patterns
* *   blockedURLCategories: String Array of URL Categories
* *   urlCategoryListSize: Either 'topSites' or 'fullList'
  


  
