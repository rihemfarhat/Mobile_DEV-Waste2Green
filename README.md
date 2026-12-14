# Waste2Green

Waste2Green is a Flutter application focused on reducing food waste. It includes a mobile/web app and a Node.js API backed by MongoDB.

## Features

Waste2Green brings together people who want to give food waste a second use. The app includes buyer and seller screens, with an Express API for accounts and listings.

### Accounts and profiles

- Register and sign in with an account.
- View a profile and adjust account settings.
- Store an authentication token locally between app sessions.
- Access a password reset screen; email delivery needs to be connected to a service.

### Browse and sell

- Browse food and reusable organic waste categories, with item details such as price and quantity.
- Create a listing with a title, price, quantity, location, type, and image URL.
- Manage your store listings, including editing and deleting posts.
- The API supports creating, listing, updating, and deleting announcements.

### Cart and orders

- Add items to a cart, review its contents, and continue to checkout.
- Enter delivery/contact details and review order information.
- View order history and an order tracking screen with order progress stages.
- A payment screen is included; completing payments requires valid Stripe configuration and a working payment backend.

### Location and rewards

- Use address search and map/location selection screens to provide a location for a listing or delivery.
- Explore a rewards screen with reward claim interactions.

Some shopping, rewards, and order screens are currently UI prototypes or use sample data. Their end-to-end behavior depends on API integration and service configuration; see [App configuration](#app-configuration).

## Technology stack

- Flutter and Dart
- Node.js, Express, and MongoDB
- JWT authentication

## Requirements

- Flutter SDK with a Dart version compatible with `^3.5.4`
- Node.js and npm
- A local MongoDB instance or another accessible MongoDB deployment

## Run the API

From the `backend` directory, install dependencies:

```bash
npm install
```

Copy `.env.example` to `.env` and update the values for your environment. Set `JWT_SECRET` to a private, randomly generated string.

Start the API in development mode:

```bash
npm run dev
```

The API listens on port `5000` by default. Visit `/` to check that it is running. MongoDB must be available at the address configured by `MONGO_URI`.

## Run the Flutter app

From the project root, install dependencies and launch the app:

```bash
flutter pub get
flutter run
```

To run on a specific target, use `flutter run -d chrome` for the web, or select an emulator or device listed by `flutter devices`.

## App configuration

Before using network features, set the API URL in the relevant Flutter services for your environment. On a phone or emulator, `localhost` usually does not refer to the computer hosting the API. Configure Stripe and map service keys if you enable those features.

## Repository notes

Do not publish `.env` files or private keys. `.gitignore` excludes dependencies (`node_modules`, `.dart_tool`) and build outputs. Lockfiles such as `pubspec.lock` and `package-lock.json` are kept to help reproduce dependency versions.
