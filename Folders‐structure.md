## clear-money-src/api :

**`dist`:** Contains the compiled output files generated from the source code. Typically, this directory is not version-controlled and is generated during the build process.

- **`configuration`:** Contains configuration files used in the production environment.
- **`controllers`:** Contains controllers responsible for handling incoming requests and returning responses.
- **`core`:** Contains core modules, abstracts, decorators, DTOs (Data Transfer Objects), entities, and enums.
  - **`abstracts`:** Contains abstract classes providing common functionality for other modules.
    - **`auth-services`:** Contains abstract classes related to authentication services.
    - **`data-services`:** Contains abstract classes related to data services.
  - **`decorators`:** Contains decorators used to enhance the functionality of classes or methods.
  - **`dtos`:** Contains DTOs used for transferring data between layers of the application.
    - **`requestDtos`:** Contains DTOs representing incoming request data.
    - **`responseDtos`:** Contains DTOs representing outgoing response data.
  - **`entities`:** Contains entity classes representing database models or business objects.
    - **`coreEntities`:** Contains core entity classes used throughout the application.
  - **`enums`:** Contains enum types used in the application.
- **`error-handling`:** Contains error handling modules.
  - **`filters`:** Contains filters for handling errors and exceptions.
- **`frameworks`:** Contains modules related to frameworks or third-party integrations.
  - **`auth-services`:** Contains modules related to authentication services.
    - **`firebase`:** Contains modules for integrating with Firebase authentication.
  - **`database-services`:** Contains modules related to database services.
    - **`mongo`:** Contains modules for interacting with MongoDB databases.
      - **`models`:** Contains database model definitions for MongoDB.
- **`middlewares`:** Contains middleware modules used in request processing pipelines.
- **`services`:** Contains service modules responsible for business logic and data manipulation.
  - **`auth-services`:** Contains modules related to authentication services.
  - **`data-services`:** Contains modules related to data services.
- **`use-cases`:** Contains use-case modules representing application use cases or business processes.
  - **`auth`:** Contains use-case modules related to authentication.
  - **`category`:** Contains use-case modules related to managing categories.
  - **`daily-expense`:** Contains use-case modules related to managing daily expenses.
  - **`financial-transaction`:** Contains use-case modules related to financial transactions.
  - **`goal`:** Contains use-case modules related to setting and tracking financial goals.
  - **`user`:** Contains use-case modules related to user management.

**`src`:** Contains the source code files of the application.

**`test`:** Contains test files used for testing the application.

## clear-money-src/client :

**`public`:** Contains static files that will be served directly by the web server, such as HTML files, images, and fonts.

**`src`:** Contains the source code files of the application.

- **`assets`:** Contains static assets such as images used in the application.
  - **`images`:** Contains image files used in the application.
  
- **`components`:** Contains reusable UI components used throughout the application.

- **`context`:** Contains context providers and consumers used for managing global state in the application.

- **`features`:** Contains feature modules representing different sections or functionalities of the application.

  - **`auth`:** Contains modules related to authentication.
    - **`components`:** Contains authentication-related UI components.
    - **`helpers`:** Contains helper functions for authentication.
    - **`pages`:** Contains pages related to authentication.
    - **`schemas`:** Contains JSON schemas for validating authentication data.

  - **`categories`:** Contains modules related to managing categories.
    - **`pages`:** Contains pages related to managing categories.

  - **`dailyExpenses`:** Contains modules related to managing daily expenses.
    - **`pages`:** Contains pages related to managing daily expenses.

  - **`dashboard`:** Contains modules related to the dashboard.
    - **`components`:** Contains dashboard-related UI components.
    - **`helpers`:** Contains helper functions for the dashboard.
    - **`pages`:** Contains pages related to the dashboard.

  - **`expenses`:** Contains modules related to managing expenses.
    - **`pages`:** Contains pages related to managing expenses.

  - **`goals`:** Contains modules related to setting and tracking financial goals.
    - **`pages`:** Contains pages related to setting and tracking financial goals.

  - **`revenues`:** Contains modules related to managing revenues.
    - **`pages`:** Contains pages related to managing revenues.

- **`guards`:** Contains route guards used for protecting routes and controlling access to certain pages or components.

- **`HOCs`:** Contains Higher Order Components (HOCs) used for adding additional functionality to existing components.

- **`layouts`:** Contains layout components used for organizing the overall structure of the application.

- **`utils`:** Contains utility functions and helper modules used throughout the application.
