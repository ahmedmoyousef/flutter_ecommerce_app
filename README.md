# Flutter E-commerce App

A learning-focused Flutter e-commerce application that demonstrates how to structure a shopping experience while managing state with Bloc and Cubit.

## Overview
- Showcases product listing, details, and cart flows in Flutter.
- Applies Bloc/Cubit for predictable and testable state management.
- Serves as a practical sandbox for experimenting with Flutter architecture patterns.

## Getting Started
1. Ensure you have the latest stable Flutter SDK installed (`flutter doctor`).
2. Fetch dependencies:
   ```bash
   flutter pub get
   ```
3. Run the application on an emulator or connected device:
   ```bash
   flutter run
   ```

## State Management
Bloc and Cubit drive the feature modules in this app. Each UI component reacts to stream-based states, keeping business logic out of the presentation layer. Review the `lib/` directory to see how blocs and cubits coordinate actions such as loading products, updating the cart, and handling checkout.

## Learning Goals
- Practice structuring a Flutter e-commerce project with reusable widgets.
- Explore Bloc/Cubit patterns in real-world scenarios.
- Build confidence in separating UI concerns from domain logic.

Happy experimenting!
