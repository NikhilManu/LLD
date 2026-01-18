## LLD 

It mainly focuses on classes, interface and logic within a system.

Goal is to
- To write clean code
- Code should be flexible and maintainable
- Code should be easy to test


There are three categories to this 
- Creational
- Structural
- Behavioral


### Creational

* It controls the object creation.
* Various types of creational patterns are there
    * Singleton
    * Builder 
    * Factory
    * Abstract Factory
    * Object Pool
    * Prototype

### Structural

* It focuses on, how different classes are arranged together so that a bigger problem can be solved.
* Various patterns are
    * Decorator 
    * Proxy
    * Composite
    * Adapter
    * Bridge
    * Facade
    * Flyweight

### Behavioral

* It focuses on, how different objects interact with each other.
* Various patterns are
    * State
    * Strategy
    * Observer
    * Chain of Responsibility
    * Template
    * Iterator
    * Interpreter
    * Command
    * Visitor
    * Mediator
    * Memento
    * Null Object


## Has-a and is-a Relationship

### is-a Relationship

* This is nothing but an inheritance.
* Eg: Vehicle <-- is-a -- Bike

### has-a Relationship

* Shows a link between two objects
* Eg: School has students, Library has books

The link is called Association. Association has two parts
- Aggregation (Weak Relationship)
- Composition (Strong Relationship)

#### Weak Relationship

* Existence of one object is not dependent on other

Eg: Library has books. Here both are independent on each other, if books are present the library can still exist and vice - versa

Representation: Library <:>--- Books (Hollow diamond with a line)


```
class Library {
    List<Book> books;
}

```

#### Strong Relationship

* Existence of one object is dependent on another.

Eg: House has Rooms. Here rooms existence depends on House, if house doesnt exist, room also will not exist

Representation: House <>--- Rooms (Filled diamond with a line)


```
class House {
    List<Room> rooms;

    public House() {
        rooms = new ArrayList();
        rooms.Add(new Room("Living Room"));
        rooms.Add(new Room("Bedroom"));
    }
}

```




