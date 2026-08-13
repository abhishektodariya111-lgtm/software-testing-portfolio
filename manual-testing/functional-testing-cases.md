TC_FUNC_001

Feature:
Login

Scenario:
Verify user can login with valid credentials.

Expected Result:
User should reach products page.

Actual Result: 
Successfully reached products page.

Status :
PASS 


TC_FUNC_002

Feature:
Add to Cart

Scenario:
Verify user can add a product to cart.

Steps:
1. Login
2. Select a product
3. Click Add to Cart
4. Open cart

Expected Result:
Selected product should appear in cart.

Actual Result:
Selected Product successfully appeared in the cart.

Status:
PASS 


TC_FUNC_003

Scenario:
Verify user can remove product from cart.

Expected Result:
Product should be removed successfully.

Actual Result:
Product is removed successfully from the cart.

Status:
PASS


TC_FUNC_004

Scenario:
Verify logged-in user can logout.

Expected Result:
User should return to login page.

Actual Result:
logged out successfully and returned to the login page.

Status:
PASS

TC_FUNC_005

Feature: 
Cart 

Scenario:
Verify that an added product remains in the cart after navigating to another page.

Precondition:
User is logged in.

Steps:
1. Add a product to the cart.
2. Navigate to another page.
3. Return to the cart.

Expected Result:
The previously added product should still be present in the cart.

Actual Result:
The product remained in the cart after navigating to another page and returning to the cart.

Status:
PASS


