A "Test Case" is a set of actions executed to verify the functionality of a particular feature or of a software application. The test case includes specific variables or conditions, which can be used to compare expected and actual results to determine whether Stereum is functioning as per the requirements of the user. 

The written out tests scenarios are designed to be extensive and therefore might seem overwhelming - just be aware that it is likely that you are able to do multiple at the same time! The scenarios are created & categorized according to their application pages. The simplest way to test, is just to first look through the list to get a feel how it is build up and organised (f.e. staking related stuff is more likely to be in similar numerical positions in all applicable categories - Testnet Staking usually on the 1# position).  


## 1. LANGUAGE SELECTION

Test Case # | Test Case Name | Test Case Description | Test Steps | Expected Result | Actual Result | Pass/Fail#
-- | -- | -- | -- | -- | -- | --
LS-01 | Language Selection| Check response on selecting a language | 1) Delete the Config | -- | -- | --



## 2. LOGIN 

Test Case # | Test Case Name | Test Case Description | Test Steps | Expected Result | Actual Result | Pass/Fail
-- | -- | -- | -- | -- | -- | --
L-01 | Valid Login | Check response on entering valid IP, Username & Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path <br> 4) Click Login | The user successfully logs into their server, landing on the installation option page |   |  
L-02 | Invalid Login | Check response on entering invalid IP, Username or Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path 4) Click Login | Stereum throws an error message, prompting the user to try again |   |  
L-03 | Empty Login| Check response on login with empty login details. | 1) Click Login | Stereum throws an error message, prompting the user to try again |   |  
L-04 | Valid Login into Existing Node | PRIOR NODE INSTALLED:  Check response on entering valid IP, Username & Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / define SSH Key path <br>  4) Click Login | The user successfully logs into their server and prior installed Node, landing at the "Node page" |   |  
L-05 | Invalid Login into Existing Node | PRIOR NODE INSTALLED:  Check response on entering invalid password / SSH Key | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path <br>  4) Click Login | Stereum launcher throws an error message prompting the user to try again. |   |  
L-06 | SSH Key Login | Check response on using a valid IP, Username and SSH Key | 1) Set up SSH Key connection for server <br> 2) Press the SSH Key slider to change login mode from password based to SSH based <br> 3) Click the Key Location textbox and select your SSH key's path <br> 4) Click Login |  The user successfully logs into their server, landing on the installation option page |   |  
L-07 | Invalid SSH Key Login |Check response on using an invalid SSH Key | 1) Press the SSH Key slider to change login mode from password-based to SSH-based <br> 2) Click the Key Location textbox and select an invalid SSH key's path <br> 3) Click Login | Stereum launcher throws an error message prompting the user to try again. |   |  
L-08 | Save Valid Server Connection |Check response on saving a valid server connection (Servername, IP & Username) | 1) Define server name <br> 2) Enter IP <br>3) Enter username <br> 4) Click the "+" button | Stereum saves the user input and displays the saved server connection when selected by the user. |   |  
L-09 | Save Invalid Server Connection | Check response on saving an invalid server connection  (Servername, IP & Username) | 1) Define server name <br> 2) Enter IP <br>3) Enter username  <br> 4) Click the "+" button | Stereum saves the user input and displays the saved server connection when selected by the user. |   |  
L-10 | Save Empty Server Connection | Check response on saving an empty server connection into the launcher (Servername, IP & Username) | 1) Define server name <br>2) Enter IP <br>3) Enter username <br> 4) Click the "+" button | Stereum saves the user input and displays the saved server connection when selected by the user. |   |  
L-11 | Delete Server Connection | Check response on deleting a saved server connection | 1) Select a saved server connection from the drop down menu <br> 2) Press the delete/trash icon on the server page | Stereum deletes the saved server connection from the drop down menu |   |  
<br>
<br>

## 2. WELCOME PAGE (Installation Options)

Test Case # |Test Case Name | Test Case Description | Test Steps | Expected Result | Actual Result | Pass / Fail
-- | -- | -- | -- | -- | -- | --
WP-01 | OS Support Check with Supported OS|  Check response of the "Operating System" UI element on login into Stereum on a supported OS | 1) Prepare a fresh server with one of the supported OS <br>2) Log into server with Stereum <br>3) Check "Operating System" UI element | The "Operating System" UI element should show the name of the operating system as well as give positive feedback (green – thumbs up) |   |  
WP-02 | OS Support Check with Non-Supported OS | Check response of the "Operating System" UI element on login into Stereum on a non-supported OS | 1) Prepare a fresh server with one of the supported OS <br>2) Log into server with Stereum <br>3) Check "Operating System" UI element | The "Operating System" UI element should give the user feedback (red – thumbs down)  to show them that their OS choice is not supported|   |  
<br>
<br>

