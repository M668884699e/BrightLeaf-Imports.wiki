## Users
* **GET** - /authenticate
    * Verify user authentication
* **GET** - /unauthorized
    * Respond user as unauthorized
* **GET** - /users
    * Get all users
* **GET** - /users/current
    * Get user by id
* **GET** - /users/reviews
    * Get all reviews by the current user
* **GET** - /users/shopping-cart
    * Get all items in the shopping cart of the current user
* **GET** - /users/logout
    * Log out of the current user
* **POST** - /users/login
    * Log into the existing user
* **POST** - /users/signup
    * Create a new user 
* **PUT** - /users
    * Update user information (username, first/last name, email, role, etc.)
* **DELETE** - /users
    * Delete user

## Images
* **GET** - /images
    * Get all of available images
* **GET** - /images/:imageId
    * Get image by id
* **POST** - /images
    * Create new image
* **PUT** - /images/:imageId
    * Update image by id
* **DELETE** - /images/:imageId
    * Delete image by id

## Reviews
* **GET** - /reviews
    * Get all of the available reviews
* **GET** - /reviews/:reviewId
    * Get review by id
* **POST** - /reviews
    * Create a new review
* **PUT** - /reviews/:reviewId
    * Update review by id
* **DELETE** - /reviews/:reviewId
    * Delete review by id

## Shopping Cart
* **GET** - /shopping-cart
    * Get all of the available shopping carts
* **GET** - /shopping-cart/:shoppingCartId
    * Get a shopping cart by id
* **GET** - /shopping-cart/:shoppingCartId/total
    * Get the total price of the current shopping cart
* **POST** - /shopping-cart
    * Create a new shopping-cart
* **PUT** - /shopping-cart/:shoppingCartId
    * Update shopping cart by id
* **DELETE** - /shopping-cart/:shoppingCartId
    * Delete shopping cart by id

## Products
* **GET** - /products
    * Get all of the available products
* **GET** - /products/:productId
    * Get product by id
* **POST** - /products
    * Create a new product
* **PUT** - /products/:productId
    * Update products by id
* **DELETE** - /products/:productId
    * Delete product by id