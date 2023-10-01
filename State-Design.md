Here is a diagram of how State design patterns should be constructed.

![State](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e8/State_Design_Pattern_UML_Class_Diagram.svg/940px-State_Design_Pattern_UML_Class_Diagram.svg.png)The State Design Pattern is a behavioral design pattern that allows an object to alter its behavior when its internal state changes. It encapsulates various states as separate classes and delegates the behavior to these classes based on the current state. This pattern promotes cleaner and more maintainable code by reducing complex conditional statements and ensuring that each state class is responsible for its specific behavior. Objects can seamlessly transition between states by changing their internal state object. This design pattern is particularly useful in scenarios where an object's behavior needs to change dynamically in response to changing conditions or inputs, enhancing code flexibility and readability.

![Turnstyle](https://mairsturnstile.com/wp-content/uploads/2022/02/automatic-ticketing-turnstile.jpg)


Click Here for a Code Demo I created for a Dice Game --> [State](https://github.com/addzeta/Design-Patterns/tree/master/State)

It helps to form the basic building blocks for more detailed Games/Applications.