## 

Test Case # | Test Case Name | Test Case Description | Test Steps | Expected Result | Actual Result | Pass / Fail
-- | -- | -- | -- | -- | -- | --
PS-01 | Welcome Page - Testnet & Staking Pre-Set Selection | Check response of choosing the - "Staking" pre-set for Testnet | 1) Prepare a fresh server <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the One Click Installer Option as installation option. <br>5) Choose Testnet as Network & the Staking pre-set option  <br>6) Check plugin list | The item listed after choosing the staking pre-set should consist of Execution Client, Consensus Client & Validator Client, as well as Grafana and Prometheus. The network displayed as chosen should be testnet |   |  
PS-02 | Welcome Page - Mainnet & Staking Pre-Set Selection | Check response of choosing the - "Staking" pre-set for Mainnet | 1) Prepare a fresh server <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the One Click Installer Option as installation option. <br>5) Choose Mainnet as Network & the Staking pre-set option  <br>6) Check plugin list | The item listed after choosing the staking pre-set should consist of Execution Client, Consensus Client & Validator Client, as well as Grafana and Prometheus. The network displayed as chosen should be mainnet |   |  
PS-03 | Welcome Page - Testnet & SSV Network Pre-Set Selection |  Check response of choosing the - "SSV Network" pre-set for Testnet | 1) Prepare a fresh server <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the One Click Installer Option as installation option. <br>5) Choose mainnet as Network & the Staking pre-set option  <br>6) Check plugin list | The item listed after choosing the staking pre-set should consist of Execution Client, Consensus Client & SSV Network (as Validator Client), as well as Grafana and Prometheus The network displayed as chosen should be testnet. |   |

<br>

## WELCOME PAGE - ONE CLICK INSTALLATION

Test Case # | Test Case Name | Test Case Description | Test Steps | Expected Result | Actual Result | Pass / Fail
-- | -- | -- | -- | -- | -- | --
OCI - 01 | Welcome Page - Supported OS - Testnet & Staking One Click Installation | Check response on setting up an Ethereum node on an Ubuntu server with the One Click Installation option – Network: Testnet – Staking pre-set | 1) Prepare a server with a supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the One Click Installer Option as installation option on the Welcome Page <br>5) Choose Testnet as Network & the Staking pre-set option  <br>6) Check the Task Manager (bottom left) | One Click Installer option chosen plugins defined for the staking pre-set & testnet usage are installed on the server & started, as well as the chosen options displayed in the UI |   | 
OCI - 02 | Welcome Page - Non-Supported OS - Testnet & Staking One Click Installation | Check response on setting up an Ethereum node on a server with a non-supported OS with the One Click Installation option  – Network: Testnet – Staking pre-set | 1) Prepare a fresh server with a non-supported OS <br>2) Open Stereum <br>3) Log into your server <br>4) Choose the One Click Installer Option as installation option on the Welcome Page <br>5) Choose Testnet & Staking pre-set option  <br>6) Check the Task Manager (bottom left) | The node will not successfully be set up, the node will not be functional and some sort of error will occur during the installation. |   |  
OCI – 03 | Welcome Page - Supported OS - Mainnet & Staking One Click Installation | Check response on setting up an Ethereum node on an Ubuntu server with the One Click Installation option – Network: Mainnet -Staking pre-set | 1) Prepare a fresh server with a supported OS  <br>2) Open Stereum  <br>3) Log into your server <br>4) Choose the One Click Installer Option as installation option on the Welcome Page <br>5) Choose Mainnet as Network & the Staking pre-set option  <br>6) Check the Task Manager (bottom left) | One Click Installer option chosen plugins defined for the staking pre-set & mainnet usage are installed on the server & started, as well as the chosen options displayed in the UI. |   |  
OCI – 04 | Welcome Page - Non-Supported OS - Mainnet & Staking One Click Installation | Check response on setting up an Ethereum node on an non-supported OS with the One Click Installation option – Network: Mainnet -Staking pre-set | 1) Prepare a fresh server with a non-supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the One Click Installer Option as installation option on the Welcome Page <br>5) Choose Mainnet as Network & the Staking pre-set option  <br>6) Check the Task Manager (bottom left) | The node will not successfully be set up, the node will not be functional and some sort of error will occur during the installation. |   |  
OCI – 05 | Welcome Page - Supported OS - Testnet & SSV One Click Installation | Check response on setting up a SSV network operator node  on an Ubuntu server with the One Click Installation option – Network: Testnet - SSV pre-set | 1) Prepare a fresh server with a supported OS  <br>2) Open Stereum  <br>3) Log into your server <br>4) Choose the One Click Installer Option as installation option on the Welcome Page <br>5) Choose Mainnet as Network & the Staking pre-set option  <br>6) Check the Task Manager (bottom left) <br>7) Open up the appearing SSV Registration Module on the top <br>8) Copy and save your generated operator key <br>9) Register your operator key on the following website: https://app.prater.ssv.network/ and join as a node operator | One Click Installer option chosen plugins defined for the SSV Network pre-set & testnet usage are installed on the server & started, as well as the chosen options displayed in the UI |   |  
OCI – 06 | Welcome Page - Non-Supported OS - Testnet & SSV One Click Installation | Check response on setting up a SSV network operator node on a server with a non-supported OS with the One Click Installation option – Network: Testnet - SSV pre-set | 1) Prepare a fresh server with a non-supported OS  <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the One Click Installer Option as installation option on the Welcome Page <br>5) Choose Mainnet as Network & the Staking pre-set option  <br>6) Check the Task Manager (bottom left) <br>7) Open up the appearing SSV Registration Module on the top <br>8) Copy and save your generated operator key <br>9) Register your operator key on the following website: https://app.prater.ssv.network/ and join as a node operator| The node will not successfully be set up, the node will not be functional and some sort of error will occur during the installation. |   |  


