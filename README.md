<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Fruit Market: fruit shop with customer

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](#tech-stack)
[![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)](#tech-stack)

Fruit Market sells fruit online. Customers browse the catalogue, keep favourites, order and track delivery; admins manage categories, items, prices and orders; couriers handle their assignments. A Node.js and MySQL API with Socket.IO pushes order updates in real time.

**Product form:** a full-stack project, a Flutter app (`fruit_market_flutter`) with three roles and an Express API (`fruit_market_node`) on MySQL. It runs locally; there is no hosted version.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Many local fruit sellers have no online channel, and customers cannot see stock or delivery status. This project builds the three sides of a small delivery shop, the customer, the admin and the courier, on one API.

## Features

**Customers**
- Sign up with country code and OTP, login and profile.
- Fruit catalogue, favourites and cart.
- Orders with history and status tracking.
- Addresses and payment cards.

**Admin and courier**
- Admin dashboard to manage categories, items, prices, users and orders.
- Courier screens for assigned deliveries.

**Server**
- Express REST API on MySQL, with the schema in `fruit_market_app.sql`.
- Socket.IO for real-time order status.

## Architecture

```mermaid
flowchart LR
    C["Customer app"] --> API["Express API<br/>Node.js"]
    A["Admin screens"] --> API
    K["Courier screens"] --> API
    API --> DB[("MySQL")]
    API -- "Socket.IO" --> C
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `^3.6.0`) |
| Network | http, Socket.IO client |
| On-device storage | shared_preferences |
| Interface | intl, cached_network_image, fl_chart |
| Device features | image_picker, geolocator |
| Back end | Node.js, Express, Socket.IO |
| Database | MySQL |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A learning project that runs locally. Payment methods are shown but not processed, and the API has no deployment setup.

## Getting started

### Requirements

- Flutter 3.27 or a later 3.x release (Dart SDK `^3.6.0`)
- Node.js LTS and a MySQL server for the API.

### Run

```bash
git clone https://github.com/Rizky28eka/fruit-market.git
cd fruit-market/fruit_market_flutter
flutter pub get
flutter run
```

Start the API first: in `fruit_market_node`, run `npm install`, import `fruit_market_app.sql` into a MySQL database, set the connection in `config/default.json`, then `npm start`. The app calls `http://localhost:3003` (`lib/common/globs.dart`); use your machine's IP when running on a phone.

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
