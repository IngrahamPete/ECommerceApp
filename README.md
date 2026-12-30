# Android shopping app

A Kotlin and Jetpack Compose project that separates the shopping screens from the code that requests product, cart and order data. The quickest way to review the architecture is to follow a product request from the home screen to the network layer.

## How the catalogue loads

```text
HomeViewModel → GetProductUseCase → ProductRepository
                                           |
                                  ProductRepositoryImp
                                           |
                                     NetworkService
```

1. [HomeViewModel](app/src/main/java/com/pete/ecommerceapp/ui/feature/home/HomeViewModel.kt) requests featured products, popular products and categories. It checks whether all three collections are empty before choosing the error state.
2. [GetProductUseCase](domain/src/main/java/com/pete/domain/di/usecase/GetProductUseCase.kt) passes the category to the domain repository interface. The view model does not have to build an HTTP request.
3. [ProductRepositoryImp](data/src/main/java/com/pete/data/di/repository/ProductRepositoryImp.kt) delegates to the network service. [NetworkServiceImp](data/src/main/java/com/pete/data/di/network/NetworkServiceImp.kt) implements the HTTP calls with Ktor.
4. [EcommerceApp](app/src/main/java/com/pete/ecommerceapp/EcommerceApp.kt) wires the app, domain and data modules together using Koin.

## Other code paths

- [Navigation](app/src/main/java/com/pete/ecommerceapp/MainActivity.kt) connects sign-in, registration, home, cart, address, product details, summary, profile and orders.
- [CartViewModel](app/src/main/java/com/pete/ecommerceapp/ui/feature/cart/CartViewModel.kt) covers fetching items, changing quantities and removing an item.
- [NetworkService](domain/src/main/java/com/pete/domain/di/network/NetworkService.kt) defines the product, cart, user and order operations the client expects.

## Build and inspect

Open the repository root in Android Studio with JDK 17 and Android SDK 35. Use an API 33 or newer emulator. Sync the Gradle project before running the app.

```sh
sh gradlew :app:assembleDebug
```

On Windows, run `gradlew.bat :app:assembleDebug`. The Gradle wrapper selects the project’s Gradle version.

A successful build verifies compilation. It does not establish that a backend is running. Inspect the [network module](data/src/main/java/com/pete/data/di/networkModule.kt) and service implementation before using the client. Only use an authorized test backend with disposable accounts and sample data.

## Manual checks with a test backend

| Check | What to look for |
| --- | --- |
| Load the catalogue | The view model distinguishes an empty response from a nonempty product or category list. |
| Open product details | The selected item matches the one shown on the previous screen. |
| Change the cart | The displayed quantity and summary agree after reloading the cart. |
| Remove an item | The removed product stays absent after returning to the screen. |

These are review steps for the Android client. No production order processing or payment integration is claimed.
