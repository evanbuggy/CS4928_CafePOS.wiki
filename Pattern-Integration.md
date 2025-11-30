# Model View Controller (MVC)

In our cafe POS, the class `OrderController` acts as our controller. It dictates application services but does not handle I/O. This class communicates with services via infrastructure such as `OrderRepository` and `CatalogRepository`. The view is our CLI. The CLI operates only on a static `OrderController`. While we want both of these classes to stay away from any domain logic when possible to avoid coupling, The user can create some value classes like pricing policies and payment strategies in our CLI that are passed as arguments to our controller which are then passed as arguments to our application classes. The rest of our cafe POS can be defined as our model.

# Event Bus

You can see an event bus working on our `OrderController` in our event wiring demo. We are able to get the `Wiring` class to work, but we have hardcoded our controller in our demos due to refactoring.

# State

You can see the state pattern working in our demos, with the Finite State Machine being unable to transition between certain states, for example, we can't go to the prepare state from a new state since we still have to pay for our order.

# Adapter

You can see the adapter pattern working in our demos. It takes the legacy printer as an argument and reformats a string input in its print method allowing it to be passed to the legacy printer.

# Composite and Iterator

Using our CLI, you can create a menu to display a possible list of items available at the cafe. There are many different ways you could create a menu and there is support for creating submenus. How this works is via the composite pattern and iterator pattern, which allows us to create a hierarchy of menu items. We extended the functionality of this menu system by creating `MenuCreator` which encapsulates menu creation and use. It can generate a menu based on the contents of a catalog. A menu can show an item's name, ID or recipe, price and if it's suitable for vegetarians. 

# Command

We use the command pattern in our system to enable macros, like "shortcuts". While we have not integrated it into our CLI, we can showcase it via our demos. This pattern is an application service that can be used to make quick predefined operations. Rather than manually creating orders and adding items to them, we can define the behaviour in a `Command` class. We pass commands along our with `OrderService` class in slots set in our `Remote` object.

We were able to create our own `Command` class in the form of `AddProductFromCatalogCommand`. We were also able to extend the functionality of the `PayOrderCommand` class by adding support for `PricingService`. In this demo you can also see the undo operations working as they remove the last item added to the order.