## Observer Design Pattern

We have two object in this pattern
- Observable
- Observer

Observable (Subject) maintains a list of its dependents called Observers (subscribers). The observable automatically notifies the observer on any state change. 

### Notify me as soon as a Product becomes available on amazon
```
public interface IObserver {
    void update()
}

public interface ISubject {
    void Add(IObserver observer);

    void Remove(IObserver observer);

    void NotifySubscribers();
}
```

```
public class Product: ISubject {
    private readonly List<IObserver> _observers = new();

    public string Name {get; }
    public bool IsAvailable {get; private set;}

    public Product(string name) {
        this.Name = name;
        this.IsAvailable = false;
    }

    public void Add(IObserver observer) {
        this._observers.Add(observer);
    }

    public void Remove(IObserver observer) {
        this._observers.Remove(observer);
    }

    public void MakeAvailable() {
        if (this.IsAvailable) return;

        this.IsAvailable = true;
        NotifySubscribers();
    }

    public void NotifySubscribers() {
        foreach (var observer in this._observers) {
            observer.update(this);
        }
    }
}
```

```
public class Customer: IObserver {
    public string Email {get; }

    public Customer(string email) {
        this.Email = email;
    }

    public void Update(Product product) {
        Console.WriteLine($"{product.name} is now available");
    }
}
```