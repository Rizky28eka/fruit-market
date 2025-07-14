# Fruit Market Hub: Real-time Trading Platform

**Real-time fruit trading platform.**

## Project Overview

A web application designed to facilitate real-time trading of fruits, connecting buyers and sellers through a dynamic and interactive platform. This project aims to provide a centralized marketplace for efficient fruit exchange.

## Problem Statement

Traditional fruit trading often lacks real-time communication and a centralized platform, leading to inefficiencies in price discovery, transaction speed, and overall market transparency. Buyers and sellers struggle to connect efficiently and access up-to-date market information.

## Target Users / Use Cases

*   **Fruit Vendors**: To list available fruits, update stock, manage orders, and track sales in real-time.
*   **Buyers**: To browse available fruits, place orders, track real-time market changes, and communicate directly with vendors.
*   **Market Administrators**: To oversee transactions, manage user accounts, and ensure smooth operation of the platform.

## Tech Stack

*   **Node.js**: JavaScript runtime environment for server-side logic.
*   **Express.js**: Fast, unopinionated, minimalist web framework for Node.js, used for building the RESTful API.
*   **EJS (Embedded JavaScript)**: Templating engine used for rendering dynamic HTML views on the server-side.
*   **Socket.IO**: A JavaScript library for real-time web applications, enabling bidirectional communication between web clients and servers.
*   **MySQL**: A popular open-source relational database management system used for storing application data.

## Methodology / Workflow

The project follows a Model-View-Controller (MVC) architectural pattern, separating concerns for better maintainability, scalability, and testability. Database interactions are handled through dedicated helper functions, ensuring data integrity and security. Real-time communication, a core feature, is managed efficiently via WebSockets using Socket.IO.

## Project Structure

```
fruit_market_node/
├───app.js                  # Main application entry point, configures Express and middleware.
├───fruit_market_app.sql    # Database schema definition and initial seed data for MySQL.
├───package.json            # Project metadata and dependency declarations.
├───README.md               # Project documentation (this file).
├───bin/
│   └───www                 # Server startup script, sets up port and starts the HTTP server.
├───config/
│   └───default.json        # Application configuration settings (e.g., database credentials).
├───controllers/
│   ├───login_controller.js # Handles user authentication logic, including login and session management.
│   └───socket_controller.js# Manages WebSocket connections and real-time events for market updates.
├───helpers/
│   ├───db_helpers.js       # Utility functions for database operations and queries.
│   └───helpers.js          # General utility functions used across the application.
├───public/
│   ├───img/                # Static image assets for the application.
│   ├───stylesheets/
│   │   └───style.css       # Custom CSS stylesheets for application styling.
├───routes/
│   ├───index.js            # Defines main application routes (e.g., home page, dashboard).
│   └───users.js            # Defines user-related routes (e.g., user profile, registration).
└───views/
    ├───error.ejs           # EJS template for displaying error pages.
    └───index.ejs           # Main EJS template for the application's landing or dashboard page.
```

## Key Features

*   **User Authentication**: Secure login system for both vendors and buyers.
*   **Real-time Market Updates**: Instantaneous updates on fruit availability and prices using Socket.IO.
*   **Database Integration**: Persistent storage and retrieval of fruit listings, user profiles, and transaction data.
*   **MVC Architecture**: Clean separation of concerns for organized and maintainable codebase.
*   **Dynamic Content Rendering**: Utilizes EJS templates to generate dynamic HTML content based on server-side data.

## Data Source & Preprocessing

The application uses a MySQL database to store all persistent data. The `fruit_market_app.sql` file contains the complete database schema, including tables for users, fruits, and potentially transactions. This file also includes initial data to populate the database for development and testing purposes. Data is directly consumed from and written to the database without complex preprocessing steps within the application logic.

## Challenges & Solutions

