The written out tests scenarios are designed to be extensive and therefore might seem overwhelming - just be aware that it is likely that you are able to do multiple at the same time! The scenarios are created & categorized according to their application pages. 

The simplest way to test, is just to first look through the list to get a feel how it is build up and organised!


### 1. Language Selection 

![image](https://github.com/stereum-dev/ethereum-node/assets/82385103/ea285cc1-ca25-489e-83f1-be80d9d419d6)



| Test Case # | Test Case Name | Test Case Description | Pre-Conditions | Test Steps | Expected Result |
|-------------|----------------|----------------------|---------------|------------|-----------------|
| LS-01 | Language Selection | Check response on selecting a language | Delete Stereums "config.json" | 1) Open Stereum <br> 2) Select a Language | Language should be selected & applied |
| LS-02 | Language Selection - Non Supported | Check language selection with a planned, but not yet supported language | Stereum opened | 1) Open Stereum <br> 2) Select non-existent language | Error message should be displayed |
| LS-03 | Language Selection - Persistence | Check language selection persistence | Language set | 1) Close and reopen Stereum | Language should be persisted |

<br>
<br>

### 2. Login Page



##### Login with Password
| Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result |
| --- | --- | --- | --- | --- | --- |
| L-01 | Login (Valid) | Check response on entering valid IP, Username & Password | --- | 1) Enter IP <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | The user successfully logs into their server, landing on the Welcome/Installation Option page |
| L-02 | Login (Valid) into Existing Node | Check response on entering valid IP, Username & Password with a prior node installed | Prior Node Installed | 1) Enter IP <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | The user successfully logs into their server and prior installed Node, landing at the "Node page" |
| L-03 | Login (Invalid) | Check response on entering invalid IP, Username or Password | --- | 1) Enter IP <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | Stereum throws an error message, prompting the user to try again |
| L-04 | Login (Empty) | Check response on login with empty login details | --- | 1) Click Login | Stereum throws an error message, prompting the user to try again |

<br>

##### Ports
| Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result |
| --- | --- | --- | --- | --- | --- |
| L-PORT-01 | Default Port | Check response on login into a Stereum Node using the default port (22) | --- | 1) Enter IP & leave port empty <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | Stereum throws an error message, prompting the user to try again |
| L-PORT-02 | Non Default Port | Check response on login into a Stereum Node using a non-default port | Stereum set up utilizing different port | 1) Enter IP & leave port empty <br> 2) Enter username <br> 3) Enter password <br> 4) Click Login | Stereum throws an error message, prompting the user to try again |

<br>

##### SSH Login 

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
--- | --- | --- | --- | --- | --
| L-SSH-01   | SSH Key Login (valid) | Check response on logging in using a valid SSH Key  | --- | 1) Set up SSH Key connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Click Login | The user successfully logs into their server, landing on the Welcome/Installation Option page    | 
| L-SSH-02    | SSH Key Login (valid) into Existing Node | Check response on logging into an existing Node using a valid SSH Key | Prior Node Installed | 1) Set up SSH Key connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Click Login | The user successfully logs into their server and prior installed Node, landing at the "Node page" |
| L-SSH-03   | SSH Key Login (Invalid) | Check response on logging in using an invalid SSH Key | --- | 1) Press the SSH Key slider to change login mode from password-based to SSH-based<br>2) Click the Key Location textbox and select an invalid SSH key's path<br>3) Click Login | Stereum launcher throws an error message prompting the user to try again. |
| L-SSH-04   | SSH Key Login (Empty) | Check response on logging in with no SSH Key selected | ---  | 1) Press the SSH Key slider to change login mode from password-based to SSH-based<br>2) Leave Key Location textbox empty<br>3) Click Login | Stereum launcher throws an error message prompting the user to try again.                                        |

<br>

