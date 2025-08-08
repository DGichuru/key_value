# Hands-On Lab: Introduction to Key-Value Store with Redis

This lab introduces the **Key-Value Store** NoSQL data model using **Redis**, an in-memory data structure store. You will be required to install Redis using Docker, perform CRUD operations, and apply the model to cache product data for an e-commerce platform. The lab takes 30–60 minutes.

## Prerequisites

- **Docker**: Install Docker Desktop (Windows/Mac) or Docker (Linux) from [https://www.docker.com/get-started](https://www.docker.com/get-started).
- Basic command-line knowledge.
- Text editor (e.g., VS Code) for viewing sample data.

## Lab Objectives

- Install and configure Redis using Docker.
- Perform Create, Read, Update, Delete (CRUD) operations.
- Apply Redis to cache product data for an e-commerce scenario.

## 1. Setup Instructions

### Step 1: Install Docker

- Download and install Docker from the link above.
- Verify installation:

  ```bash
  docker --version

  ```

### Step 2: Pull and Run Redis Docker Image

- Open a terminal and run the following command to pull the Redis version 7.2.4:

  ```bash
  docker pull redis:7.2.4
  ``` 

- Run the Redis container, exposing port 6379:

  ```bash
    docker run -d --name keyvalue_lab -p 6379:6379 redis:7.2.4
    ```

- Verify that Redis is running:

  ```bash   
  docker ps
  ```

- You should see the Redis container listed with the status "Up". 

![Alt text](screenshots/docker_running.png "Redis Running in Docker")

### Step 3: Connect Redis CLI

- Open a new terminal window and connect to the Redis CLI:

  ```bash
  docker exec -it keyvalue_lab redis-cli
  ```

- Test Connection:

  ```bash
  ping

  ```

![Alt text](screenshots/Pong.png "Redis Pong Response")

## 2. Basic CRUD Operations

### Step 1: Create Key-Value Pairs

- Set a key-value pair:

  ```bash
  set product:1 '{"name": "Laptop", "price": 999.99, "stock": 50}'
  ```

- Add another product:  

  ```bash   
    set product:2 '{"name": "Smartphone", "price": 499.99, "stock": 100}'
    ```

- Read the value:

  ```bash
  get product:1
  ```

![Alt text](screenshots/read_value.png "Read Product Value")

- Update the stock of the first product :

  ```bash   
    set product:1 '{"name": "Laptop", "price": 999.99, "stock": 45}'
    ```

- Read the updated value:

    ```bash
    get product:1
    ```

- Delete a product:

  ```bash
  del product:2
  ```

- Verify deletion:

  ```bash
    get product:2
    ```

![Alt text](screenshots/crud_operations.png "CRUD Operations in Redis")

## 3. Applying Redis for Caching

- In a real-world scenario, you can use Redis to cache frequently accessed data, such as product information in an e-commerce application. This reduces database load and speeds up data retrieval.
- Cache the product with 1-hour expiration:

  ```bash
  SETEX product:3 3600 "{\"id\":3,\"name\":\"Tablet\",\"price\":299.99,\"stock\":75}"
  ```

- Retrieve the cached product:

  ```bash
    get product:3
    ```

- Verify expiration:

    ```bash
    KEYS product:*
    ```

![Alt text](screenshots/caching.png "Caching Product Data in Redis")

## 4. Collaborative Exercise

- Daniel Ndungu - Wrote setup instructions and Docker configuration.
- Joy Mathenge - Developed CRUD operations and caching examples.
- Marvin Okero - Created screenshots and documentation formatting.







