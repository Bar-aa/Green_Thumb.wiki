## Dockerfile
The Dockerfile defines the environment for our Node.js application within a Docker container. Below is a simplified version of our Dockerfile:
````
# Use the official Node.js image
FROM node:14

# Set working directory
WORKDIR /usr/src/app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Bundle app source
COPY . .

# Expose the port your app runs on
EXPOSE 4400

# Command to run your app
CMD ["node", "index.js"]
````
### Overview
The Dockerfile specifies how our Node.js application is built and configured in a Docker container. It starts with the official Node.js base image, sets the working directory, installs dependencies, copies application code, exposes the necessary port, and defines the command to start the application.

### Next Steps
Explore the [[Docker Compose Configuration](https://github.com/Bar-aa/Green_Thumb/wiki/Docker-Setup#docker-compose-configuration)] for details on configuring multiple containers with docker-compose.yml.

## Docker Compose Configuration
````version: '3.8'

services:
  app:
    build: .
    ports:
      - "4400:4400"
    environment:
      DATABASE_HOST: mysql
      DATABASE_USER: root
      DATABASE_PASSWORD: 'root'
      DATABASE: greenthumb
    depends_on:
      - mysql

  mysql:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: 'root'
      MYSQL_DATABASE: greenthumb
      MYSQL_ROOT_HOST: '%'
    ports:

      - "3307:3306"
    volumes:
      - ./data:/var/lib/mysql  # Persist MySQL data
      - ./DataBase/greenthumb.sql:/docker-entrypoint-initdb.d/greenthumb.sql  # Initialize database with SQL file
````

### Explanation
The above Docker Compose configuration defines two services: app for the Node.js application and mysql for the MySQL database. It sets up ports for external access, environment variables for database connection details, and volumes for persistent data storage.

## Usage Instructions
### Build and Start Containers:
`docker-compose build`

`docker-compose up`

You have to wait for the mysql to been read, so if the app stoped, try to run the app after one minute from docker desktop.

****Or you can use:****

`docker-compose up mysql -d`

`docker-compose up app -d`

### Access Your Application:
Once containers are running, access your Node.js application at http://localhost:4400.
## Integration at Home
To use Docker in a home environment, ensure your network configuration allows traffic on ports 4400 (Node.js app) and 3307 (MySQL), and consider security practices such as firewall rules and access controls.