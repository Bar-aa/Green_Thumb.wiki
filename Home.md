# Project Overview
GreenThumb is a platform designed to promote urban gardening, sustainable living, and community-driven food production. It serves as a hub for individuals, communities, and organizations to collaborate, share knowledge, and access resources related to urban gardening and sustainable living practices.
#  Architecture
## Layered Architecture
### Separation of Concerns:
Middleware: Middleware for athunrcation and athrization

Routes: Routes (/Green_Thumb/...) define endpoints and route requests to appropriate controllers or services based on the URL path.

Services: Services encapsulate business logic and interact with persistence layers. They ensure that the application remains cohesive and that business rules are enforced uniformly.

Persistence: Persistence layers (persistence folder) handle database interactions and encapsulate database-specific operations, ensuring separation between data access and business logic.

Validation: Validation ensures incoming data meets specified criteria, improving data quality and security.

### Scalability and Maintainability:
Layered architectures facilitate easier scaling and maintenance. Each layer can be independently modified or replaced without affecting others, allowing for flexibility in adapting to changes in requirements or technology.
### Enhanced Testability:
By separating concerns, each layer can be unit tested more effectively. For instance, services can be tested with mock data without needing to access the database directly.
# Libraries
## Express.js:
Express.js is used as the web application framework to handle routing, middleware, and HTTP requests.
It's lightweight, fast, and well-suited for building APIs with Node.js. The middleware ecosystem simplifies handling requests and responses.
## Cors:
Cors middleware allows cross-origin resource sharing, essential for handling requests from different origins.
It enables your API to securely interact with client-side applications hosted on different domains.
## Body-parser:
Body-parser middleware parses incoming request bodies in a middleware before handlers.
It simplifies parsing of incoming request bodies and URL-encoded forms.
## Express-validator:
Express-validator provides middleware for validating and sanitizing request data.
It ensures incoming data conforms to specified constraints before processing, enhancing data integrity and security.
## jsonwebtoken:
jsonwebtoken is used for generating and verifying JSON web tokens (JWT) for user authentication.
It provides secure authentication and authorization mechanisms, essential for protecting API endpoints.
## MySQL:
It enables efficient database operations like CRUD (Create, Read, Update, Delete) necessary for storing and retrieving application data. It's good for our application because of relationships.

# Tools
## Postman:
Postman is used for testing and documenting APIs.
It facilitates API testing, debugging, and documentation. Allows for easy creation and sharing of API collections for collaborative development.
## Docker:
Docker is integral to our project's infrastructure due to its ability to enhance portability, ensure consistency across development and production environments, and streamline deployment processes. By encapsulating our application and its dependencies into containers.