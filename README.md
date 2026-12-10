# shopping_app

Flutter store app on Firebase: sign up and sign in, browse a product catalogue, search, add to
cart, save addresses, place orders and follow them. Includes an admin side for uploading products
and moving orders along.

Built against Dart 2.7 (Flutter 2.x). 34 Dart files, about 2,300 lines. Android and iOS.

## Screenshots

_No screenshots in the repo yet._ <!-- Add 3-5 screenshots here: drag them into the GitHub editor, or commit them under docs/screenshots/ and link them. -->

## What the app does

**Store**
- Sign up, sign in, sign out
- Home with a staggered product grid, search, product page
- Cart with per-item quantity and a running total
- Address book: add and pick a delivery address
- Place order, my orders, order details

**Admin**
- Separate admin sign-in
- Upload products with images (`Admin/uploadItems.dart`)
- The order-management screens behind it (`adminShiftOrders`, `adminOrderCard`,
  `adminOrderDetails`) are still stubs

## Architecture

```
lib/
  Authentication/  sign in, sign up, auth checks
  Store/           storehome, product_page, cart, search
  Orders/          placeOrder, myOrders, OrderDetailsPage
  Address/         addAddress, address
  Admin/           adminLogin, uploadItems, adminShiftOrders, adminOrderCard, adminOrderDetails
  Counters/        cart item counter, book quantity, total money, change address
  Models/          item.dart, address.dart
  Config/          config.dart - Firestore collection names and shared fields
  DialogBox/       error and loading dialogs
  Widgets/         app bar, text field, order card, search box, loading widget, drawer
```

- **State:** `provider` with the `Counters/` notifiers for cart and totals.
- **Backend:** Firebase - `firebase_auth` for accounts, `cloud_firestore` for the catalogue, carts,
  addresses and orders, `firebase_storage` for product images. Collection names live in
  `lib/Config/config.dart`.
- **Images:** `image_picker` to pick a product photo, `image` to compress it before upload.

## What I built

<!-- One or two lines here on what you wrote yourself versus what came from the client
     (designs, backend, content) or a starter template. -->

## Running it

```bash
flutter pub get
flutter run
```

Targets Dart `>=2.7.0 <3.0.0` (Flutter 2.x). It needs a Firebase project with Authentication,
Cloud Firestore and Storage enabled, plus that project's own `google-services.json` in
`android/app/`.

## Tests

No tests yet: there is no `test/` folder.
