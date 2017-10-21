
| UC 02.01 | |
| --- | --- |
| Use Case Name | CreateUser |
| Participating Actors |   |
| Goal | Create a new account |
| Trigger | User presses create account button |
| Precondition | First app start/logged out user, User is online |
| Postcondition | User logged in and session stored |
| Basic Flow 1 | User presses 'Create Account' button |
| 2 | Prompt for username, password |
| 3 | Press 'Create' button |
| Exceptions  3 | Username is not unique |
| 3.1 | Display error under username |
| 3.2 | Go to step 2 |
| 3b | User is offline |
| 3b.1 | Display error telling user to connect to internet |
| Related User stories | US 03.01.01 |


| UC 02.02 | |
| --- | --- |
| Use Case Name | LoginUser |
| Participating Actors |   |
| Goal | User can login to their account |
| Trigger | When a user is not logged in (first start, logged out) |
| Postcondition | User logged in and sessions stored |
| Basic Flow 1 | User enters username/password |
| 2 | Press login button |
| Exceptions  2a | User doesn't exist |
| 2a.1 | Display error, (show create new user page?) |
| 2b | Password incorrect |
| 2b.1 | Display error under password field|
| 2c | Device offline |
| 2c.1 | Display error telling user to connect to internet
| Related User stories | US 03.01.01 |

| UC 02.03 | |
| --- | --- |
| Use Case Name | LogoutUser |
| Participating Actors |   |
| Goal | User logs out of their account and exits main page |
| Trigger | When a user is logged in (main menu on logout button press)|
| Postcondition | User logged out and returned to login menu |
| Basic Flow 1 | User clicks logout button at top of main page |
| Related User stories | US 03.01.01 |