##### SSH Login with Password

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
--- | --- | --- | --- | --- | --
| L-SSH+PW-01 | SSH Key Login with Password (valid)  | --- | 1) Set up SSH Key with Password/Passphrase connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Put the valid password for the SSH Key<br>5) Click Login | The user successfully logs into their server, landing on the Welcome/Installation Option page  |
| L-SSH+PW-02 | SSH Key Login with Password (valid) into Existing Node     | Prior Node Installed    | 1) Set up SSH Key with Password/Passphrase connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Put the valid password for the SSH Key<br>5) Click Login | The user successfully logs into their server and prior installed Node, landing at the "Node page"  |
| L-SSH+PW-03 | SSH Key Login with Password (Invalid) | --- | 1) Set up SSH Key with Password/Passphrase connection for server<br>2) Press the SSH Key slider to change login mode from password based to SSH based<br>3) Click the Key Location textbox and select your SSH key's path<br>4) Put the invalid password for the SSH Key<br>5) Click Login | Stereum launcher throws an error message prompting the user to try again.                                          |
| L-SSH+PW-04 | SSH Key Login with Password (Empty)  | --- | 1) Set up SSH Key with Password/Passphrase connection for server<br>2) Press the SSH Key slider to change login mode from password

<br>

##### Miscellaneous

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
--- | --- | --- | --- | --- | ---
L-MISC-01 | Save Server Connection | Check response on saving a valid server connection (Servername, IP & Username) | --- | 1) Define server name. 2) Enter IP. 3) Enter username. 4) Click the "+" button. | Stereum saves the user input and displays the saved server connection when selected by the user.
L-MISC-02 | Delete Server Connection | Check response on deleting a saved server connection | --- | 1) Select a saved server connection from the drop down menu. 2) Press the delete/trash icon on the server page. | Stereum deletes the saved server connection from the drop down menu.

<br>
<br>

### 3. Installation Options 

<br>

#### Welcome Page - OS Check

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
WP-01 | OS Support Check with Supported OS | Check response of the "Operating System" UI element on login into Stereum on a supported OS | Using SUPPORTED OS | 1) Prepare a fresh server with one of the supported OS<br>2) Log into server with Stereum<br>3) Check "Operating System" UI element | The "Operating System" UI element should show the name of the operating system as well as give positive feedback (green – thumbs up)
WP-02 | OS Support Check with Non-Supported OS | Check response of the "Operating System" UI element on login into Stereum on a non-supported OS | Using NON-SUPPORTED OS | 1) Prepare a fresh server with one of the supported OS<br>2) Log into server with Stereum<br>3) Check "Operating System" UI element | The "Operating System" UI element should give the user feedback (red – thumbs down) to show them that their OS choice is not supported

<br>
<br>

#### One Click Installation

<br>

##### General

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

##### Ethereum Mainnet

<br>

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
OCI-ETH-01 | Staking - PreSet | Check response of choosing the "Staking" pre-set for Ethereum Mainnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Mainnet as Network & the Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "Staking" preset are installed, restarted & the node clients start syncing on Ethereum Mainnet.
OCI-ETH-02 | MEV Boost Staking - PreSet | Check response of choosing the "MEV Boosted Staking" pre-set for Ethereum Mainnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Mainnet as Network & the MEV Boosted Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "MEV Boosted Staking" preset are installed, restarted & the node clients start syncing on Ethereum Mainnet.
OCI-ETH-03 | SSV Network - PreSet | Check response of choosing the "SSV Network" pre-set for Ethereum Mainnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Mainnet as Network & SSV Network pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "SSV Network" preset are installed, restarted & the node clients start syncing on Ethereum Mainnet.

<br>

##### Holesky Testnet

<br>

##### Goerli Testnet

<br>

Test Case # | Test Case Name | Test Case Description | Pre-Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
OCI-goETH-01 | Staking - PreSet - Installation | Check response of choosing the "Staking" pre-set for Goerli Testnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Testnet as Network & the Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "Staking" preset are installed, restarted & the node clients start syncing on Goerli testnet.
OCI-goETH-02 | MEV Boost Staking - PreSet | Check response of choosing the "MEV Boosted Staking" pre-set for Goerli Testnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Testnet as Network & the MEV Boosted Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "MEV Boosted Staking" preset are installed, restarted & the node clients start syncing on Goerli testnet.
OCI-goETH-03 | SSV Network - PreSet | Check response of choosing the "SSV Network" pre-set for Goerli Testnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Testnet as Network & SSV Network pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "SSV Network" preset are installed, restarted & the node clients start syncing on Goerli testnet.

<br>

##### Sepolia Testnet

<br>

