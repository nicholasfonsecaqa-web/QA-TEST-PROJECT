# **1. In Scope**
- Sign In/ Sign Out
- Product Search by: Category,Brand
- Product Details Page
- Cart
- Checkout and payment (up to the app's own payment form)
- Favorites
- Contact form
- Profile
- Invoices
- REST API (read and basic write calls through Swagger)

# **Out Of Scope**
- Payment provider internals
- Load and performance testing
- Penetration testing (the OWASP Juice Shop pass is an optional bonus, separate from this plan)
- Any change to the app

# **2. Feature Under Test**
- Sign in/Sign Out - High
- Cart and checkout - High
- Product search, filters, sorting	- High
- Product detail - Medium
- Favorites - Medium
- Profile and invoices - Medium
- Contact form - Low

# **3. Test Types**
- Functional : Function as expected and per the requirement
    - Example : Add item to the cart, change a quantity in cart and a successfull chenckout

- Negative : App does not accept bad entries
  - Example : Wrong password, empty cart checkout
  
- Boundary : Limited valid entry
  - Example : Product quantity of 0, 1 and very large number 100, 999
  
- Basic Usability : Clear path hard to misuse
  - Example : Clear errors, Lables are clear, Button states

# **4. Browsers and Devices Tested On**
- Machines : MacOs, Windows 11Pro, Ubuntu
- Chrome (Primary)
- FireFox (Spot Checking)
- Safari (Spot Checking)
- Edge (Spot Checking)

  # Environments

- Hosted buggy build `https://with-bugs.practicesoftwaretesting.com`: the bug-hunting target
- Hosted clean build `https://practicesoftwaretesting.com` the baseline to compare against

# **5.The Risks**
- Hosted site is shared and may reset or have updated each run
  - Impact : Results hard to reproduce
  - Mitigation : Screenshot and document the time testing with a url for tracking bugs

# **6. Summary Report**
