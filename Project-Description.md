## **Ecommerce App - *Java w/ React***

The ecommerce application, built with ReactJS and Spring with PostgreSQL for the backend, offers a platform for displaying and managing products. Admins have the capability to add new products and assign them to categories as well as creating new categories. Users can add products to their cart and check them out during purchase. They can add money or discount codes to their profile. The app features registration and login systems, utilizing tokens for authentication, managed by both the frontend and backend. The application includes a system for managing products, users, and orders, complete with a shopping cart and checkout functionality. 

### Technologies
- Git
- Java
- PostgreSQL
- Spring Data
- Spring Boot
- Spring Web
- TypeScript
- React

### Test Case
1. Get All Products
* Description: Verify that all products can be retrieved from the backend.
* Expected Result: The response should include a list of all products with their details.

2. Get All Products by Categories
 * Description: Verify that products can be retrieved by a specific category.
 * Expected Result: The response should include a list of products belonging to the specified category.

3. Adding a Product by Admin
* Description: Verify that an admin can add a new product.
* Steps:
   *  Log in as an admin.
   * Send a POST request to the endpoint for adding a new product.
   * Include product details in the request body (name, price, description, category).
* Expected Result: The product should be added to the database, and the response should include the details of the newly added product.

4. Adding Products to the Shopping Cart for User
* Description: Verify that a user can add a product to their shopping cart.
* Steps:
   * Log in as a user.
   * Send a POST request to the endpoint for adding a product to the cart.
   * Include product ID and quantity in the request body.
* Expected Result: The product should be added to the user’s cart, and the response should confirm the addition.

5. User Register Feature
* Description: Verify that a new user can register successfully.
* Steps:
   * Send a POST request to the registration endpoint.
   * Include user details (unique username, unique email, password) in the request body.
* Expected Result: The user should be registered, and a confirmation message or token should be returned. If failed, would notify the user to try again.

6. User Login Feature
* Description: Verify that a user can log in with valid credentials.
* Steps:
   * Send a POST request to the login endpoint.
   * Include valid credentials (e.g., username and password) in the request body.
* Expected Result: The user should be authenticated, and a token should be returned for subsequent requests. If failed, would notify the user to try again.

7. Get All Categories
* Description: Verify that all product categories can be retrieved from the backend.
* Steps:
   * Send a GET request to the endpoint for retrieving all categories.
* Expected Result: The response should include a list of all categories.

8. Get All Orders
* Description: Verify that all orders can be retrieved from the backend.
* Steps:
   * Send a GET request to the endpoint for retrieving all orders.
* Expected Result: The response should include a list of all orders with their details.

9. Get Order by User
* Description: Verify that a user can retrieve their own orders.
* Steps:
   * Log in as a user.
   * Send a GET request to the endpoint for retrieving orders by user.
* Expected Result: The response should include a list of orders associated with the logged-in user.

10. Delete Order by User
* Description: Verify that a user can delete an order.
* Steps:
   * Log in as a user.
   * Send a DELETE request to the endpoint for deleting an order.
   * Include the order ID in the URL.
* Expected Result: The specified order should be deleted, and the response should confirm the deletion.

11. Delete Order by Item for User
* Description: Verify that a user can delete a specific item from their order.
* Steps:
   * Log in as a user.
   * Send a DELETE request to the endpoint for deleting an item from an order.
   * Include the order ID and item ID in the URL.
* Expected Result: The specified item should be removed from the order, and the response should confirm the removal.


