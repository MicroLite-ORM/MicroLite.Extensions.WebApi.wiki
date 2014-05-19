The AutoManageTransactionAttribute will ensure that a transaction is begun for the session prior to a controller action being called, if the controller inherits from `MicroLiteApiController`/`MicroLiteReadOnlyApiController` or implements `IHaveSession`/`IHaveReadOnlySession`.

It will then ensure that the transaction is either rolled back or committed depending on whether the action results in an exception being thrown or not.

There are times when you may want to manually manage the transaction so it is easy to opt out per action:

```csharp
[AutoManageTransaction(AutoManageTransaction = false)] // will affect all methods in the controller
public class CustomerController : MicroLiteApiController { ... }
```

or per controller:

```csharp
[AutoManageTransaction(AutoManageTransaction = false)] // will only affect individual methods
public HttpResponseMessage Edit(int id, Model model) { ... }
```