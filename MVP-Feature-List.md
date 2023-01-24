## 1. New account creation, log in, log out, and guest/demo login

* New users can register a new account using username, email, and password. Registration form includes data validations for all fields.
* Returning users can log in to their account with valid credentials.
* Users can use a demo log in to try the site.
* Users can browse the site without logging in, but can't use certain features such as listing an item for sale, adding items to the shopping cart or leaving a review. 
* Logged out users are directed to the home page.

## 2. Product Listings

* Logged in users can list products to sell; on successful submission, logged in users will be directed to "Central Warehouse" page.
* Logged in users can view all their listings under "Central Warehouse".
* Logged in users can edit and delete their own product listings under "Central Warehouse".
* Users can view product listings and product details without logging in, but they will not be able to add items to the shopping cart.
* Items will appear as "out of stock" when the quantity remaining is 0.

## 3. Shopping Cart

* A shopping cart will persist between sessions.
* Logged in users can see all items in their shopping cart.
* Logged in users can add items (that they do not own) in their shopping cart.
* Logged in users can update quantity of items in their shopping cart.
* Logged in users can delete items in their shopping cart.
* When the shopping cart is checked out, the cart will be emptied, and the stock will be updated.

## 4. Reviews

* Logged in users can post reviews and star rating on a product they don't own but have purchased 
* Logged in users can view all their reviews under "my reviews".
* Logged in users can edit and delete their own reviews under "my reviews".
* All users can view reviews on a product.

## 5. Favorites

* Logged in users can save product listings to their favorites.
* Logged in users can remove a product from their favorites.

## 6. (Bonus Feature): Search 

* All users can search for products via keyword (case insensitive).

## 6. (Bonus Feature): Stripe API

* Logged in users at cart checkout can use Stripe API to make payment to the seller 

