## Users
* **GET** - /api/authenticate
    * Verify user authentication
* **GET** - /api/unauthorized
    * Respond user as unauthorized
* **GET** - /api/users
    * Get all users
* **GET** - /api/users/current
    * Get user by id
* **GET** - /api/users/reviews
    * Get all reviews by the current user
* **GET** - /api/users/shopping-cart
    * Get all items in the shopping cart of the current user
* **GET** - /api/users/addresses
    * Get all addresses by the current user
* **GET** - /api/users/logout
    * Log out of the current user
* **POST** - /api/users/login
    * Log into the existing user
* **POST** - /api/users/signup
    * Create a new user 
* **PUT** - /api/users
    * Update user information (username, first/last name, email, role, etc.)
* **DELETE** - /api/users
    * Delete user

## Images
* **GET** - /api/images
    * Get all of available images
* **GET** - /api/images/search (usage example: api/images/?search=Product)
    * Get all of available images | by search arguments
* **GET** - /api/images/:imageId
    * Get image by id
* **POST** - /api/images
    * Create new image
* **PUT** - /api/images/:imageId
    * Update image by id
* **DELETE** - /api/images/:imageId
    * Delete image by id

## Reviews
* **GET** - /api/reviews
    * Get all of the available reviews
* **GET** - /api/reviews/:reviewId
    * Get review by id
* **POST** - /api/reviews
    * Create a new review
* **PUT** - /api/reviews/:reviewId
    * Update review by id
* **DELETE** - /api/reviews/:reviewId
    * Delete review by id

## Shopping Cart
* **GET** - /api/shopping-carts
    * Get all of the available shopping carts
* **GET** - /api/shopping-carts/:shoppingCartId
    * Get a shopping cart by id
* **GET** - /api/shopping-carts/:shoppingCartId/total
    * Get the total price of the current shopping cart
* **POST** - /api/shopping-carts
    * Create a new shopping-cart
* **PUT** - /api/shopping-carts/:shoppingCartId
    * Update shopping cart by id
* **DELETE** - /api/shopping-carts/:shoppingCartId
    * Delete shopping cart by id

## Products
* **GET** - /api/products
    * Get all of the available products
* **GET** - /api/products/:productId
    * Get product by id
* **GET** - /api/products/:productId/users
    * Get all users that are connected to products
* **POST** - /api/products
    * Create a new product
* **PUT** - /api/products/:productId
    * Update products by id
* **DELETE** - /api/products/:productId
    * Delete product by id

## Product Users
* **GET** - /api/product_users
    * Get all of the available product_users
* **POST** - /api/product_users
    * Create a new product user
* **PUT** - /api/product_users/:productUserId
    * Update products user by id
* **DELETE** - /api/product_users/:productUserId
    * Delete product user by id

## Addresses
* **GET** - /api/addresses
    * Get all of the available addresses
* **POST** - /api/addresses
    * Create a new address
* **PUT** - /api/addresses/:addressId
    * Update address by id
* **DELETE** - /api/addresses/:addressId
    * Delete address by id