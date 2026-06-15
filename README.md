# ShopEase — Flutter E-Commerce App

A full-featured cross-platform e-commerce mobile application built with Flutter and Firebase.

## Features
- Product catalog with categories and search
- Shopping cart management
- Checkout flow with address and payment
- Order tracking and history
- User authentication (email/password + Google)
- Real-time inventory via Firebase
- Dark mode support

## Tech Stack
- Flutter / Dart
- Firebase Auth
- Cloud Firestore
- Stripe (or any payment gateway)

## Getting Started

```bash
flutter pub get
flutter run
```

Add your `google-services.json` and `GoogleService-Info.plist` for Firebase.
Set up Firebase Firestore with `products`, `users`, `orders` collections.

## Project Structure
```
lib/
  main.dart
  models/
    product.dart
    cart_item.dart
    order.dart
  screens/
    home_screen.dart
    product_detail_screen.dart
    cart_screen.dart
    checkout_screen.dart
    orders_screen.dart
  services/
    firebase_service.dart
    auth_service.dart
  widgets/
    product_card.dart
    cart_badge.dart
```
