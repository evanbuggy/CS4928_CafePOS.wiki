We have split our cafe POS into 4 layers:
* Presentation (UI)
* Application
* Infrastructure
* Domain

Each layer is its own package, so it helps us to realise each layer's role in our system and where corresponding features belong.

<img alt="UML_cafepos" src="https://github.com/user-attachments/assets/57f6dd04-a7ea-45f7-810d-1fcd6f0fe021" />
If you're just looking at this UML of the project it can seem very noisy, so I will do a walkthrough of the project's structure.

# Presentation (UI)

Our UI package is for classes that are for handling I/O and calling application services. Our CLI class handles I/O for us and calls `OrderController`. `OrderController` is the controller in MVC and is responsible for operating on business logic through our infrastructure classes and application classes. 

# Application

Our Application package is for classes that operate and call on business logic dictated by the user's inputs. Having these be separate from domain classes is very useful to us as we can develop and extend our system's features and capabilities without worrying about coupling with business logic.

# Infrastructure

Our infrastructure package is for classes that provide integration with external systems. In a larger scale system, these classes' purposes would be to allow our distributed services to communicate with each other.

# Domain

Our domain package is where we keep everything integral to the workings of our cafe POS system. It contains important value classes, factories for object creation and other important mechanisms for these classes to be able to function.