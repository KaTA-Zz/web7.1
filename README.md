# CD Cart Application

Jakarta EE 8 web application for managing a CD shopping cart.

## Features

- Browse CD catalog
- Add items to cart
- View and manage shopping cart
- Checkout process

## Technologies Used

- Jakarta EE 8
- Servlets and JSP
- JSTL
- Maven
- Tomcat 9

## Local Development

### Prerequisites

- Java 8 or higher
- Maven 3.6+
- Docker (optional)

### Build and Run

```bash
mvn clean package
# Deploy ch07cart.war to Tomcat
```

### Using Docker

```bash
# Build and run with Docker
docker build -t cd-cart-app .
docker run -p 8080:8080 cd-cart-app

# Or use Docker Compose
docker-compose up --build
```

## Deployment to Render

1. Push your code to GitHub
2. Connect your GitHub repository to Render
3. Create a new Web Service on Render
4. Use the following settings:
   - Build Command: `docker build -t cd-cart-app .`
   - Start Command: `docker run -p $PORT:8080 cd-cart-app`
   - Or simply let Render auto-detect the Dockerfile

## Environment Variables

- `JAVA_OPTS`: JVM options (default: `-Djava.awt.headless=true -Dfile.encoding=UTF-8 -server -Xms512m -Xmx1024m`)

## Project Structure

```
src/
├── main/
│   ├── java/com/mycompany/chap7/
│   │   ├── controller/          # Servlets
│   │   ├── model/              # Data models
│   │   └── util/               # Utilities
│   ├── resources/              # Configuration files
│   └── webapp/                 # Web content (JSP, HTML, CSS)
└── target/                     # Build output
```
