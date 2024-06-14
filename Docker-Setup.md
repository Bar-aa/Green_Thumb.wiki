## Docker Compose Configuration
````version: '3.8'````
````services:````
  ````app:````
    ````build: .````
    ````ports:````
      ````- "4400:4400"````
    ````environment:````
      ````DATABASE_HOST: mysql````
      ````DATABASE_USER: root````
      ````DATABASE_PASSWORD: ''````
      ````DATABASE: greenthumb````
    ````depends_on:````
      ````- mysql````

  ````mysql:````
    ````image: mysql:5.7````
    ````environment:````
      ````MYSQL_ROOT_PASSWORD: root````
      ````MYSQL_DATABASE: greenthumb````
    ````ports:````
      ````- "3307:3306"````
    ````volumes:````
      ````- ./data:/var/lib/mysql  # Persist MySQL data````
### Explanation
The above Docker Compose configuration defines two services: app for the Node.js application and mysql for the MySQL database. It sets up ports for external access, environment variables for database connection details, and volumes for persistent data storage.

## Usage Instructions
### Build and Start Containers:
docker-compose up --build
### Access Your Application:
Once containers are running, access your Node.js application at http://localhost:4400.
## Integration at Home
To use Docker in a home environment, ensure your network configuration allows traffic on ports 4400 (Node.js app) and 3307 (MySQL), and consider security practices such as firewall rules and access controls.