Test Case # | Test Case Name | Test Case Description | Pre-Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
OCI-SEP-01 | Staking - PreSet - Installation | Check response of choosing the "Staking" pre-set for Sepolia Testnet | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose the One Click Installer Option as installation option<br>5) Choose Sepolia Testnet as Network & the Staking pre-set option<br>6) Check plugin list | The services listed by the UI & defined by the "Staking" preset are installed, restarted & the node clients start syncing on Sepolia testnet.
OCI-SEP-02 | MEV Boost Staking - PreSet | Check response of choosing the "MEV Boosted Staking" pre-set for Sepolia Testnet | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose the One Click Installer Option as installation option<br>5) Choose Sepolia Testnet as Network & the MEV Boosted Staking pre-set option<br>6) Check plugin list | The services listed by the UI & defined by the "MEV Boosted Staking" preset are installed, restarted & the node clients start syncing on Sepolia testnet.
OCI-SEP-03 | SSV Network - PreSet | Check response of choosing the "SSV Network" pre-set for Sepolia Testnet | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose the One Click Installer Option as installation option<br>5) Choose Sepolia Testnet as Network & the SSV Network pre-set option<br>6) Check plugin list | The services listed by the UI & defined by the "SSV Network" preset are installed, restarted & the node clients start syncing on Sepolia testnet.

<br>

##### Gnosis (Mainnet)

<br>

Test Case # | Test Case Name | Test Case Description | Pre-Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
OCI-GNO-01 | Staking - PreSet | Check response of choosing the "Staking" pre-set for Gnosis Mainnet | --- | 1) Prepare a fresh server <br> 2) Open Stereum <br> 3) Log into your server <br> 4) Choose the One Click Installer Option as installation option. <br> 5) Choose Gnosis Mainnet as Network & the Staking pre-set option <br> 6) Check plugin list | The services listed by the UI & defined by the "Staking" preset are installed, restarted & the node clients start syncing on Gnosis Mainnet.

<br>
<br>

#### Custom Installation

<br>

##### Initial Setup

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
CI-01 | Change Datapath (Valid) | Check response on changing defined datapath to an alternative datapath that is known to be valid | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose Custom Installation as installation option<br>5) Define a valid datapath for the Stereum Node installation<br>6) Click Install | Stereum Node Components are installed under the defined datapath & the user is redirected to the Node Page
CI-02 | Change Datapath (Invalid) | Check response on changing defined datapath to an alternative datapath that is known to be invalid | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose Custom Installation as installation option<br>5) Define an invalid datapath for the Stereum Node installation<br>6) Click Install | Stereum throws an error, advicing the user to define a valid datapath
CI-03 | Change Datapath (Empty) | Check response on changing the defined datapath to an empty datapath | --- | 1) Prepare a fresh server<br>2) Open Stereum<br>3) Log into your server<br>4) Choose Custom Installation as installation option<br>5) Leave datapath for the Stereum Node installation empty<br>6) Click Install | Stereum uses the default datapath


<br>

##### Add / Remove a Client (Execution Client)

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
CI-EXC-01 | Add Geth Client (Valid) | Check response on adding Geth client to Stereum| --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Geth client <br> 4. Click Confirm <br> | Geth client is added to Stereum 
CI-EXC-02 | Remove Geth Client (Valid) | Check response on removing Geth client from Stereum | Geth client added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Geth client <br> 4. Click Confirm <br> | Geth client is removed from Stereum
CI-EXC-03 | Add Hyperledger Besu Client (Valid) | Check response on adding Hyperledger Besu client to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Hyperledger Besu client <br> 4. Click Confirm <br> | Hyperledger Besu client is added to Stereum 
CI-EXC-04 | Remove Hyperledger Besu Client (Valid) | Check response on removing Hyperledger Besu client from Stereum | Hyperledger Besu client added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Hyperledger Besu client <br> 4. Click Confirm <br> | Hyperledger Besu client is removed from Stereum
CI-EXC-05 | Add Nethermind Client (Valid) | Check response on adding Nethermind client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Nethermind client <br> 4. Click Confirm <br> | Nethermind Client is added to Stereum 
CI-EXC-06 | Remove Nethermind Client (Valid) | Check response on removing Nethermind client from Stereum | Nethermind client added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Nethermind client <br> 4. Click Confirm <br> | Nethermind client is removed from Stereum
CI-EXC-07 | Add Erigon Client (Valid) | Check response on adding Nethermind client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Erigon client <br> 4. Click Confirm <br> | Erigon client is added to Stereum 
CI-EXC-08 | Remove Erigon Client | Check response on removing Erigon client from Stereum | Erigon client added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Erigon client <br> 4. Click Confirm <br> | Erigon client is removed from Stereum

