#Tests

## Testing Overview

Testing is a critical part of the **Storage Control App** development process to ensure the application functions reliably and meets its requirements. The testing strategy includes unit tests to verify individual components and integration tests to ensure seamless interaction between modules.

### Objectives of Testing
- Validate core functionalities, such as adding, updating, and deleting products and orders.
- Ensure that input validation mechanisms, like price and category checks, work correctly.
- Verify that the application performs consistently under various scenarios.

### Testing Tools
- **JUnit 5**: Used for writing and executing unit tests.
- **Gradle Test Reports**: Automatically generates detailed reports for all executed tests.
- **Manual Testing**: Complementary manual tests were conducted for edge cases and UI behavior.

### Benefits of Testing
- Improved application stability by identifying and fixing bugs early.
- Reduced risks of introducing regressions when adding new features.
- Confidence in the application’s ability to handle real-world scenarios.

## Unit Testing

Unit testing ensures that individual components of the **Storage Control App** work as expected. Below is a detailed breakdown of the tested features and functionalities.

### Tested Features

#### **Product Management**
1. **Core Product Operations**:
   - Adding, updating, and deleting products from the inventory.
   - Listing all products and filtering products by criteria (e.g., category, price).
   - Sorting products based on predefined fields.
2. **Validation**:
   - Ensuring that product attributes, such as price, size, and category, meet the required standards.
   - Validating the existence of product IDs.

#### **Order Management**
1. **Core Order Operations**:
   - Creating new orders, updating existing ones, and deleting orders.
   - Changing the status of an order (e.g., active, inactive).
   - Calculating the total cost of products in an order.
2. **Order-Product Relationship**:
   - Adding products to orders and removing them.
   - Listing all products within a specific order.
   - Checking product availability for orders.
3. **Validation**:
   - Ensuring that order IDs and statuses are valid.
   - Checking if an order contains valid products.

#### **Utilities**
- Validating user input, such as numeric values (e.g., price, size) and string-based categories.
- Ensuring search and sorting criteria are valid for both products and orders.
- Supporting dynamic category validation.

#### **Serialization**
- Verifying the correctness of saving and loading operations using **XMLSerializer**:
  - Ensuring products and orders are properly serialized into XML format.
  - Validating deserialized data matches the original input.


## Integration Testing

Integration testing in the **Storage Control App** focuses on verifying the interaction between different modules and components to ensure they work together as expected.

### Key Objectives
- Test the interaction between **ProductAPI** and **OrderAPI** for consistency.
- Validate that utility functions properly support API operations, such as input validation and sorting.
- Ensure menu options trigger the appropriate actions and handle edge cases correctly.

### Tested Interactions
1. **ProductAPI and OrderAPI**:
   - Adding a product and assigning it to an order.
   - Removing a product and ensuring it no longer appears in any associated orders.
   - Updating orders after modifying related product details.

2. **Menu System**:
   - Ensuring menu actions, such as adding or listing products and orders, trigger the correct API calls.
   - Handling invalid inputs gracefully without crashing the application.

3. **Utilities**:
   - Verifying that validation utilities correctly enforce rules for price, size, and category across API calls.
   - Checking that sorting and filtering operations produce consistent results.

### Summary
- Integration tests focus on the primary workflows of the application, ensuring seamless interaction between components.
- These tests provide confidence that the system behaves correctly during typical usage scenarios.