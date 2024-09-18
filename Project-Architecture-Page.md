### Frontend Architecture:
1. component based architecture using react.
2. Redux for state management ( Cart, Authentication, Product Listing ).
3. UI state management session / local storage.

### Backend Architecture: 
1. Restful API's with experss.
2. MVC pattern: separate models for Users, Products, Orders.
3. Token based authentication using JWT.
4. MongoDB for managing products, orders, users.

### Database Structure:
1. Products collection: Product details, price, stock, images.
2. Users collection: user profiles, encrypted passwords, addresses.
3. Orders collection: order details, user references, payment status. 

### System Design:
1. Load balancers for backend scaling.
2. MongoDB clusters for database scaling.
3. AWS S3 for image hosting( if necessary).