The written out tests scenarios are designed to be extensive and therefore might seem overwhelming - just be aware that it is likely that you are able to do multiple at the same time! The scenarios are created & categorized according to their application pages. 

The simplest way to test, is just to first look through the list to get a feel how it is build up and organised!


# 1. Language Selection 

<br>

| Test Case # | Test Case Name | Test Case Description | Pre-Conditions | Test Steps | Expected Result |
|-------------|----------------|----------------------|---------------|------------|-----------------|
| LS-01 | Language Selection | Check response on selecting a language | Delete Stereums "config.json" | 1) Open Stereum <br> 2) Select a Language | Language should be selected & applied |
| LS-02 | Language Selection | Check language selection with non-existent language | Stereum opened | 1) Open Stereum <br> 2) Select non-existent language | Error message should be displayed |
| LS-03 | Language Selection | Check language selection persistence | Language set | 1) Close and reopen Stereum | Language should be persisted |

<br>
<br>

# 2. Login Page

### Login with Password
| Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result |
| --- | --- | --- | --- | --- | --- |
| L-01 | Login (Valid) | Check response on entering valid IP, Username & Password | --- | 1) Enter IP <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | The user successfully logs into their server, landing on the Welcome/Installation Option page |
| L-02 | Login (Valid) into Existing Node | PRIOR NODE INSTALLED: Check response on entering valid IP, Username & Password | Prior Node Installed | 1) Enter IP <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | The user successfully logs into their server and prior installed Node, landing at the "Node page" |
| L-03 | Login (Invalid) | Check response on entering invalid IP, Username or Password | --- | 1) Enter IP <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | Stereum throws an error message, prompting the user to try again |
| L-04 | Login (Empty) | Check response on login with empty login details | --- | 1) Click Login | Stereum throws an error message, prompting the user to try again |

<br>
<br>

### Ports
| Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result |
| --- | --- | --- | --- | --- | --- |
| L-PORT-01 | Default Port | Check response on login into a Stereum Node using the default port (22) | --- | 1) Enter IP & leave port empty <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | Stereum throws an error message, prompting the user to try again |
| L-PORT-02 | Non Default Port | Check response on login into a Stereum Node using a non-default port | Stereum set up utilizing different port | 1) Enter IP & leave port empty <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | Stereum throws an error message, prompting the user to try again |

<br>
<br>

### SSH Login 

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
--- | --- | --- | --- | --- | --
| L-SSH-01   | SSH Key Login (valid) | Check response on logging in using a valid SSH Key  | --- | 1) Set up SSH Key connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Click Login | The user successfully logs into their server, landing on the Welcome/Installation Option page    | 
| L-SSH-02    | SSH Key Login (valid) into Existing Node | Check response on logging into an existing Node using a valid SSH Key | Prior Node Installed | 1) Set up SSH Key connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Click Login | The user successfully logs into their server and prior installed Node, landing at the "Node page" |
| L-SSH-03   | SSH Key Login (Invalid) | Check response on logging in using an invalid SSH Key | --- | 1) Press the SSH Key slider to change login mode from password-based to SSH-based<br>2) Click the Key Location textbox and select an invalid SSH key's path<br>3) Click Login | Stereum launcher throws an error message prompting the user to try again. |
| L-SSH-04   | SSH Key Login (Empty) | Check response on logging in with no SSH Key selected | ---  | 1) Press the SSH Key slider to change login mode from password-based to SSH-based<br>2) Leave Key Location textbox empty<br>3) Click Login | Stereum launcher throws an error message prompting the user to try again.                                        |

<br>
<br>

