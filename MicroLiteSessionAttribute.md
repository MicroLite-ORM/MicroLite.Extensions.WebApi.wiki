The `MicroLiteSessionAttribute` will ensure that if the controller implements `IHaveSession` or `IHaveReadOnlySession` (see below), a new `ISession` or `IReadOnlySession` will be opened and assigned to the `Session` property of the controller.

After the action has been invoked, it will then ensure that the session is property disposed.

If you use an IOC container to manage sessions, then you do not need to use the `MicroLiteSessionAttribute`.

_`IHaveSession` or `IHaveReadOnlySession` can be implemented either directly or buy inheriting from `MicroLiteApiController` or `MicroLiteReadOnlyApiController`_.