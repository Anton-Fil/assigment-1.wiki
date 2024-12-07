## Git Usage in the Project

The **Storage Control App** development process heavily relied on Git for version control, collaboration, and artifact management. Below is an overview of how Git was used throughout the project:

### 1. **Artifact Management**
Git was utilized to manage the generation and storage of key project artifacts:
- **Documentation**: 
  - Generated using Dokka and committed to the repository for easy access.
- **Code Coverage Report**:
  - Created using JaCoCo and included as part of the project's test suite.
- **License Report**:
  - Generated via the Gradle License Report plugin and tracked for compliance purposes.
- **Executable JAR**:
  - Built using Gradle and committed to the repository for deployment.

### 2. **Issues**
- GitHub Issues were used to track tasks, bugs, and enhancements during the development process.

### 3. **Branches**
- Branching was used to separate feature development, bug fixes, and experimental changes:
  - **Main Branch**: Contains the stable, production-ready code.
  - **Feature Branches**: Used for implementing new features.
  - **Bugfix Branches**: Dedicated to resolving specific issues.

### 4. **Wiki**
- The GitHub Wiki served as the primary source of documentation for the project.
- Key sections included:
  - Project Overview
  - Explanation of APIs, utilities, and menu system
  - Testing methodologies
  - Plugin usage

### 5. **README**
- The `README.md` file provided an overview of the project, including:
  - Introduction and features.
  - Instructions for setup and usage.
  - Links to additional resources, such as the Wiki and test reports.

---

### Benefits of Using Git
- **Collaboration**: Enabled smooth collaboration and tracking of changes across different branches and contributors.
- **Artifact Versioning**: Ensured that important artifacts like documentation and reports were versioned and accessible.
- **Transparency**: Issues and branches made the development process clear and traceable.
- **Centralized Knowledge**: The Wiki and README served as comprehensive resources for developers and users.

---

Git played a vital role in maintaining the organization, efficiency, and traceability of the project development process.