The `AutoManageTransactionAttribute` will ensure that a transaction is begun for the session provided to a controller if it inherits from `MicroLiteController`/`MicroLiteReadOnlyController` or implements `IHaveAsyncSession`/`IHaveAsyncReadOnlySession` (.NET 4.5 + WebApi 2) `IHaveSession`/`IHaveReadOnlySession` (.NET 4.0 + WebApi) prior to an action being called. It will then ensure that the transaction is either rolled back or committed depending on whether the action results in an exception being thrown or not.

After the action has been invoked, it will then ensure that the transaction is either committed if no exception was thrown by the action, or rolled back.

If you have registered an `AutoManageTransactionAttribute` in the global filters collection, there may be times when you may want to manually manage the transaction so it is easy to opt out per action:

```csharp
// Will affect all methods in the controller
[AutoManageTransaction(AutoManageTransaction = false)]
public class CustomerController : MicroLiteApiController { ... }
```

or per controller:

```csharp
// Will only affect individual methods
[AutoManageTransaction(AutoManageTransaction = false)]
public HttpResponseMessage Edit(int id, Model model) { ... }
```