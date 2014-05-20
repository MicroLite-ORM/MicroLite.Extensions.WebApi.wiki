The `ValidateModelStateAttribute` validates the model state in a request and returns a HTTP 400 Bad Request if it is invalid, it saves having to wrap all your methods with `if (ModelState.IsValid())`.

There are times when you may want to opt out individual actions:

    [ValidateModelState(SkipValidation = true)] // will only affect individual methods
    public HttpResponseMessage Edit(int id, Model model) { ... }