<br>

##### Add / Remove a Client (Consensus Client)

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
CI-CSC-01 | Add Prysm Client (Valid) | Check response on adding Geth client to Stereum| --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Prysm client <br> 4. Click Confirm <br> | Prysm client is added to Stereum 
CI-CSC-02 | Remove Prysm Client (Valid) | Check response on removing Prysm client from Stereum | Prysm client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Prysm client <br> 4. Click Confirm <br> | Prysm client is removed from Stereum
CI-CSC-03 | Add Lighthouse Client (Valid) | Check response on adding Lighthouse client to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Lighthouse client <br> 4. Click Confirm <br> |Lighthouse client is added to Stereum 
CI-CSC-04 | Remove Lighthouse Client (Valid) | Check response on removing Lighthouse client from Stereum | Lighthouse client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Lighthouse client <br> 4. Click Confirm <br> | Lighthouse client is removed from Stereum
CI-CSC-05 | Add Teku (Valid) | Check response on adding Teku client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Teku client <br> 4. Click Confirm <br> | Teku Client is added to Stereum 
CI-CSC-06 | Remove Teku (Valid) | Check response on removing Teku client from Stereum | Teku client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Teku client <br> 4. Click Confirm <br> | Teku client is removed from Stereum
CI-CSC-07 | Add Nimbus (Valid) | Check response on adding Nimbus client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Nimbus client <br> 4. Click Confirm <br> | Nimbus client is added to Stereum 
CI-CSC-08 | Remove Nimbus (Valid) | Check response on removing Nimbus client from Stereum | Nimbus client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Nimbus client <br> 4. Click Confirm <br> | Nimbus client is removed from Stereum
CI-CSC-09 | Add Lodestar (Valid) | Check response on adding Lodestar client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Lodestar client <br> 4. Click Confirm <br> | Lodestar client is added to Stereum 
CI-CSC-10 | Remove Lodestar (Valid) | Check response on removing Lodestar client from Stereum | Lodestar client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Lodestar client <br> 4. Click Confirm <br> | Lodestar client is removed from Stereum

<br>

##### Add / Remove a Client (Validator Client)

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
CI-VC-01 | Add Prysm Validator Client (Valid) | Check response on adding Prysm validator client to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Prysm validator client <br> 4. Click Confirm <br> | Prysm validator client is added to Stereum
CI-VCR-02 | Remove Prysm Validator Client (Valid) | Check response on removing Prysm validator client from Stereum | Prysm validator client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Prysm validator client <br> 4. Click Confirm <br> | Prysm validator client is removed from Stereum
CI-VC-03 | Add Lighthouse Validator Client (Valid) | Check response on adding Lighthouse validator client to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Lighthouse validator client <br> 4. Click Confirm <br> | Lighthouse validator client is added to Stereum
CI-VCR-04 | Remove Lighthouse Validator Client (Valid) | Check response on removing Lighthouse validator client from Stereum | Lighthouse validator client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Lighthouse validator client <br> 4. Click Confirm <br> | Lighthouse validator client is removed from Stereum
CI-VC-05 | Add Teku Validator Client (Valid) | Check response on adding Teku validator client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Teku validator client <br> 4. Click Confirm <br> | Teku validator client is added to Stereum
CI-VCR-06 | Remove Teku Validator Client (Valid) | Check response on removing Teku validator client from Stereum | Teku validator client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Teku validator client <br> 4. Click Confirm <br> | Teku validator client is removed from Stereum
CI-VC-07 | Add Nimbus Validator Client (Valid) | Check response on adding Nimbus validator client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Nimbus validator client <br> 4. Click Confirm <br> | Nimbus validator client is added to Stereum
CI-VCR-08 | Remove Nimbus Validator Client (Valid) | Check response on removing Nimbus validator client from Stereum | Nimbus validator client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Nimbus validator client <br> 4. Click Confirm <br> | Nimbus validator client is removed from Stereum
CI-VC-09 | Add Lodestar Validator Client (Valid) | Check response on adding Lodestar validator client to Stereum | Custom Installation completed | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Lodestar validator client <br> 4. Click Confirm <br> | Lodestar validator client is added to Stereum
CI-VCR-10 | Remove Lodestar Validator Client (Valid) | Check response on removing Lodestar validator client from Stereum | Lodestar validator client is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Lodestar validator client <br> 4. Click Confirm <br> | Lodestar validator client is removed from Stereum

