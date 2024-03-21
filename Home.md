`Denomica.AzureFunctions.TestTools` is a set of libraries written in .NET8 that faciliate unit testing for Azure Functions applications.

> The libraries are currently in early development phases, and anything is still subject to change.

## Overview

Azure Functions applications can sometimes be a bit tricky to test. Especially durable functions can be a pain to test. That's why durable functions are the main focus for the initial versions of `Denomica.AzureFunctions.TestTools`.

## Mocking

The key to effective testing, especially of Durable Functions, is mocking. Denomica.AzureFunctions.TestingTools uses [Moq](https://www.nuget.org/packages/Moq) for mocking. Sure, you could use that package directly in your test project, but if you want to test complete function chains with orchestrations, suborchestrations, activities and entities, then it becomes quite a pain in the behind to get it properly setup.

And that's where Denomica.AzureFunctions.TestTools come in handly.

So head on over to the [getting started](./Getting-Started) section and have a look at the [in-process samples](./In-Process-Samples) to get quickly up and running with your testing.