## NODE PAGE

Test Case # | Test Case Name | Test Case Description | Test Steps | Expected Result | Actual Result | Pass / Fail
-- | -- | -- | -- | -- | -- | --
CP - 01| RPC Endpoint Connection | 1.) Go to the Control Page, by clicking on "CONTROL" <br> 2.) Click on "OFF" <br> 3.) Click on the execution client of the URL you want to copy <br> 4.) A message should pop up that you copied the URL <br> 5.) Check if the URL is working | Copy a functional RPC URL 
CP - 02 | Data API Connection |  | |

## EDIT NODE PAGE
Test Case # | Test Case Name | Test Case Description | Test Steps | Expected Result | Actual Result | Pass / Fail
-- | -- | -- | -- | -- | -- | --
| | | | | 



## EDIT NODE PAGE - PRE-SET SELECTION

## EDIT NODE PAGE - CUSTOM INSTALLATION

Test Case # | Test Case Name | Test Case Description | Test Steps | Expected Result | Actual Result | Pass / Fail
-- | -- | -- | -- | -- | -- | --
CI - 01 | Custom Installation – Supported Server OS – Testnet & Staking | Check response of node installation on a server with a supported OS using the CUSTOM INSTALLATION OPTION using a selection of network & plug-ins limited by the Network: Testnet - "STAKING"  preset | 1) Prepare a server with a supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the Custom Installation as installation option. <br>5) Change the network to testnet <br>6) Open up the app selection bar on the right side.  <br>7) Drag 1x execution client into the center of the Edit Node Page <br>8) Drag 1x consensus client into the center of the Edit Node Page <br>9) Drag 1x validator client into the center of the Edit Node Page <br>10) Drag Prometheus and Grafana into the center of the Edit Node Page <br>11) Adapt or modify the plug-ins to connect them.  <br>12) Confirm your Selection | The confirmation starts a task in the task manager. After its completion, the UI shows the selected plug-ins, the node is syncing, their components connected and the node can be used for staking on the Ethereum testnet. |   |  
CI - 02 | Custom Installation – Non – Supported Server OS – Testnet & Staking | Check response of node installation on a server with a non-supported OS using the CUSTOM INSTALLATION OPTION using a selection of network & plug-ins limited by the Network: Testnet - "STAKING"  preset | 1) Prepare a server with a non-supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the Custom Installation as installation option. <br>5) Change the network to testnet <br>6) Open up the app selection bar on the right side.  <br>7) Drag 1x execution client into the center of the Edit Node Page <br>8) Drag 1x consensus client into the center of the Edit Node Page <br>9) Drag 1x validator client into the center of the Edit Node Page <br>10) Drag Prometheus and Grafana into the center of the Edit Node Page <br>11) Adapt or modify the plug-ins to connect them.  <br>12) Confirm your Selection | The node will not successfully be set up, the node will not be functional and some sort of error will occur during the installation. |   |  
CI - 03 | Custom Installation – Supported Server OS – Mainnet & Staking | Check response of node installation on a server with a supported OS using the CUSTOM INSTALLATION OPTION using a selection of network & plug-ins limited by the Network: Mainnet - "STAKING"  preset | 1) Prepare a server with a supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the Custom Installation as installation option. <br>5) Change the network to mainnet <br>6) Open up the app selection bar on the right side.  <br>7) Drag 1x execution client into the center of the Edit Node Page <br>8) Drag 1x consensus client into the center of the Edit Node Page <br>9) Drag 1x validator client into the center of the Edit Node Page <br>10) Drag Prometheus and Grafana into the center of the Edit Node Page <br>11) Adapt or modify the plug-ins to connect them.  <br>12) Confirm your Selection | The confirmation starts a task in the task manager. After its completion, the UI shows the selected plug-ins, the node is syncing, their components connected and the node can be used for staking on the Ethereum mainnet. |   |  
CI - 04 | Custom Installation – Non-Supported Server OS – Mainnet & Staking | Check response of node installation on a server with a non-supported OS using the CUSTOM INSTALLATION OPTION using a selection of network & plug-ins limited by the Network: Mainnet - "STAKING"  preset | 1) Prepare a server with a non-supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the Custom Installation as installation option. <br>5) Change the network to testnet <br>6) Open up the app selection bar on the right side.  <br>7) Drag 1x execution client into the center of the Edit Node Page <br>8) Drag 1x consensus client into the center of the Edit Node Page <br>9) Drag 1x validator client into the center of the Edit Node Page <br>10) Drag Prometheus and Grafana into the center of the Edit Node Page <br>11) Adapt or modify the plug-ins to connect them.  <br>12) Confirm your Selection | The node will not successfully be set up, the node will not be functional and some sort of error will occur during the installation. |   |  
CI - 05 | Custom Installation – Supported Server OS – Testnet & SSV Network | Check response of node installation on a server with a supported OS using the CUSTOM INSTALLATION OPTION using a selection of network & plug-ins limited by the Network: Testnet - "SSV Network"  preset | 1) Prepare a server with a supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the Custom Installation as installation option. <br>5) Change the network to testnet <br>6) Open up the app selection bar on the right side.  <br>7) Drag 1x execution client into the center of the Edit Node Page <br>8) Drag 1x consensus client into the center of the Edit Node Page <br>9) Drag 1x the SSV Network client into the center of the Edit Node Page <br>10) Drag Prometheus and Grafana into the center of the Edit Node Page <br>11) Adapt or modify the plug-ins to connect them.  <br>12) Confirm your Selection | The confirmation starts a task in the task manager. After its completion, the UI shows the selected plug-ins, the node is syncing , their components connected and the node can be used to act as a node operator in the SSV network on the Ethereum testnet. |   |  
CI - 06 | Custom Installation – Non-Supported Server OS – Testnet & SSV Network | Check response of node installation on a server with a non-supported OS using the CUSTOM INSTALLATION OPTION using a selection of network & plug-ins limited by the Network: Testnet - "SSV Network"  preset | 1) Prepare a server with a non-supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the Custom Installation as installation option. <br>5) Change the network to testnet <br>6) Open up the app selection bar on the right side.  <br>7) Drag 1x execution client into the center of the Edit Node Page <br>8) Drag 1x consensus client into the center of the Edit Node Page <br>9) Drag 1x the SSV Network client into the center of the Edit Node Page <br>10) Drag Prometheus and Grafana into the center of the Edit Node Page <br>11) Adapt or modify the plug-ins to connect them.  <br>12) Confirm your Selection | The node will not successfully be set up, the node will not be functional and some sort of error will occur during the installation. |   |  

