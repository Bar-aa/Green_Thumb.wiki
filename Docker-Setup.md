## Docker Compose Configuration
````version: '3.8'
services:
  app:
    build: .
    ports:
      - "4400:4400"
    environment:
      DATABASE_HOST: host.docker.internal  # This allows the 'app' service to connect to MySQL on the host
      DATABASE_USER: root  # MySQL username
      DATABASE_PASSWORD: ''  # MySQL password
      DATABASE: greenthumb  # MySQL database name
    depends_on:
     - mysql  # Specifies that 'app' service depends on 'mysql' service

  mysql:
    image: mysql:5.7
    environment:
     MYSQL_ROOT_PASSWORD: root  # Password for the root user of MySQL
      MYSQL_DATABASE: greenthumb  # Name of the initial database to be created
    ports:
      - "3307:3306"  # Port mapping for MySQL service
    volumes:
     - ./data:/var/lib/mysql  # Mounts the ./data directory on the host to /var/lib/mysql in the container
````

### Explanation
The above Docker Compose configuration defines two services: app for the Node.js application and mysql for the MySQL database. It sets up ports for external access, environment variables for database connection details, and volumes for persistent data storage.

## Usage Instructions
### Build and Start Containers:
docker-compose up --build
### Access Your Application:
Once containers are running, access your Node.js application at http://localhost:4400.
## Integration at Home
To use Docker in a home environment, ensure your network configuration allows traffic on ports 4400 (Node.js app) and 3307 (MySQL), and consider security practices such as firewall rules and access controls.