The `AutoManageTransactionAttribute` will ensure that if the controller implements `IHaveSession` or `IHaveReadOnlySession` (see below), a transaction is begun for the controller session prior to a controller action being invoked.

After the action has been invoked, it will then ensure that the transaction is either committed if no exception was thrown by the action, or rolled back.

If you have registered an `AutoManageTransactionAttribute` in the global filters collection, there may be times when you may want to manually manage the transaction so it is easy to opt out per action:

```csharp
[AutoManageTransaction(AutoManageTransaction = false)] // will affect all methods in the controller
public class CustomerController : MicroLiteApiController { ... }
```

or per controller:

```csharp
[AutoManageTransaction(AutoManageTransaction = false)] // will only affect individual methods
public HttpResponseMessage Edit(int id, Model model) { ... }
```

_`IHaveSession` or `IHaveReadOnlySession` can be implemented either directly or buy inheriting from `MicroLiteApiController` or `MicroLiteReadOnlyApiController`_.