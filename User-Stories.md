# User stories
## ID | Title | Details

### 01 | Admin Ban Account | Admins can remove accounts that violate guidelines
As an Admin I want to be able to ban accounts so that I can maintain the integrity and reputation of the store    
Acceptance criteria: Authenticate admins, show ban button on accounts if the user is an admin
###  Task Breakdown
1. Status to separate admin from other user types
2. Have section to display list of users
3. Include an intuitive banning button
High priority

### Acceptance Testing
1. Admin logs in
2. Admin selects user page
3. Admin deletes user

### 02 | Admin Remove Listing | Admins can remove items (illegal/fake...etc.)
As an Admin I want to be able to remove products that are up for sale as I see fit                     
Acceptance Criteria: Authenticate admins, show remove listing button on item for admins
###  Task Breakdown
1. Status to separate admin from other user types
2. Page of Listings
3. Intuitive remove button
High Priority

### Acceptance Testing

1. Admin logs in.
2. Admin goes to listings page.
3. Admin clicks remove listing.

### 03 | Logged in Buyer Search for parts | Logged in buyer can search for parts to buy
As a buyer, I want to be able to search for parts so that I can quickly find everything I am looking for              
              Acceptance Criteria: Search for products by name, view products by category, view images and details for products, add to cart
### Task Breakdown
1. Search bar
2. Accept user input
3. Data base of products to search
High Priority

### Acceptance Testing
1. Buyer logs in
2. Buyer clicks on search bar
3. Buyer types in part and enters
4. Products are displayed

### 04 | Logged in Buyer Add Payment information | Logged in buyer can complete the transaction
As a buyer, I want to be able to easily add my payment and address information so I can buy and receive my parts     
Accepted Criteria: Text boxes for payment information and address, confirm order button
### Task Breakdown
1. UI to log in
2. Checkout button
3. Be able to add item to cart
4. Database of products
High Priority

### Acceptance Testing
1. Buyer logs in
2. Buyer adds item to cart
3. Buyer selects "Checkout"
4. Buyer clicks on boxes and enters information

### 05 | Logged in buyer can return product | If a buyer receives a broken product they may return it
As a buyer, I want to be able to return a product of it is broken when I receive it               
         Accepted Criteria: Return item button, text box for item name and return reason, self adjusting count on return of items
### Task Breakdown
1. Return product UI
2. List of purchased products
3. Intuitive return button next to purchases
High Priority

### Acceptance Testing
1. Buyer logs in
2. Selects return product page
3. Fills out reason and other information
4. Hit return

### 06 | Seller can add parts to the site | Individuals that are verified sellers can add items to the site
As a seller I want to be able to sell my computer parts so that I can get money                          
Accepted Criteria: Authenticate sellers, Text boxes for product details like cost, name, category,
### Task Breakdown
1. Add parts UI
2. Cost, name, category box
3. Accept user input
4. Add product to product database
High Priority

### Acceptance Testing
1. Seller logs in
2. Seller selects add product
3. Seller details product information
4. Click add product

### 07 | New user | New users must create account to sell but can buy unauthenticated
As a user I want to be able to use TechTonic so that I can buy or sell computer parts                  
                  Accepted Criteria: Upon arrival at the site, prompt users to create an account/ sign in, If not signed in only allow to buy, logout
                  when wanted
### Task Breakdown
1. UI to create account
2. Input user account information
3. Accept user input
4. Add user to user database
High Priority

### Acceptance Testing
1. User selects create account
2. User enters valid name, passoword, and email address
3. Select Submit