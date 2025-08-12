OOP Concepts Implemented:

Inheritance: The Stock class extends the base class Asset to reuse and extend common asset features.

Polymorphism: The show() function is declared virtual in Asset and overridden in Stock for customized display behavior.

Encapsulation: Core data members are declared private or protected and accessed through public getter and setter methods.

Dynamic Memory Allocation: Asset objects are created using pointers with new and deallocated with delete for efficient memory management.

Features:

Add multiple stock entries to the portfolio

Calculate future selling value based on a user-defined profit percentage

Display detailed stock information, including quantity, purchase price, and current value

Compute and show the total projected selling value of all holdings

Clear separation of logic and data using OOP principles for better maintainability

How It Works:
The program prompts the user to enter stock details such as symbol, quantity, and purchase price. Using the given profit percentage, it calculates the predicted selling price and overall profit. The portfolio is stored dynamically, and details can be displayed at any time during program execution.

Learning Outcomes
This project reinforces the use of class hierarchies, virtual functions, data encapsulation, and dynamic allocation in C++. It also emphasizes clean coding practices and modular design, making the code easy to extend—for example, to include other asset types, persistent storage, or sorting/filtering features.

This system serves as a foundation for more advanced investment management applications, bridging core programming skills with real-world financial modeling.

