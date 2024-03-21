To get started with Denomica.AzureFunctions.TestTools, you first need to add the Nuget package that corresponds to the execution model of the Azure Functions application you want to test.

- [In-Process Model](https://www.nuget.org/packages/Denomica.AzureFunctions.TestTools.InProcess/)
- _Isolated Worker Model_ - coming in a near future.

Then in your test project you also need to add a reference to the Azure Functions application you want to test.

## Constraints

There are some constraints that apply to what kinds of functions can be tested with these libraries.

- [Constraints for Durable Functions](./Durable-Functions-Constraints)

## Samples

For a quick start with your unit tests, have a look at these [samples](./In-Process-Samples) for durable functions running in the in-process execution model.

> Samples for isolated worker execution model is coming in a near future. Hang tight...