### SSH Login with Password

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
--- | --- | --- | --- | --- | --
| L-SSH+PW-01 | SSH Key Login with Password (valid)  | --- | 1) Set up SSH Key with Password/Passphrase connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Put the valid password for the SSH Key<br>5) Click Login | The user successfully logs into their server, landing on the Welcome/Installation Option page  |
| L-SSH+PW-02 | SSH Key Login with Password (valid) into Existing Node     | Prior Node Installed    | 1) Set up SSH Key with Password/Passphrase connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Put the valid password for the SSH Key<br>5) Click Login | The user successfully logs into their server and prior installed Node, landing at the "Node page"  |
| L-SSH+PW-03 | SSH Key Login with Password (Invalid) | --- | 1) Set up SSH Key with Password/Passphrase connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Put the invalid password for the SSH Key<br>5) Click Login | Stereum launcher throws an error message prompting the user to try again.                                          |
| L-SSH+PW-04 | SSH Key Login with Password (Empty)  | --- | 1) Set up SSH Key with Password/Passphrase connection for server<br>2) Press the SSH Key slider to change login mode from password

<br>
<br>

### Miscellaneous

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
--- | --- | --- | --- | --- | ---
L-MISC-01 | Save Server Connection | Check response on saving a valid server connection (Servername, IP & Username) | --- | 1) Define server name. 2) Enter IP. 3) Enter username. 4) Click the "+" button. | Stereum saves the user input and displays the saved server connection when selected by the user.
L-MISC-02 | Delete Server Connection | Check response on deleting a saved server connection | --- | 1) Select a saved server connection from the drop down menu. 2) Press the delete/trash icon on the server page. | Stereum deletes the saved server connection from the drop down menu.

<br>
<br>

# 3. Installation Options 

<br>

### Welcome Page - OS Check

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
WP-01 | OS Support Check with Supported OS | Check response of the "Operating System" UI element on login into Stereum on a supported OS | Using SUPPORTED OS | 1) Prepare a fresh server with one of the supported OS<br>2) Log into server with Stereum<br>3) Check "Operating System" UI element | The "Operating System" UI element should show the name of the operating system as well as give positive feedback (green – thumbs up)
WP-02 | OS Support Check with Non-Supported OS | Check response of the "Operating System" UI element on login into Stereum on a non-supported OS | Using NON-SUPPORTED OS | 1) Prepare a fresh server with one of the supported OS<br>2) Log into server with Stereum<br>3) Check "Operating System" UI element | The "Operating System" UI element should give the user feedback (red – thumbs down) to show them that their OS choice is not supported

<br>
<br>

## One Click Installation

<br>

### General

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
OCI-01 | Change Execution Client | Check response on changing the Execution Client in the One Click Installation U.I. | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose One Click Installation as installation option<br>5) Choose any preset<br>6) Click Execution Client in the list & select an alternative<br>7) Complete the Installation | The alternatively selected Execution client is displayed in the UI & installed on the server.
OCI-02 | Change Consensus Client | Check response on changing the Consensus Client in the One Click Installation U.I. | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose One Click Installation as installation option<br>5) Choose any preset<br>6) Click Execution Client in the list & select an alternative<br>7) Complete the Installation | The alternatively selected Consensus Client is displayed in the UI & installed on the server.
OCI-03 | Change Validator Client | Check response on changing the Validator Client in the One Click Installation U.I. | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose One Click Installation as installation option<br>5) Choose the staking preset<br>6) Click Validator Client in the list & select an alternative<br>7) Complete the Installation | The alternatively selected Validator Client is displayed in the UI & installed on the server.
OCI-04 | Change Datapath (Valid) | Check response on changing defined datapath to an alternative datapath that is known to be valid | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose One Click Installation as installation option<br>5) Define a valid datapath for the One Click Installation<br>6) Complete the installation | The components of the preset selected are installed under the defined datapath.
OCI-05 | Change Datapath (Invalid) | Check response on changing defined datapath to an alternative datapath that is known to be invalid | A fresh server is prepared | 1. Open Stereum. <br>2. Log into your server. <br>3. Choose One Click Installation as the installation option. <br>4. Define an invalid datapath for the One Click Installation.<br> 5. Complete the installation. | The components of the preset selected can't be installed under the defined invalid datapath. The installation throws an error in the task manager.
OCI-06 | Change Datapath (Empty) | Check response on changing the defined datapath to an empty datapath | A fresh server is prepared | 1. Open Stereum. <br>2. Log into your server. <br>3. Choose One Click Installation as the installation option.<br> 4. Leave datapath for the One Click Installation empty. <br>5. Complete the installation. | The components of the preset selected are installed under the default datapath.
OCI-07 | Checkpoint Sync (Valid) | Check response on using Checkpoint Sync to sync a newly installed Node with a valid checkpoint | A fresh server is prepared | 1. Open Stereum. <br>2. Log into your server. <br>3. Choose One Click Installation as the installation option.<br> 4. Define a valid Checkpoint in the One Click Installation Sync Modal. <br>5. Complete the installation. | The services listed by the UI & defined by the used preset are installed, the Consensus Client used Checkpoint Sync and is already in sync after starting up.
OCI-08 | Checkpoint Sync with Invalid Checkpoint | Check response on using Checkpoint Sync to sync a newly installed Node with an invalid checkpoint | A fresh server is prepared | 1. Open Stereum. <br> 2. Log into your server. <br> 3. Choose One Click Installation as the installation option. <br>4. Define an invalid Checkpoint in the One Click Installation Sync Modal.<br> 5. Complete the installation. | The services listed by the UI & defined by the used preset are installed, the Consensus Client used Checkpoint Sync and couldn't sync after starting up.
OCI-09 | Checkpoint Sync with Empty Checkpoint | Check response on using Checkpoint Sync to sync a newly installed Node without defining a checkpoint | A fresh server is prepared | 1. Open Stereum. <br> 2. Log into your server. <br> 3. Choose One Click Installation as the installation option. <br> 4. Leave Checkpoint in the One Click Installation Sync Modal empty. <br> 5. Complete the installation. | The services listed by the UI & defined by the used preset are installed, the Consensus Client used Checkpoint Sync and couldn't sync after starting up.

