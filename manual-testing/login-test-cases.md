Test Case ID: TC_LOGIN_001

Scenario:
Verify login using valid credentials

Precondition:
User is on the login page

Steps:
1. Open the login page
2. Enter a valid username
3. Enter the valid password
4. Click Login

Test Data:
Valid username
Valid password

Accepted Usernames are : 
standard_user
locked_out_user
problem_user

Password for all users:
secret_sauce

Expected Result:
User should successfully login and reach the products page.

Actual Result:
User Successfully logged in and the Products page was displayed.

Status:
PASS 


Test Case ID: TC_LOGIN_002

Scenario:
Verify login with valid username and invalid password

Precondition:
User is on the login page

Steps:
1. Open login page
2. Enter valid username
3. Enter invalid password
4. Click Login

Test Data:
Username: valid username
Password: WrongPassword123

Expected Result:
User should not be logged in and an appropriate error message should appear.

Actual Result:
Error : Username and Password do not match any user in this service

Status:
PASS 

Actual Result Matched Expected Result. Test Case Passes


Test Case ID: TC_LOGIN_003

Scenario:
Verify login when username is empty

Steps:
1. Open login page
2. Leave username empty
3. Enter valid password
4. Click Login

Expected Result:
Login should fail and username validation/error message should appear.

Actual Result:
Error : Username is Required.

Status:
PASS

Test Case ID: TC_LOGIN_004

Scenario:
Verify login when password is empty

Steps:
1. Open login page
2. Leave username empty
3. Enter valid password
4. Click Login

Expected Result:
Login should fail and username validation/error message should appear.

Actual Result:
Error : Password is Required.

Status:
PASS

Test Case ID: TC_LOGIN_005

Scenario:
Verify login when both username and password is empty.

Steps:
1. Open login page
2. Leave username empty
3. Enter valid password
4. Click Login

Expected Result:
Login should fail and username validation/error message should appear.

Actual Result:
Error : Username & Password is Required.

Status:
PASS

| ID           | Test                              |
| ------------ | --------------------------------- |
| TC_LOGIN_001 | Valid username + valid password   |
| TC_LOGIN_002 | Valid username + invalid password |
| TC_LOGIN_003 | Blank username                    |
| TC_LOGIN_004 | Blank password                    |
| TC_LOGIN_005 | Both fields blank                 |


