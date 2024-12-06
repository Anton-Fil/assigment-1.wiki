# Explanation of Functions

## API

### ProductAPI

The **ProductAPI** is responsible for managing product-related operations. Below is the comprehensive list of methods it provides:

#### Core Product Management
- **addProduct(product: Product)**  
  Adds a new product to the inventory.

- **updateProduct(id: Int, updatedProduct: Product)**  
  Updates the details of an existing product.

- **deleteProduct(id: Int)**  
  Removes a product from the inventory.

- **listAllProduct()**  
  Lists all products in the inventory.

#### Product Validation
- **checkIsValidProductID(id: Int)**  
  Validates whether the provided product ID exists.

- **checkIsValidNotStoredProductID(id: Int)**  
  Checks if the given product ID corresponds to a product not yet stored.

#### Searching and Sorting
- **listProductByCriteria(criteria: String)**  
  Lists products based on the specified criteria (e.g., category, price).

- **sortProduct()**  
  Sorts the product list based on default settings.

- **sortProductByCategory()**  
  Sorts products by category.

- **searchByCriteria(criteria: String)**  
  Searches for products matching the given criteria.

#### Category and Criterion Handling
- **readValidCategoryForProduct()**  
  Reads and validates a product category input.

- **isValidCriterionForProduct(criteria: String)**  
  Checks if a given criterion is valid for product operations.

#### Additional Utilities
- **showProduct(id: Int)**  
  Displays the details of a specific product.

- **showProductByOrder(orderId: Int)**  
  Lists all products associated with a specific order.

- **countProductSumPriceInOrder(orderId: Int)**  
  Calculates the total price of products in a specific order.

- **numberOfProduct()**  
  Returns the total number of products in the inventory.

- **numberOfOrderedProduct()**  
  Counts the number of products currently assigned to orders.

- **numberOfNotOrderedProduct()**  
  Counts the products not yet assigned to any order.

#### Data Handling
- **saveProduct()**  
  Saves product data to a file.

- **loadProduct()**  
  Loads product data from a file.:

### OrderAPI

The **OrderAPI** handles operations related to managing orders. Below is the comprehensive list of methods it provides:

#### Core Order Management
- **addOrder(order: Order)**  
  Adds a new order to the system.

- **updateOrder(id: Int, updatedOrder: Order)**  
  Updates the details of an existing order.

- **deleteOrder(id: Int)**  
  Removes an order from the system.

- **listAllOrder()**  
  Lists all orders in the system.

#### Order Validation
- **checkIsOrderValidID(id: Int)**  
  Validates whether the provided order ID exists.

- **checkAreNumberOrder()**  
  Ensures that the order number is valid.

#### Searching and Sorting
- **listOrderByCriteria(criteria: String)**  
  Lists orders based on the specified criteria (e.g., date, total price).

- **sortOrder()**  
  Sorts the list of orders based on default settings.

- **sortOrderByCategory()**  
  Sorts orders by category.

- **readValidCriterionForOrderSearch(criteria: String)**  
  Validates and processes criteria for searching orders.

#### Status Management
- **makeOrderActive(id: Int)**  
  Marks an order as active.

- **makeOrderInactive(id: Int)**  
  Marks an order as inactive.

#### Associated Products
- **addProductToOrder(orderId: Int, productId: Int)**  
  Adds a product to an existing order.

- **deleteProductFromOrder(orderId: Int, productId: Int)**  
  Removes a product from an existing order.

- **deleteAllProductsFromOrder(orderId: Int)**  
  Removes all products associated with a specific order.

#### Reporting
- **showOrder(id: Int)**  
  Displays the details of a specific order.

- **showOrderActive()**  
  Lists all active orders.

- **showOrderInactive()**  
  Lists all inactive orders.

- **showProductByOrder(orderId: Int)**  
  Lists products associated with a specific order.

- **countProductSumPriceInOrder(orderId: Int)**  
  Calculates the total price of products in an order.

#### Statistics
- **numberOfOrder()**  
  Returns the total number of orders in the system.

- **numberOfActiveOrder()**  
  Counts the number of active orders.

- **numberOfInactiveOrder()**  
  Counts the number of inactive orders.

#### Data Handling
- **saveOrder()**  
  Saves order data to a file.

- **loadOrder()**  
  Loads order data from a file.

### Utilities

The **Utilities** package provides helper functions and validation logic used across the application. These functions streamline the core operations of the app, such as data validation, category handling, and input formatting. Here's an overview of its main components:

#### 1. **Data Validation**
This module ensures the integrity of user input and data processing by:
- Validating product attributes such as price, size, and category.
- Checking the availability of product IDs, order IDs, and their statuses.
- Ensuring input meets specific criteria for categories and search operations.

#### 2. **Input Processing**
Handles user input and converts it into usable formats for the application, including:
- Reading numerical values (e.g., `readDouble`, `readInt`).
- Validating and formatting string inputs.

#### 3. **Category and Criteria Handling**
Provides utilities for working with categories and search criteria:
- Ensures the validity of search criteria for both products and orders.
- Supports dynamic category validation for new and existing data.

#### 4. **Data Formatting**
Formats lists and data for user-friendly presentation:
- Converts internal data structures into readable strings.
- Prepares output for display in menus and reports.

#### 5. **Stock and Inventory Management**
Includes utilities for managing and checking stock levels:
- Validates product availability for orders.
- Tracks quantities and provides stock-related statistics.

The **Utilities** package acts as a backbone for the application, supporting seamless data handling and ensuring that operations are executed correctly and efficiently.