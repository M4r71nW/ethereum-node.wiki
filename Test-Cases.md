A Test Case is a set of actions executed to verify the functionality of a particular feature or of a software application in. A Test Case contains test steps, test data, precondition, postcondition developed for specific test scenario to verify any requirement. The test case includes specific variables or conditions, using which can be used to compare expected and actual results to determine whether a software product is functioning as per the requirements of the user. 

## SCENARIO: LOGIN 

Test Case # | Test Case Description | Test Steps | Expected Result | Actual Result | Pass/Fail
-- | -- | -- | -- | -- | --
1# | Check response on entering valid IP, Username & Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path <br> 4) Click Login | The user sucessfully logs into their server, landing on the installation option page |   |  
2# | Check response on entering invalid IP, Username or Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path 4) Click Login | Stereum throws an error message, prompting the user to try again |   |  
3# | Check response on login with empty login details. | 1) Click Login | Stereum throws an error message, prompting the user to try again |   |  
4# | PRIOR NODE INSTALLED:  Check response on entering valid IP, Username & Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path 4) Click Login | The user sucessfully logs into their server and prior installed Node, landing at the "Node page" |   |  
5# | PRIOR NODE INSTALLED:  Check response on entering invalid IP, Username or Password | 1) Enter IP <br> 2) Enter username <br> 3) Enter password / SSH Key path 4) Click Login | Stereum launcher throws an error message prompting the user to try again. |   |  
6# | Check response on using a valid IP, Username and SSH Key | 1) Set up SSH Key connection for server <br> 2) Press the SSH Key slider to change login mode from password based to SSH based <br> 3) Click the Key Location textbox and select your SSH key's path <br> 4) Click Login | The user sucessfully logs into their server, landing on the installation option page |   |  
7# | Check response on using an invalid IP, Username or SSH Key | 1) Press the SSH Key slider to change login mode from password based to SSH based <br> 2) Click the Key Location textbox and select an invalid SSH key's path <br> 3) Click Login | Stereum launcher throws an error message prompting the user to try again. |   |  
8# | Check response on saving a valid server connection (Servername, IP & Username) | 1) Define servername <br> 2) Enter IP <br>3) Enter username <br> 4) Click the "+" button | Stereum saves the user input and displays the saved server connection when selected by the user. |   |  
9# | Check response on saving an invalid server connection  (Servername, IP & Username) | 1) Define servername <br> 2) Enter IP <br>3) Enter username  <br> 4) Click the "+" button | Stereum saves the user input and displays the saved server connection when selected by the user. |   |  
10# | Check response on saving an empty server connection into the launcher (Servername, IP & Username) | 1) Define servername <br>2) Enter IP <br>3) Enter username <br> 4) Click the "+" button | Stereum saves the user input and displays the saved server connection when selected by the user. |   |  
11# | Check response on deleting a saved server connection | 1) Select a saved server connection from the drop down menu <br> 2) Press the delete/trash icon on the server page | Stereum deletes the saved server connection from the drop down menu |   |  