<br>

### Ethereum Mainnet

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
OCI-ETH-01 | Staking - PreSet | Check response of choosing the "Staking" pre-set for Ethereum Mainnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Mainnet as Network & the Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "Staking" preset are installed, restarted & the node clients start syncing on Ethereum Mainnet.
OCI-ETH-02 | MEV Boost Staking - PreSet | Check response of choosing the "MEV Boosted Staking" pre-set for Ethereum Mainnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Mainnet as Network & the MEV Boosted Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "MEV Boosted Staking" preset are installed, restarted & the node clients start syncing on Ethereum Mainnet.
OCI-ETH-03 | SSV Network - PreSet | Check response of choosing the "SSV Network" pre-set for Ethereum Mainnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Mainnet as Network & SSV Network pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "SSV Network" preset are installed, restarted & the node clients start syncing on Ethereum Mainnet.

<br>

### Goerli Testnet

<br>

Test Case # | Test Case Name | Test Case Description | Pre-Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
OCI-goETH-01 | Staking - PreSet - Installation | Check response of choosing the "Staking" pre-set for Goerli Testnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Testnet as Network & the Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "Staking" preset are installed, restarted & the node clients start syncing on Goerli testnet.
OCI-goETH-02 | MEV Boost Staking - PreSet | Check response of choosing the "MEV Boosted Staking" pre-set for Goerli Testnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Testnet as Network & the MEV Boosted Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "MEV Boosted Staking" preset are installed, restarted & the node clients start syncing on Goerli testnet.
OCI-goETH-03 | SSV Network - PreSet | Check response of choosing the "SSV Network" pre-set for Goerli Testnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Testnet as Network & SSV Network pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "SSV Network" preset are installed, restarted & the node clients start syncing on Goerli testnet.


<br>

### Sepolia Testnet

<br>

