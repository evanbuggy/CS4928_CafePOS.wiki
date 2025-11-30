# The Problem

The provided checkout infrastructure for our cafe POS (`CheckoutService`) may not be sufficient enough in the future once we start creating applications and services that need to have their business logic separate from the domain. Limitations include:
* Only supporting Products made from `ProductFactory` which means products from Catalogs are not supported.
* Only one product at a time will be able to have its receipt printed.
* No functionality in place to generate a receipt from an existing order.
* Only returns a receipt: Integrate the functionality to "checkout" (Using `PaymentStrategy`) in the same class where you have the info for how much an order costs.

# The Goal

The goal is to have:
* An `OrderCheckoutService` class that accepts `Order`, `PricingService` and `ReceiptPrinter` as arguments.
* This class would be called whenever the user of the cafe POS wants to pay for an order. Paying for an order would encapsulate:
    * Using a `PaymentStrategy` of the user's choice.
    * Printing a receipt using the provided `ReceiptPrinter`.
    * The internal operations in the `Order` class that signal to its observers that it has been paid.
* This class should ideally be called by application classes such as `OrderService`.
* The user can define different pricing policies (e.g. coupons, discounts, tax) and their values when they pay for their order.
* The receipt should show the difference these policies make.

# Challenges and Trade-Offs

The main challenge is that we are conflicting business logic with infrastructure classes. If `OrderCheckoutService` achieves its goals, it becomes much more tied to business logic than the provided `CheckoutService` and is called from the same application classes that operate on `Order` objects. While we are giving much more responsibility to this class, it could provide a cleaner and more readable way of how payments work in our POS.

The other challenge is `PricingService`. This class and its components were provided alongside `CheckoutService`. At the time, we had no implementation for what `PricingService` did, we had some minimal implementation for computing tax for the price of an order. We thought that if we were expected to be able to offer things like coupons and loyalty discounts with fixed rates, we would have to implement this into business logic as it directly affects the price of an Order. We would not be directly changing the `Order` class in any way but we would be defining these pricing policies and how they work in the domain of our project as value classes.

# The Solution

<img width="1050" height="981" alt="adr" src="https://github.com/user-attachments/assets/aaf8b8f0-687c-41db-a1ea-e6df3500dca8" />

This rough diagram was a concept for how we were to go about the challenge. The user should be able to define the pricing policies and then when they go to pay for the order, they can choose what method of payment to use. Once a user chooses their payment, a new `OrderCheckoutService` object is created in `OrderService` to print the receipt. The defined pricing policies create a `PricingService` object in an `OrderController` which is used as an argument in `OrderService` and is passed as an argument to `OrderCheckoutService`. When a user pays, the receipt is also shown. `ReceiptPrinter` is passed from `OrderService` to `OrderCheckoutService` and then the receipt gets printed.

# Conclusion

This was a difficult implementation as we were initially quite confused how to organise our code for this, but eventually we were happy with this solution we came up with. While formatting something like this was a bit tricky, required some shotgun surgery between different classes. We organised our code so that instead of the `Order` class invoking the a `PaymentStrategy`'s pay method, this new class did it instead, moving a large responsibility to a new class that was originally intended for infrastructure and printing. In the end, while a tricky decision, we were able to extend the core functionality of our domain and make further applications and services easier to develop as we kept important information about an order's price in places like private fields and arguments in application layer services.