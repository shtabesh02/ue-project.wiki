Welcome to the ue-project wiki!


# Features
* Sign Up
* Log In
* View Restaurants
* Create a Restaurant
* Update a Restaurant
* Delete a Restaurant
* View menu item
* Add menu items
* Update menu items
* Delete menu items
* View shopping cart items
* Add shopping cart items
* Update shopping cart items
* Delete shopping cart items

# User Stories
## Restaurants
* Users should be able to view all restaurants for delivery.
* Users should be able to create a restaurant.
* Users should be able to update their restaurant(s).
* Users should be able to delete their restaurant(s).

## Menu Items
* Users should be able to view all menu items for a restaurant.
* Users should be able to add menu items to their restaurants.
* Users should be able to update menu items on their restaurants.
* Users should be able to delete menu items from their restaurants.

## Backend APIs for `MenuItems` feature:


### View Menu Items
- GET /api/menu-items

### Add Menu Item
- POST /api/menu-items

### Update Menu Item
- PUT /api/menu-items/:id

### Delete Menu Item
- DELETE /api/menu-items/:id


## Shopping Cart
* Users should be able to view all products added to their cart.
* Users should be able to add products to their shopping cart.
* Users should be able to remove products from their shopping cart.
* Users should be able to preform a "transaction" to complete their purchase.