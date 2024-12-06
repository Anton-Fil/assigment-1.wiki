# Project Architecture

The **Storage Control App** follows a modular architecture, dividing the functionality into distinct components. Each component is responsible for specific tasks, ensuring a clear separation of concerns and maintainability.

## Components

### 1. API
- **ProductAPI**: Handles product-related operations, such as adding, updating, and deleting products.
- **OrderAPI**: Manages orders, including creation, updating, and availability checks.

### 2. Serialization
- **XMLSerializer**: Saves and loads data in XML format, ensuring data persistence and compatibility.

### 3. Menus
- **Main Menu**: Acts as the entry point for the application, providing navigation to other menus.
- **Submenus**: Allow users to manage products and orders.

### 4. Utilities
- Includes data validation methods (e.g., price, size, category).
- Provides utility functions for formatting and data presentation.

## Data Flow

The application processes data in the following way:
1. User interacts with the **Main Menu** to select an action.
2. Corresponding API or menu is called.
3. Data is processed (e.g., added, updated, or searched).
4. Results are saved or displayed using **XMLSerializer** or printed to the user interface.

## Visual Diagram

Below is a schematic representation of the architecture:

```plaintext
           [Main Menu]
                |
        -------------------
        |                 |
   [ProductAPI]     [OrderAPI]
        |                 |
   [Utilities]       [Utilities]
        |                 |
  [XMLSerializer]   [XMLSerializer]