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