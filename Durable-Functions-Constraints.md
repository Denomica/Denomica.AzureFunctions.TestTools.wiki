In order to be able to leverage Denomica.AzureFunctions.TestTools with your Azure Functions applications, the following constraints apply to Durable Functions.

> Note, as the toolset evolves, these constraints will also change.

## Orchestrations

- Functions must be declared as instance methods in classes.
- Function dependencies are injected through constructors with the help of [`Microsoft.Extensions.DependencyInjection`](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection).
- An orchestration function can only take one parameter of type [`IDurableOrchestrationContext`](https://learn.microsoft.com/dotnet/api/microsoft.azure.webjobs.extensions.durabletask.idurableorchestrationcontext).

## Activities

- Functions must be declared as instance methods in classes.
- Function dependencies are injected through constructors with the help of [`Microsoft.Extensions.DependencyInjection`](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection).
- An activity function can only take one parameter, either:
    - The input parameter directly.
    - [`IDurableActivityContext`](https://learn.microsoft.com/dotnet/api/microsoft.azure.webjobs.extensions.durabletask.idurableactivitycontext).

## Entities

- Durable entities are defined using the function syntax.
- An entity function can take only one parameter of type [IDurableEntityContext](https://learn.microsoft.com/dotnet/api/microsoft.azure.webjobs.extensions.durabletask.idurableentitycontext)