<br>

##### Add / Remove a Service

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
CI-MISC-01 | Add MEV Boost (Valid) | Check response on adding MEV Boost to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add MEV Boost <br> 4. Click Confirm <br> | MEV Boost is added to Stereum
CI-MISC-02 | Remove MEV Boost (Valid) | Check response on removing MEV Boost from Stereum | MEV Boost is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove MEV Boost <br> 4. Click Confirm <br> | MEV Boost is removed from Stereum
CI-MISC-03 | Add Grafana (Valid) | Check response on adding Grafana to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Grafana <br> 4. Click Confirm <br> | Grafana is added to Stereum
CI-MISC-04 | Remove Grafana (Valid) | Check response on removing Grafana from Stereum | Grafana is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Grafana <br> 4. Click Confirm <br> | Grafana is removed from Stereum
CI-MISC-05 | Add Prometheus (Valid) | Check response on adding Prometheus to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Prometheus <br> 4. Click Confirm <br> | Prometheus is added to Stereum
CI-MISC-06 | Remove Prometheus (Valid) | Check response on removing Prometheus from Stereum | Prometheus is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Prometheus <br> 4. Click Confirm <br> | Prometheus is removed from Stereum
CI-MISC-07 | Add Stereum Node Monitor (Valid) | Check response on adding Stereum Node Monitor to Stereum | --- | 1. Open Stereum <br> 2. Install with Custom Installation <br> 3. Go to Edit Node Page <br> 3. Add Stereum Node Monitor <br> 4. Click Confirm <br> | Stereum Node Monitor is added to Stereum
CI-MISC-08 | Remove Stereum Node Monitor (Valid) | Check response on removing Stereum Node Monitor from Stereum | Stereum Node Monitor is added to Stereum | 1. Open Stereum <br> 2. Go to Edit Node Page <br> 3. Remove Stereum Node Monitor <br> 4. Click Confirm <br> | Stereum Node Monitor is removed from Stereum

<br>
<br>

### 4) Node Page

#### Installed Clients / Services (Node Core)

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
------------|----------------|----------------------|----------------|------------|-----------------
NP-01 | Client / Service - Restart | Check response of restarting the Client / Service via the Client/Service associated button | --- | "1) Open the Node Page<br>2) Locate the Client's/Service's associated "Restart" button.<br>3) Click the "Restart" button" | The Client / Service in question gets turned off & then turned on again.
NP-02 | Client / Service - Start / Stop | Check response of starting/stopping a Client / Services via the associated button. | --- | "1) Open the Node Page<br>2) Locate the Client's/Service's associated "Start/Stop" button.<br>3) 3) Click the "Start/Stop" button | The Client/Service in question switches from being turned on to being turned off (or vice versa). 
NP-03 | Client / Service - Settings | Check response of making & confirming a change in the clients settings via the Client/Service associated button | --- | "1) Open the Node Page<br>2) Locate the Client's/Service's associated "Settings" button.<br>3) Click the "Settings" button<br>4) Make a change in the settings<br>5) Click "Confirm"" | The settings of the Client / Service in question is opened
NP-04 | Execution Client - Resync - Genesis | Check response of resyncing a Execution Client via the Client's associated button using "Genesis" as sync source | --- | "1) Open the Node Page<br>2) Locate the Execution Client's associated "Resync" button.<br>3) Click the "Resync..." button<br>4) Choose "Genesis" as synchronization source" | The Execution Client deletes its chain data and starts synchronizing from "Genesis"
NP-05 | Consensus Client - Resync - Gensis | Check response of resyncing a Consensus Client via the Client's associated button using "Genesis" as sync source | --- | "1) Open the Node Page<br>2) Locate the Consensus Client's associated "Resync" button.<br>3) Click the "Resync..." button<br>4) Choose "Genesis" as synchronization source" | The Consensus Client deletes its chain data and starts synchronizing from "Genesis"
NP-06 | Consensus Client - Resync - Checkpoint Sync | Check response of resyncing a Consensus Client via the Client's associated button using "Checkpoint Sync" as sync source | --- | "1) Open the Node Page<br>2) Locate the Consensus Client's associated "Resync" button.<br>3) Click the "Resync..." button<br>4) Choose "Checkpoint Sync" as synchronization source" | The Consensus Client deletes its chain data and starts synchronizing from a "Checkpoint"
NP-07 | Client / Service - Documentation | Check response of accessing a Client / Services documentation via the associated Client's / Services button. | --- | "1) Open the Node Page<br>2) Locate the Client's/Service's associated "Documentation" button.<br>3) Click the "Documentation" button" | The documentation of the Client/Service in question is opened in the default browser
NP-08 | Client / Service - Open Logs | Check response of accessing the Logs via the Client/Service associated button | --- | "1) Open the Node Page<br>2) Locate the Client's/Service's associated "Open Logs" button.<br>3) Click the "Open Logs" button" | The Logs of the Client / Service in question is opened

