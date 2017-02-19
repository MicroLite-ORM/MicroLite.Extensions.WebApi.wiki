## Getting Started

In order to use the WebApi extension for the MicroLite ORM framework, you need to reference it in your solution. The easiest way to do this is install it via NuGet (if you are unfamiliar with NuGet, it's a package manager for Visual Studio - visit [nuget.org](http://www.nuget.org/) for more information).

    Install-Package MicroLite.Extensions.WebApi

## Configuring the Extension

In the `WebApiConfig` class in the `App_Start` folder of your WebApi project, register the action filter(s) (_only add the ones you want based upon the behaviour they introduce_):

    public static void Register(HttpConfiguration config)
    {
        ...

        // Add the MicroLite filters in the following order (for the ones you choose to use)
        config.Filters.Add(new ValidateModelNotNullAttribute());
        config.Filters.Add(new ValidateModelStateAttribute());
        config.Filters.Add(new AutoManageTransactionAttribute());
    }

See the following pages for further details about the attributes:

* [ValidateModelNotNullAttribute](https://github.com/TrevorPilley/MicroLite.Extensions.WebApi/wiki/ValidateModelNotNullAttribute)
* [ValidateModelStateAttribute](https://github.com/TrevorPilley/MicroLite.Extensions.WebApi/wiki/ValidateModelStateAttribute)
* [AutoManageTransactionAttribute](https://github.com/TrevorPilley/MicroLite.Extensions.WebApi/wiki/AutoManageTransactionAttribute)

## Configure your Controllers

Finally, configure your controllers so that the extension can optionally manage the transaction for you.

See the [Controllers](https://github.com/TrevorPilley/MicroLite.Extensions.WebApi/wiki/Controllers) page for further details.

## OData Support

The WebApi extension also provides support for OData queries, see the [OData](https://github.com/TrevorPilley/MicroLite.Extensions.WebApi/wiki/OData) page for further details.

Also, check out the [WebApi](http://microliteorm.wordpress.com/tag/WebApi/) tag on the MicroLite Blog.