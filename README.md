# Laboratory Activity No. 3 - Building a Mini Shopping Cart with StatefulWidget

**Name:** Pedro Deloso
**Activity:** Flutter Widgets: StatefulWidget and setState()

A one-screen shopping cart app (QuickCart) built with Flutter.

- Increase/decrease quantity (min 1, max 99)
- Got-it checkbox with line-through on checked items
- Live summary: Items, Got it and Total in PHP
- Add-item form with validation (name not empty, price > 0)
- Clear checked button

`CartScreen` is a `StatefulWidget` that owns the item list and calls `setState()` for every change. `CartItemTile` is a `StatelessWidget` that receives data and callbacks.

## Screenshot

![App screenshot](screenshots/app.png)

## Run

```
flutter pub get
flutter run
```