<br>

##### Server Information

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
NP-I-01 | Server IP displayed | Check if the IP displayed on the Node page is the correct IP. | --- | 1) Open the Node Page<br>2) Open a CLI<br>3) Log into your server via CLI<br>4) Use the command "hostname -i" to see<br>5) Compare the IP address in terminal with IP address displayed on the GUI | The server IP displayed on the Node Page is identical to the server IP stated in the Terminal
NP-I-02 | Server Name displayed | Check if the Server Name displayed on the Node page is the correct Server name. | --- | 1) Open the Node Page<br>2) Open a CLI<br>3) Log into your server via CLI<br>4) Compare the Server name displayed in the Terminal ([user]@[servername]) with the server name displayed on the GUI | The server name displayed on the Node Page is identical to the server name stated in the Terminal
NP-I-03 | Network Config displayed | Check if the Network displayed on the Node page is the Network Config Installed. | --- | 1) Open the Node Page<br>2) Open the Settings of an Execution or Consensus Client<br>3) Open the Expert Mode and locate the line (network: xxx)<br>4) Compare the Network displayed on the Node Page with the one stated in the Expert Mode | The Network displayed on the Node Page is identical to the Network stated in the Expert Mode

<br>

##### Node Commands

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
NP-NC-01 | Turn Node On / Off - Simple | Check response of "Turn Node On/Off" Button on the Node Page | All Clients installed are turned on or off. | 1) Open the Node Page 2) Locate the commands on the Left. 3) Click the  "Turn Node On/Off" button | All clients are turned off/on
NP-NC-02 | Turn Node On / Off - Extended | Check response of "Turn Node On/Off" Button on the Node Page | Some Clients installed are turned on, others are turned  off. | 1) Open the Node Page 2) Locate the commands on the Left. 3) Click the  "Turn Node On/Off" button | If there was at least one client turned one, all clients will be turned off
NP-NC-03 | Restart...(Client/Service) | Check response of "Restart..." Button & process on the Node Page | --- | 1) Open the Node Page 2) Locate the commands on the Left. 3) Click the  "Restart..." button 4) Select any client/service  from the selection prompt | The selected Client / Service gets turned off & then turned on again.
NP-NC-04 | Start / Stop...(Client/Service) | Check response of "Start/Stop ..." Button & process on the Node Page | --- | 1) Open the Node Page 2) Locate the commands on the Left. 3) Click the  "Start/Stop..." button 4) Select any client/service  from the selection prompt | The selected client switches from being turned on to being turned off (or vice versa).
NP-NC-05 | Open Logs of Client | Check response of "Log" Button & process on the Node Page | --- | 1) Open the Node Page 2) Locate the commands on the Left. 3) Click the  "Log..." button 4) Select any client/service from the selection prompt | The logs of the selected client are opened
NP-NC-05a | Switch between Logs of Client | Check response of switching the Client/Service Logs via Button | --- | 1) Open the Node Page 2) Locate the commands on the Left. 3) Click the  "Log..." button 4) Select any client/service from the selection prompt 5) Click the button located on the left side to enter the logs of a different Client/Service | The Log Page switches to the Log Page of the selected Client/Service
NP-NC-06a | Execution Client - Resync - Genesis | Check response of resyncing a Execution Client via the Client associated button using "Genesis" as sync source | --- | 1) Open the Node Page 2) Locate the commands on the Left. 3) Click the  "Resync..." button 4) Select any Execution Client from the selection prompt 5) Choose "Genesis" as synchronization source | The Execution Client deletes its chain data and starts synchronizing from "Genesis"
NP-NC-06b | Consensus Client - Resync - Gensis | Check response of resyncing a Consensus Client via the Client associated button using "Genesis" as sync source | --- | 1) Open the Node Page 2) Locate the commands on the Left. 3) Click the  "Resync..." button 4) Select any Consensus Client from the selection prompt 5) Choose "Genesis" as synchronization source | The Consensus Client deletes its chain data and starts synchronizing from "Genesis"
NP-NC-06c | Consensus Client - Resync - Checkpoint Sync | Check response of resyncing a Consensus Client via the Client associated button using "Checkpoint Sync" as sync source | --- | 1) Open the Node Page 2) Locate the commands on the Left. 3) Click the  "Resync..." button 4) Select any Execution Client from the selection prompt 5) Choose "Checkpoint Sync" as synchronization source | The Consensus Client deletes its chain data and starts synchronizing from a "Checkpoint"

