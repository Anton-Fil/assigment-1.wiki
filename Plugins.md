## Plugins

The **Storage Control App** uses several Gradle plugins to enhance the development process, enforce coding standards, and generate useful outputs like documentation and reports. Below is an overview of the plugins used in the project.

### Plugins Used

1. **Dokka**
   - **Purpose**: Generates project documentation in formats such as HTML, Markdown, and Javadoc.
   - **Version**: 1.9.20
   - **Usage**:
     - Automatically generates KDoc-based documentation for all project classes and methods.
     - Documentation can be found in the `build/dokka` directory after execution.
   - **Command to run**:
     ```bash
     ./gradlew dokkaHtml
     ```

2. **Ktlint**
   - **Purpose**: Enforces Kotlin coding standards and ensures clean, consistent code formatting.
   - **Version**: 11.5.1
   - **Usage**:
     - Automatically identifies and fixes formatting issues in the project files.
     - Ensures adherence to the official Kotlin style guide.
   - **Command to check code**:
     ```bash
     ./gradlew ktlintCheck
     ```
   - **Command to format code**:
     ```bash
     ./gradlew ktlintFormat
     ```

3. **Gradle License Report**
   - **Purpose**: Generates a report listing all dependencies and their licenses.
   - **Version**: 2.4
   - **Usage**:
     - Produces a license report to help track and manage open-source licenses used in the project.
     - Report is saved in the `build/reports/license` directory after execution.
   - **Command to run**:
     ```bash
     ./gradlew generateLicenseReport
     ```

---

### Benefits of Plugins

- **Improved Code Quality**: Ktlint ensures that the code is consistently formatted and adheres to best practices.
- **Comprehensive Documentation**: Dokka simplifies the creation of readable documentation for developers and users.
- **License Management**: Gradle License Report makes it easy to track dependencies and ensure compliance with licensing requirements.

---

### Summary

These plugins streamline the development process, reduce manual effort, and maintain high standards for code quality and project documentation.
