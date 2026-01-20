## Decorator Design Pattern

A structural pattern that lets you dynamically add new behaviors to an object without altering its original class or affecting other objects from the same class.

#### Note: This offers a flexible alternative to inheritance

### Why you need decorator?

If we are adding new behavior using inheritance, then Class Explosion happens. 

### Coffee Machine Design

```
public interface ICoffee {
    string GetDesc();
    double GetCost():
}

public class Americano : ICoffee {
    public string GetDesc() => "Americano";

    public double GetCost() => 120;
}

public class Espresso : ICoffee {
    public string GetDesc() => "Espresso";

    public double GetCost() => 100;
}
```

```
public abstract class CoffeeDecorator: ICoffee {
    protected ICoffee _coffee;

    protected CoffeeDecorator(ICoffee coffee) {
        this._coffee = coffee
    }

    public string GetDesc() {
        return this._coffee.GetDesc();
    }

    public double GetCost() {
        return this._coffee.GetCost();
    }
}
```

```
public class Milk: CoffeeDecorator {
    public Milk(ICoffee coffee): base(coffee) {}

    public override string GetDesc() {
        return this._coffee.GetDesc() + " ,Milk";
    }

    public override double GetCost() {
        return this._coffee.GetCost + 20;
    }
}

public class Sugar: CoffeeDecorator {
    public Sugar(ICoffee coffee): base(coffee) {}

    public override string GetDesc() {
        return this._coffee.GetDesc() + " ,Sugar"; 
    }

    public override double GetCost() {
        return this._coffee.GetCost() + 10;
    }
}
```

```
class Program {
    public static void Main() {
        ICoffee coffee = new Espresso();
        coffee = new Milk(coffee);
        coffee = new Sugar(coffee);
    }
}
```