<br>

##### Alerts & Notifications

Test Case # | Test Case Name | Test Case Description | Pre Conditions | Test Steps | Expected Result
-- | -- | -- | -- | -- | --
NP-A&N-01 | Available Disk Space - Alert | Check response of the Storage Size Alert when Alert Conditions are met | Remaining Storage Size is less than 200 GB | 1) Open the Node Page 2) Locate the Alerts & Notifications on the right 3) Trigger the coniditions | The Storage Size Alert is shown
NP-A&N-01a | Available Disk Space - Alert - Navigation | Check response of the Storage Size Alert when Alert Conditions are met & clicked | Remaining Storage Size is less than 200 GB | 1) Open the Node Page 2) Locate the Alerts & Notifications on the right 3) Trigger the coniditions 4) Click the "Available Disk Space" - Alert | When clicking the alert the user is thrown to the Node Page
NP-A&N-02 | CPU Usage - Alert | Check response of the CPU Usage Alert when Alert Conditions are met | CPU Usage is higher than 95% | 1) Open the Node Page 2) Locate the Alerts & Notifications on the right 3) Trigger the coniditions | The CPU Usage Alert is shown
NP-A&N-02a | CPU Usage - Alert - Navigation | Check response of the CPU Usage Alert when Alert Conditions are met & clicked | CPU Usage is higher than 95% | 1) Open the Node Page 2) Locate the Alerts & Notifications on the right 3) Trigger the coniditions 4) Click the "CPU Usage" - Alert | When clicking the CPU Usage alert the user is thrown to the Node Page
NP-A&N-03 | RAM Usage - Alert | Check response of the RAM Usage Alert when Alert Conditions are met | RAM Usage is higher than 95% | 1) Open the Node Page 2) Locate the Alerts & Notifications on the right 3) Trigger the coniditions | The RAM Usage Alert is shown
NP-A&N-03a | RAM Usage - Alert - Navigation | Check response of the RAM Usage Alert when Alert Conditions are met & clicked | RAM Usage is higher than 95% | 1) Open the Node Page 2) Locate the Alerts & Notifications on the right 3) Trigger the coniditions 4) Click the "RAM Usage" - Alert | When clicking the RAM Usage alert the user is thrown to the Node Page

<br>


##### Tutorials 



<br>
<br>

#### Edit Node

##### Add a Client


<br>

##### Remove a Client


<br>

##### Modify Client Connections


<br>

##### Network Change

