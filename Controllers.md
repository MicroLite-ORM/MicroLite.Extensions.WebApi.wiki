As mentioned above, the extension works around the `IHaveSession` or `IHaveReadOnlySession` interfaces which are defined in the MicroLite.Infrastructure namespace. You can implement the interface in 2 ways, either directly:

```csharp
public class CustomerApiController : ApiController, ISession
```

Or by inheriting from the base controllers supplied in the extension:

```csharp
public class CustomerApiController : MicroLiteApiController // or MicroLiteReadOnlyApiController
```

The extension also includes a `MicroLiteApiController<T>` class which provides the basic CRUD methods with minimal code (_the example below is based upon all action filters being registered - hence the lack of if not null & model state validation code_):

```csharp
public class CustomerApiController : MicroLiteApiController<Customer, int>
{
    public HttpResponseMessage Delete(int id)
    {
        return this.DeleteEntityResponse(id);
    }

    public HttpResponseMessage Get(int id)
    {
        return this.GetEntityResponse(id);
    }

    public HttpResponseMessage Post(Customer entity)
    {
        return this.PostEntityResponse(entity);
    }

    public HttpResponseMessage Put(int id, Customer entity)
    {
        return this.PutEntityResponse(id, entity);
    }
}
```

The functionality is always opt-in, in order to utilise it you simply create a public method with a return type of `HttpResponseMessage` and call the relevant protected method supplied by the base class.

The approach makes it easy for you to specify which behaviour you want in a particular controller and also works with the WebApi help page project.