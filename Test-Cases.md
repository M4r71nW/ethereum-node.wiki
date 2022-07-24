A "Test Case" is a set of actions executed to verify the functionality of a particular feature or of a software application in. A Test Case contains test steps, test data, precondition, postcondition developed for specific test scenario to verify any requirement. The test case includes specific variables or conditions, which can be used to compare expected and actual results to determine whether Stereum is functioning as per the requirements of the user. 
<br>

## SCENARIO: LOGIN 

Test Case # | Test Case Description | Test Steps | Expected Result | Actual Result | Pass/Fail
-- | -- | -- | -- | -- | --
L-01 | Check response on entering valid IP, Username & Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path <br> 4) Click Login | The user sucessfully logs into their server, landing on the installation option page |   |  
L-02 | Check response on entering invalid IP, Username or Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path 4) Click Login | Stereum throws an error message, prompting the user to try again |   |  
L-03 | Check response on login with empty login details. | 1) Click Login | Stereum throws an error message, prompting the user to try again |   |  
L-04 | PRIOR NODE INSTALLED:  Check response on entering valid IP, Username & Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path 4) Click Login | The user sucessfully logs into their server and prior installed Node, landing at the "Node page" |   |  
L-05 | PRIOR NODE INSTALLED:  Check response on entering invalid IP, Username or Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path 4) Click Login | Stereum launcher throws an error message prompting the user to try again. |   |  
L-06 | Check response on using a valid IP, Username and SSH Key | 1) Set up SSH Key connection for server <br> 2) Press the SSH Key slider to change login mode from password based to SSH based <br> 3) Click the Key Location textbox and select your SSH key's path <br> 4) Click Login | The user sucessfully logs into their server, landing on the installation option page |   |  
L-07 | Check response on using an invalid IP, Username or SSH Key | 1) Press the SSH Key slider to change login mode from password based to SSH based <br> 2) Click the Key Location textbox and select an invalid SSH key's path <br> 3) Click Login | Stereum launcher throws an error message prompting the user to try again. |   |  
L-08 | Check response on saving a valid server connection (Servername, IP & Username) | 1) Define servername <br> 2) Enter IP <br>3) Enter username <br> 4) Click the "+" button | Stereum saves the user input and displays the saved server connection when selected by the user. |   |  
L-09 | Check response on saving an invalid server connection  (Servername, IP & Username) | 1) Define servername <br> 2) Enter IP <br>3) Enter username  <br> 4) Click the "+" button | Stereum saves the user input and displays the saved server connection when selected by the user. |   |  
L-10 | Check response on saving an empty server connection into the launcher (Servername, IP & Username) | 1) Define servername <br>2) Enter IP <br>3) Enter username <br> 4) Click the "+" button | Stereum saves the user input and displays the saved server connection when selected by the user. |   |  
L-11 | Check response on deleting a saved server connection | 1) Select a saved server connection from the drop down menu <br> 2) Press the delete/trash icon on the server page | Stereum deletes the saved server connection from the drop down menu |   |  
<br>
<br>

## SCENARIO: WELCOME PAGE - OS REQUIREMENTS

Test Case # | Test Case Description | Test Steps | Expected Result | Actual Result | Pass / Fail
-- | -- | -- | -- | -- | --
WP-01 | Check response of the "Operating System" UI element on login into Stereum on a supported OS | 1) Prepare a fresh server with one of the supported OS <br>2) Log into server with Stereum <br>3) Check "Operating System" UI element | The "Operating System" UI element should show the name of the operating system as well as give positive feedback (green – thumbs up) |   |  
WP-02 |  Check response of the "Operating System" UI element on login into Stereum on a non-supported OS | 1) Prepare a fresh server with one of the supported OS <br>2) Log into server with Stereum <br>3) Check "Operating System" UI element | The "Operating System" UI element should give the user feedback (red – thumbs down)  to show them that their OS choice is not supported|   |  
<br>
<br>

## SCENARIO: ONE CLICK INSTALLER - PRESET SELECTION

Test Case # | Test Case Description | Test Steps | Expected Result | Actual Result | Pass / Fail
-- | -- | -- | -- | -- | --
PS-01 | Check response of choosing the - "Staking" pre-set for Testnet | 1) Prepare a fresh server with one of the supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the One Click Installer Option as installation option. <br>5) Choose Testnet as Network & the Staking pre-set option  <br>6) Check plugin list | The item listed after choosing the staking pre-set should consist of Execution Client, Consensus Client & Validator Client, as well as Grafana and Prometheus. The network displayed as chosen should be testnet |   |  
PS-02 | Check response of choosing the - "Staking" pre-set for Mainnet | 1) Prepare a fresh server with one of the supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the One Click Installer Option as installation option. <br>5) Choose Mainnet as Network & the Staking pre-set option  <br>6) Check plugin list | The item listed after choosing the staking pre-set should consist of Execution Client, Consensus Client & Validator Client, as well as Grafana and Prometheus. The network displayed as chosen should be mainnet |   |  
PS-03 | Check response of choosing the - "SSV Network" pre-set for Testnet | 1) Prepare a fresh server with one of the supported OS <br>2) Open Stereum  <br>3) Log into your server  <br>4) Choose the One Click Installer Option as installation option. <br>5) Choose mainnet as Network & the Staking pre-set option  <br>6) Check plugin list | The item listed after choosing the staking pre-set should consist of Execution Client, Consensus Client & SSV Network (as Validator Client), as well as Grafana and Prometheus The network displayed as chosen should be testnet. |   |  



