## Strategy Design Pattern

This is a behavioral design pattern defines a family of interchangeable algorithms, encapsulate each one in its own class <br>
and switch between them at runtime without changing the client code which uses them.

#### Tip: This pattern is mostly used in cases where two child classes require creating common functionality which the base class doesn't require


### Wrong Design
```
public enum PaymentType {
    CreditCard, 
    UPI
}

public class PaymentService {
    public void Pay(PaymentType paymentType, decimal amount) {
        switch (paymentType) {
            case PaymentType.CreditCard:
                Console.WriteLine($"Paid {decimal} using Credit Card");
                break;

            case PaymentType.UPI:
                Console.WriteLine($"Paid {decimal} using UPI");
                break;

            default: 
                throw new NotSupportedException();
        }
    }
}
```

Issues with the above approach are 

* PaymentType is tightly coupled with Service class. Every new payment type requires modifying the service class
* Violates Open-Closed Principle

### Correct Approach

```
public interface IPaymentStrategy {
    void Pay(decimal amount)
}
```

```
public class CreditCardPayment : IPaymentStrategy {
    public void Pay(decimal amount) {
        Console.WriteLine($"Paid {decimal} using Credit Card");
    }
}

public class UPIPayment : IPaymentStrategy {
    public void Pay(decimal amount) {
        Console.WriteLine($"Paid {decimal} using UPI");
    }
}
``` 

```
public class PaymentService {
    private IPaymentStrategy _paymentStrategy;

    public PaymentService(IPaymentStrategy paymentStrategy) {
        this._paymentStrategy = paymentStrategy;
    }

    public void Pay(decimal amount) {
        this._paymentStrategy.Pay(amount);
    }
}
```

### Qn. Cant we use inheritance instead of the above pattern?

```
public abstract class PaymentService
{
    public abstract void Pay(decimal amount);
}
```

```
public class CreditCardPaymentService : PaymentService
{
    public override void Pay(decimal amount)
    {
        Console.WriteLine($"Paid {amount} using Credit Card");
    }
}

public class UpiPaymentService : PaymentService
{
    public override void Pay(decimal amount)
    {
        Console.WriteLine($"Paid {amount} using UPI");
    }
}
```

There are multiple issues with this approach

* Runtime switching is not possible
* Tight Coupling between parent and child