Test Case # | Test Case Name | Test Case Description | Pre-Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
OCI-SEP-01 | Staking - PreSet - Installation | Check response of choosing the "Staking" pre-set for Sepolia Testnet | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose the One Click Installer Option as installation option<br>5) Choose Sepolia Testnet as Network & the Staking pre-set option<br>6) Check plugin list | The services listed by the UI & defined by the "Staking" preset are installed, restarted & the node clients start syncing on Sepolia testnet.
OCI-SEP-02 | MEV Boost Staking - PreSet | Check response of choosing the "MEV Boosted Staking" pre-set for Sepolia Testnet | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose the One Click Installer Option as installation option<br>5) Choose Sepolia Testnet as Network & the MEV Boosted Staking pre-set option<br>6) Check plugin list | The services listed by the UI & defined by the "MEV Boosted Staking" preset are installed, restarted & the node clients start syncing on Sepolia testnet.
OCI-SEP-03 | SSV Network - PreSet | Check response of choosing the "SSV Network" pre-set for Sepolia Testnet | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose the One Click Installer Option as installation option<br>5) Choose Sepolia Testnet as Network & the SSV Network pre-set option<br>6) Check plugin list | The services listed by the UI & defined by the "SSV Network" preset are installed, restarted & the node clients start syncing on Sepolia testnet.


<br>

### Gnosis (Mainnet)

<br>

Test Case # | Test Case Name | Test Case Description | Pre-Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
OCI-GNO-01 | Staking - PreSet | Check response of choosing the "Staking" pre-set for Gnosis Mainnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Gnosis Mainnet as Network & the Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "Staking" preset are installed, restarted & the node clients start syncing on Gnosis Mainnet.



<br>
<br>

## Custom Installation

<br>

 

<br>


### Initial Setup

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
CI-01 | Change Datapath (Valid) | Check response on changing defined datapath to an alternative datapath that is known to be valid | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose Custom Installation as installation option<br>5) Define a valid datapath for the Stereum Node installation<br>6) Click Install | Stereum Node Components are installed under the defined datapath & the user is redirected to the Node Page
CI-02 | Change Datapath (Invalid) | Check response on changing defined datapath to an alternative datapath that is known to be invalid | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose Custom Installation as installation option<br>5) Define an invalid datapath for the Stereum Node installation<br>6) Click Install | Stereum throws an error, advicing the user to define a valid datapath
CI-03 | Change Datapath (Empty) | Check response on changing the defined datapath to an empty datapath | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose Custom Installation as installation option<br>5) Leave datapath for the Stereum Node installation empty<br>6) Click Install | Stereum uses the default datapath


<br>

### Add a Client (Execution Client)

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
CI-EXC-01 | Add Geth Client (Valid) | Check response on adding Geth client to Stereum| --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Geth client <br> 4. Click Confirm <br> | Geth client is added to Stereum 
CI-EXC-02 | Add Hyperledger Besu Client (Valid) | Check response on adding Hyperledger Besu client to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Hyperledger Besu client <br> 4. Click Confirm <br> | Hyperledger Besu client is added to Stereum 
CI-EXC-03 | Add Nethermind (Valid) | Check response on adding Nethermind client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Nethermind client <br> 4. Click Confirm <br> | Nethermind Client is added to Stereum 
CI-EXC-04 | Add Erigon (Valid) | Check response on adding Nethermind client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Erigon client <br> 4. Click Confirm <br> | Erigon client is added to Stereum 



### Add a Client (Consensus Client)

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
CI-CSC-01 | Add Prysm Client (Valid) | Check response on adding Geth client to Stereum| --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Prysm client <br> 4. Click Confirm <br> | Prysm client is added to Stereum 
CI-CSC-02 | Add Lighthouse Client (Valid) | Check response on adding Lighthouse client to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Lighthouse client <br> 4. Click Confirm <br> |Lighthouse client is added to Stereum 
CI-CSC-03 | Add Teku (Valid) | Check response on adding Teku client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Teku client <br> 4. Click Confirm <br> | Teku Client is added to Stereum 
CI-CSC-04 | Add Nimbus (Valid) | Check response on adding Nimbus client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Nimbus client <br> 4. Click Confirm <br> | Nimbus client is added to Stereum 
CI-CSC-05 | Add Lodestar (Valid) | Check response on adding Lodestar client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Lodestar client <br> 4. Click Confirm <br> | Lodestar client is added to Stereum 






