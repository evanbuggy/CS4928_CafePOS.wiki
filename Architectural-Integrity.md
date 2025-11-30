We have split our cafe POS into 4 layers:
* Presentation (UI)
* Application
* Infrastructure
* Domain

Each layer is its own package, so it helps us to realise each layer's role in our system and where corresponding features belong.

<img alt="UML_cafepos" src="https://github.com/user-attachments/assets/57f6dd04-a7ea-45f7-810d-1fcd6f0fe021" />
If you're just looking at this UML of the project it can seem very noisy, so I will do a walkthrough of the project's structure.

# Presentation (UI)

Our UI package is for classes that are strictly for handling I/O