The samples below show you how you write unit tests for your durable orchestrations, activities and entities for in-process execution model.

> Please be sure to check out the [constraints](./Durable-Functions-Constraints) that apply if you haven't done so already.

## Create an `OrchestrationContextMocker` Instance

The Denomica.AzureFunctions.TestTools libraries leverage dependency injection. Your Azure Functions application should be built so that your function dependencies (represented as a service collection) can be retrieved also from your test project.

As stated in the [constraints](./Durable-Functions-Constraints), functions need to be declared as instance methods. The classes are also added as services to the service collection along with the `OrchestrationContextMocker` that you use in your tests.

Let's say you have a static class `AppServices` that defines a static method `GetServices()` that returns the services your Function App is depending on. Then in your test application, you would add an OrchestrationContextMocker as a service as shown below.

``` C#
using Microsoft.Extensions.DependencyInjection;
using Denomica.AzureFunctions.TestTools.InProcess;

var mocker = AppServices.GetServices()
    .AddOrchestrationContextMocker()
    .Services
    .BuildServiceProvider()
    .GetRequiredService<OrchestrationContextMocker>();
```

## Add Your Orchestrations and Activities

Let's say you want to test an orchestration function declared in a class called `EmailFunctions`, and that orchestration uses a sub orchestrations and activities declared in a class called `DataAccessFunctions`. Then you would modify the method above like this.

``` C#
var mocker = AppServices.GetServices()
    .AddOrchestrationContextMocker()
        .AddOrchestrationFunction<EmailFunctions>(x => x.SendEmailOrchestration)
        .AddOrchestrationFunction<DataAccessFunctions, IEnumerable<string>>(x => x.GetNewsletterSubscribersOrchestration)
        .AddActivityFunction<DataAccessFunctions, bool>(x => x.IsUnsubscribedActivity)
    .Services
    .BuildServiceProvider()
    .GetRequiredService<OrchestrationContextMocker>();
```

This assumes that the `EmailFunctions.SendEmailOrchestration` function calls the `DataAccessFunctions.GetNewsletterSubscribersOrchestration` as a suborchestration, which in turn uses the `DataAccessFunctions.IsUnsubscribedActivity` activity function.

## Create a Unit Test

So, with the information above, a unit test would look something like this.

``` C#
[TestMethod]
public async Task TestOrchestration01()
{
    var mocker = AppServices.GetServices()
        .AddOrchestrationContextMocker()
            .AddOrchestrationFunction<EmailFunctions, int>(x => x.SendEmailOrchestration)
            .AddOrchestrationFunction<DataAccessFunctions, IEnumerable<string>>(x => x.GetNewsletterSubscribersOrchestration)
            .AddActivityFunction<DataAccessFunctions, bool>(x => x.IsUnsubscribedActivity)
        .Services
        .BuildServiceProvider()
        .GetRequiredService<OrchestrationContextMocker>();
    
    var emailCount = await mocker.CallOrchestrationFunction<EmailFunctions, int>(x => x.SendEmailOrchestration);
    
    Assert.AreNotEqual(0, emailCount);
}
```

This test creates an instance of the `OrchestrationContextMocker` class and defines what other orchestrations and activities should be mocked. Then the `SendEmailOrchestration` orchestration function is called, and the results of that orchestration is checked.

## Using Custom Callbacks

Sometimes you may want to provide your own implementations instead of the actual orchestration or activity functions. The sample below shows how you replace the `GetNewsletterSubscribersOrchestration` and `IsUnsubscribedActivity` functions with your own implementations.

``` C#
[TestMethod]
public async Task TestOrchestration02()
{
    var mocker = AppServices.GetServices()
        .AddOrchestrationContextMocker()
            .AddOrchestrationFunction<EmailFunctions, int>(x => x.SendEmailOrchestration)
            .AddOrchestrationFunction<DataAccessFunctions, IEnumerable<string>>(x => x.GetNewsletterSubscribersOrchestration, context =>
            {
                var list = new List<string> { "info@company.com", "first.last@corp.org" };
                return Task.FromResult(list);
            })
            .AddActivityFunction<DataAccessFunctions, bool>(x => x.IsUnsubscribedActivity, (string email) => {
                return Task.FromResult(email == "first.last@corp.org");
            })
        .Services
        .BuildServiceProvider()
        .GetRequiredService<OrchestrationContextMocker>();
    
    var emailCount = await mocker.CallOrchestrationFunction<EmailFunctions, int>(x => x.SendEmailOrchestration);
    
    Assert.AreNotEqual(1, emailCount);
}
```

## Using Durable Entities

> Support for Durable Entities is being added. Sample code will be published when that work is completed.