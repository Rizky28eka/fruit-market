# Fruit Market - A Flutter-Based Online Marketplace

A vibrant online fruit marketplace.

## Project Overview

Fruit Market is a feature-rich, cross-platform mobile application developed using Flutter. It serves as a comprehensive online marketplace connecting fruit vendors with customers. The platform facilitates seamless browsing, purchasing, and delivery of fresh fruits. The application is designed with a clean, user-friendly interface and is equipped with robust features for an enhanced user experience.

## Problem Statement

The traditional method of purchasing fruits often involves time-consuming visits to crowded markets, with limited options and a lack of transparency in pricing and quality. This project aims to address these challenges by providing a convenient and efficient online platform for buying fresh fruits. The application streamlines the entire process, from browsing and ordering to payment and delivery, offering a superior alternative to conventional fruit shopping.

## Target Users / Use Cases

- **Customers**: Individuals seeking a convenient way to purchase fresh fruits online.
- **Vendors**: Fruit sellers looking to expand their reach and manage their sales efficiently.
- **Delivery Personnel**: Riders responsible for delivering orders to customers.

## Tech Stack

- **Flutter**: For building a cross-platform mobile application with a single codebase.
- **Dart**: The programming language used for developing the Flutter application.
- **Google Maps API**: For location-based services, including address selection and delivery tracking.
- **Socket.IO**: For real-time communication between the application and the server.
- **HTTP**: For making API requests to the backend server.

`#flutter`, `#dart`, `#ecommerce`, `#mobile-app`, `#marketplace`

## Methodology / Workflow

The project follows a modular approach, with separate modules for different user roles (customer, vendor, and delivery personnel). The development process involves:

1. **UI/UX Design**: Creating intuitive and visually appealing user interfaces.
2. **Frontend Development**: Implementing the user interfaces and application logic using Flutter.
3. **Backend Integration**: Connecting the application to the backend server for data management.
4. **Testing and Debugging**: Ensuring the application is free of bugs and performs as expected.

## Project Structure

The project is organized into the following directories:

- `lib/`: Contains the main application code.
  - `common/`: Includes common utilities, such as color extensions and service calls.
  - `common_widgets/`: Contains reusable widgets used throughout the application.
  - `screen/`: Includes the different screens of the application, organized by user role.
- `assets/`: Contains the application's assets, such as images and fonts.

## Key Features

- **User Authentication**: Secure login and registration for all user roles.
- **Product Browsing**: A comprehensive list of fruits with detailed information.
- **Shopping Cart**: A fully functional shopping cart for adding and managing items.
- **Checkout and Payment**: A seamless checkout process with multiple payment options.
- **Order Tracking**: Real-time order tracking for customers.
- **Vendor Dashboard**: A dedicated dashboard for vendors to manage their products and orders.
- **Delivery Management**: A system for delivery personnel to manage their assigned deliveries.

## Data Source & Preprocessing

The application relies on a backend server for data, which is accessed through a RESTful API. The data is preprocessed and validated on the server before being sent to the application.

## Challenges & Solutions

- **State Management**: Managing the application's state across different screens and user roles was a key challenge. This was addressed by using a combination of `StatefulWidget` and `SharedPreferences` for local data persistence.
- **Real-time Communication**: Implementing real-time features, such as order tracking, required a robust solution. This was achieved by using Socket.IO for real-time communication between the application and the server.

## Model Performance / Evaluation Metrics

As this is a marketplace application, traditional model performance metrics are not applicable. The application's performance is evaluated based on user feedback, bug reports, and overall user engagement.

## Results & Impact

The Fruit Market application provides a modern and efficient solution for buying and selling fruits online. It has the potential to revolutionize the way people shop for fruits, offering a more convenient and enjoyable experience.

## Demo / Screenshots

<p align="center">
  <img src="assets/img/splash_bottom.png" width="250" alt="Splash Screen">
  <img src="assets/img/login_img.png" width="250" alt="Login Screen">
  <img src="assets/img/f1.png" width="250" alt="Home Screen">
</p>

## Future Improvements

- **Push Notifications**: Implementing push notifications to keep users informed about their orders and other important updates.
- **In-app Chat**: Adding an in-app chat feature to facilitate communication between customers and vendors.
- **Advanced Analytics**: Integrating advanced analytics to provide vendors with insights into their sales and customer behavior.

## Lessons Learned

- **Importance of a Clean Architecture**: A well-organized project structure is crucial for maintaining and scaling a large application.
- **The Power of Flutter**: Flutter's cross-platform capabilities and rich set of widgets make it an excellent choice for building beautiful and performant mobile applications.

## Installation & Setup Guide

1. **Clone the repository**:
   ```bash
   git clone https://github.com/rizky28eka/fruit_market_flutter.git
   ```
2. **Install dependencies**:
   ```bash
   flutter pub get
   ```
3. **Run the application**:
   ```bash
   flutter run
   ```

## Credits / Acknowledgments

- This project was developed by [Rizky Eka](https://github.com/rizky28eka).
- The design was inspired by various online marketplaces.
- Design Reference: [Fruit Market - Online Delivery App UI kit](https://www.behance.net/gallery/115391773/Fruit-Market-Online-Delivery-App-UI-kit)
- A special thanks to the Flutter community for their valuable resources and support.