| Test Case # | Test Case Name                                    | Test Case Description                                             | Pre Conditions                                                | Test Steps                                                                                                                                                                                                                                                                        | Expected Result                                                                                                                |
|-------------|---------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| NS-01       | Valid Change Ethereum Mainnet to Goerli Testnet    | Change the network of the node from Ethereum Mainnet to Goerli Testnet | You have to be logged into a node and the initial setup has to be done. | 1.) Click on "TO EDIT NODE"<br>2.) Click on the arrow (to the right) on the current network<br>3.) Click on "GOERLI TESTNET"<br>4.) Click on "CONFIRM"<br>5.) Click on "BACK TO NODE"<br>6.) Wait for the node to restart the services (check that in the task manager, every task should be green)<br>7.) Check on the control page if the clients started syncing again<br>8.) Check if the name of the network is switched to "TESTNET" on the node page | The network of the node is switched from Ethereum Mainnet to Goerli Testnet. The Node is syncing or synced again.            |
| NS-02       | Valid Change Goerli Testnet to Ethereum Mainnet    | Change the network of the node from Goerli Testnet to Ethereum Mainnet | You have to be logged into a node and the initial setup has to be done. | 1.) Click on "TO EDIT NODE"<br>2.) Click on the arrow (to the right) on the current network<br>3.) Click on "ETHEREUM MAINNET"<br>4.) Click on "CONFIRM"<br>5.) Click on "BACK TO NODE"<br>6.) Wait for the node to restart the services (check that in the task manager, every task should be green)<br>7.) Check on the control page if the clients started syncing again<br>8.) Check if the name of the network is switched to "MAINNET" on the node page | The network of the node is switched from Goerli Testnet to Ethereum Mainnet. The Node is syncing or synced again.            |
| NS-03       | Valid Change Ethereum Mainnet to Sepolia Testnet  | Change the network of the node from Ethereum Mainnet to Sepolia Testnet | You have to be logged into a node and the initial setup has to be done. | 1.) Click on "TO EDIT NODE"<br>2.) Click on the arrow (to the right) on the current network<br>3.) Click on "SEPOLIA TESTNET"<br>4.) Click on "CONFIRM"<br>5.) Click on "BACK TO NODE"<br>6.) Wait for the node to restart the services (check that in the task manager, every task should be green)<br>7.) Check on the control page if the clients started syncing again<br>8.) Check if the name of the network is switched to "TESTNET" on the node page | The network of the node is switched from Ethereum Mainnet to Sepolia Testnet. The Node is syncing or synced again.           |
NS-04       | Valid Change Sepolia Testnet to Ethereum Mainnet  | Change the network of the node from Sepolia Testnet to Ethereum Mainnet | You have to be logged into a node and the initial setup has to be done. | 1.) Click on "TO EDIT NODE"<br>2.) Click on the arrow (to the right) on the current network<br>3.) Click on "SEPOLIA TESTNET"<br>4.) Click on "CONFIRM"<br>5.) Click on "BACK TO NODE"<br>6.) Wait for the node to restart the services (check that in the task manager, every task should be green)<br>7.) Check on the control page if the clients started syncing again<br>8.) Check if the name of the network is switched to "MAINNET" on the node page | The network of the node is switched from Sepolia Testnet to Ethereum Mainnet. The Node is syncing or synced again.              |
| NS-05       | Valid Change Goerli Testnet to Sepolia Testnet    | Change the network of the node from Goerli Testnet to Sepolia Testnet | You have to be logged into a node and the initial setup has to be done. | 1.) Click on "TO EDIT NODE"<br>2.) Click on the arrow (to the right) on the current network<br>3.) Click on "SEPOLIA TESTNET"<br>4.) Click on "CONFIRM"<br>5.) Click on "BACK TO NODE"<br>6.) Wait for the node to restart the services (check that in the task manager, every task should be green)<br>7.) Check on the control page if the clients started syncing again<br>8.) Check if the name of the network is switched to "TESTNET" on the node page | The network of the node is switched from Goerli Testnet to Sepolia Testnet. The Node is syncing or synced again.            |
| NS-06       | Valid Change Sepolia Testnet to Goerli Testnet    | Change the network of the node from Sepolia Testnet to Goerli Testnet | You have to be logged into a node and the initial setup has to be done. | 1.) Click on "TO EDIT NODE"<br>2.) Click on the arrow (to the right) on the current network<br>3.) Click on "GOERLI TESTNET"<br>4.) Click on "CONFIRM"<br>5.) Click on "BACK TO NODE"<br>6.) Wait for the node to restart the services (check that in the task manager, every task should be green)<br>7.) Check on the control page if the clients started syncing again<br>8.) Check if the name of the network is switched to "MAINNET" on the node page | The network of the node is switched from Sepolia Testnet to Goerli Testnet. The Node is syncing or synced again.              |


<br>