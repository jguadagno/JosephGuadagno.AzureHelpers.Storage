# JosephGuadagno.AzureHelpers.Storage

This package wraps the Azure Storage SDK for .NET with helpers for managing blob containers, transferring blobs, and working with queues and messages.

## Install

```sh
dotnet add package JosephGuadagno.AzureHelpers.Storage
```

## Try it locally

Start [Azurite](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite) with its default ports. Run this example in a C# console app to create a local queue and send a JSON message.

```csharp
using System;
using JosephGuadagno.AzureHelpers.Storage;

const string queueName = "sample-orders";
var queues = new Queues("UseDevelopmentStorage=true");
await queues.CreateQueueAsync(queueName);

var queue = new Queue(queues.QueueServiceClient, queueName);
var receipt = await queue.AddMessageAsync(new { OrderId = 42 });
Console.WriteLine(receipt.MessageId);
```

## Documentation

- [Containers](https://github.com/jguadagno/JosephGuadagno.AzureHelpers.Storage/blob/main/docs/containers.md) and [blobs](https://github.com/jguadagno/JosephGuadagno.AzureHelpers.Storage/blob/main/docs/blobs.md)
- [Queues](https://github.com/jguadagno/JosephGuadagno.AzureHelpers.Storage/blob/main/docs/queues.md) and [messages in a queue](https://github.com/jguadagno/JosephGuadagno.AzureHelpers.Storage/blob/main/docs/queue.md)