## CONTROL PAGE

## STAKING PAGE

## STEREUM SETTINGS

Test Case # | Test Case Name | Test Case Description | Test Steps | Expected Result | Actual Result | Pass / Fail
-- | -- | -- | -- | -- | -- | --
SET - 01 | Language Change | Change the language that Stereum is in |1.) Click on the settings icon in the right top corner <br> 2.) Click on the language you are currently using <br> 3.) Click on the language you want to change to | Stereum is changed to the language you selected | 
SET - 02 | Credit Page - Contributor Correctly Displayed | 1.) Click on the settings icon in the right top corner <br> 2.) Locate Credits & click on "OPEN" <br> 3.) Make sure "DEVELOPERS" is selected as category on the top <br> | The GitHub Contributors having completed a PR are shown
SET - 03 | Credit Page - Contributor Correctly Displayed | 1.) Click on the settings icon in the right top corner <br> 2.) Locate Credits & click on "OPEN" <br> 3.) Change the category to "TESTERS" <br> | The GitHub Contributors who have completed an Issue are shown 
SET - 04 | Credit Page - Financial Contribution | 1.) Click on the settings icon in the right top corner <br> 2.) Locate Credits & click on "OPEN" <br> 3.) Click the "Financial Contributors" button 4.) Select any timeframe <br> 4.) | The financial contributors ETH addresses are shown, who have donated to our Gitcoin Grant during the selected TIMEFRAME
SET - 05 | Auto Updates | 1.) Click on the settings icon in the right top corner <br> 2.) Locate Stereum Auto Update & select "AUTO" in the drop down menu 3.) Wait for an Stereum / Service Update to be available | The Stereum Node / Service Update is applied unattended without any further input necessary































