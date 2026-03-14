# How to Run This Project (Simplified)

This project is fully containerized. You don't need Java, Maven, or a database installed on your machine. You only need **Docker Desktop**.

## Prerequisites
1. **Docker Desktop**: Install it from [docker.com](https://www.docker.com/products/docker-desktop).
2. **Clone the project**: Ensure you have all the files in one folder.

## Running the System

1. Open your terminal (Command Prompt, PowerShell, or Git Bash) in the project root folder (where this file is).
2. Run the following command:
   ```bash
   docker-compose up --build
   ```
3. Wait for the build to finish. It will download dependencies and compile the code inside the containers (this takes a few minutes for the first time).

## Accessing the Apps

- **Student Management App**: [http://localhost:8081](http://localhost:8081)
- **Service Registry (Dev Tool)**: [http://localhost:8761](http://localhost:8761) - Here you can see all microservices coming online.

## Troubleshooting
- If you see database errors initially, it's normal as the DBs take a few seconds to start up. The microservices will auto-restart and connect.
- To stop the system, press `Ctrl + C` in the terminal or use `docker-compose down`.