*   **Real-time Data Synchronization**: Ensuring all connected clients receive immediate updates on market changes was a key challenge. This was addressed by implementing Socket.IO, which provides a robust and efficient way to handle bidirectional, event-based communication.
*   **Database Integration and Management**: Connecting the Node.js application to MySQL and performing CRUD operations securely and efficiently required careful handling. Custom `db_helpers.js` functions were developed to abstract database interactions, promoting reusability and preventing SQL injection vulnerabilities.
*   **User Authentication and Session Management**: Implementing a secure login system and managing user sessions across different requests was crucial. This was achieved by leveraging Express.js middleware and appropriate session management techniques to protect user data and control access.

## Model Performance / Evaluation Metrics

This project is a web application focused on real-time data exchange and does not involve machine learning models. Therefore, traditional "Model Performance" metrics are not applicable. Application performance would typically be evaluated based on:

*   **Server Response Times**: Latency for API requests and page loads.
*   **Database Query Efficiency**: Speed of data retrieval and storage operations.
*   **Real-time Update Latency**: How quickly market updates are propagated to all connected clients.
*   **Scalability**: Ability to handle an increasing number of concurrent users and data.

## Results & Impact

The Fruit Market Hub successfully delivers a streamlined and efficient platform for fruit trading. It significantly reduces communication overhead, enables faster transactions, and provides a centralized, accessible marketplace. The real-time updates enhance transparency and allow users to make informed decisions quickly, ultimately improving the overall efficiency of fruit exchange.

## Demo / Screenshots

(Placeholder: Add screenshots of the application in action or a link to a live demo here once available. This section will visually showcase the user interface, key features, and real-time updates.)

## Future Improvements

*   **Comprehensive User Dashboards**: Develop personalized dashboards for vendors (to manage listings, view sales) and buyers (to track orders, manage preferences).
*   **Search and Filtering**: Implement advanced search and filtering capabilities for fruit listings based on type, price, quantity, and vendor.
*   **Payment Gateway Integration**: Integrate a secure payment gateway to facilitate seamless and direct transactions within the platform.
*   **Enhanced Security**: Further strengthen security measures, including password hashing, robust input validation, and protection against common web vulnerabilities.
*   **Admin Panel**: Develop a dedicated administrative panel for managing users, listings, and overall platform settings.
*   **Unit and Integration Tests**: Implement a comprehensive suite of tests to ensure code quality, stability, and prevent regressions.
*   **Notifications**: Add real-time notifications for new orders, price changes, or stock updates.

## Lessons Learned

*   **Architectural Design**: The importance of adopting a well-defined architectural pattern (MVC) for building scalable and maintainable web applications.
*   **Real-time Communication**: Gained practical experience in implementing and managing real-time data flow using WebSockets (Socket.IO) for dynamic user experiences.
*   **Database Management**: Deepened understanding of efficient and secure database integration, including schema design and query optimization.
*   **Authentication & Authorization**: Learned best practices for implementing secure user authentication and managing access control within a web application.
*   **Error Handling**: The necessity of robust error handling and logging for debugging and maintaining application stability.

## Installation & Setup Guide

To get a local copy of the project up and running, follow these steps:

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/rizky28eka/fruit_market_node.git
    cd fruit_market_node
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

3.  **Database Setup**:
    *   Ensure MySQL is installed and running on your system.
    *   Create a new MySQL database (e.g., `fruit_market_db`).
    *   Import the `fruit_market_app.sql` file into your new database. You can do this via a MySQL client (like MySQL Workbench, phpMyAdmin) or from the command line:
        ```bash
        mysql -u your_username -p fruit_market_db < fruit_market_app.sql
        ```
        (Replace `your_username` with your MySQL username and enter your password when prompted.)
    *   Update the database connection details in `config/default.json` to match your MySQL setup. You might want to create a `config/development.json` file for local overrides to avoid committing sensitive information.

4.  **Run the application**:
    ```bash
    npm start
    ```
    The application should now be running on `http://localhost:3000` (or the port specified in `bin/www`).

## Credits / Acknowledgments

*   Developed by [rizky28eka](https://github.com/rizky28eka)
*   Special thanks to all open-source libraries and communities that made this project possible.