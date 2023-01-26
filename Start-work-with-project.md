1. [Main setup](#Main-setup)
2. [Application configuration](#Application-configuration)
3. [Automated Data Initialization](#Automated-Data-Initialization)
4. [Endpoints](#Endpoints)

***

# Main setup
1. To run this project, you need to make sure you have the following components installed:
   * Some kind of IDE e.g. IntelliJ IDEA Ultimate ([download here](https://www.jetbrains.com/idea/download/#section=windows))
   * JDK 17 ([installation guide](https://docs.oracle.com/en/java/javase/17/install/overview-jdk-installation.html#GUID-8677A77F-231A-40F7-98B9-1FD0B48C346A))
   * Apache Maven ([download here](https://maven.apache.org/download.cgi), [installation guide](https://maven.apache.org/install.html))
   * PostgreSQL ([installation guide](https://www.guru99.com/download-install-postgresql.html))
   * Docker ([installation guide](https://docs.docker.com/desktop/install/windows-install/))

# Application configuration
   * Build app:
     ``` mvn clean package ```
   * Run application in Docker
     ``` docker-compose up ```

You will be connected to default access port: http://localhost:6868

# You are ready to go!
To test application functionality it`s better to use [Postman](https://www.postman.com/downloads/), where you can send API requests to controllers end-points and get responses.

List of available end-points:

GET: /movie-characters/random - returns info about random character from db
GET: /movie-characters/by-name - returns list of characters that contains given name part

