Welcome to the AKI.TelegramBot wiki!

## Wiki Topics

1. [Getting Started](#getting-started)
1. [Configuration](#configuration)
1. [Command Handling](#command-handling)
1. [Callback Handling](#callback-handling)
1. [Middleware](#middleware)
1. [Boot Setup](#boot-setup)
1. [Integration with Telegram Bot API](#integration-with-telegram-bot-api)

## Getting Started

### Installation instructions

Install the AKI.TelegramBot.Hosting package from NuGet using the following command:

```shell
dotnet add package AKI.TelegramBot
```

### Basic usage example

Here's an example of how to set up a basic Telegram bot using AKI.TelegramBot:
```csharp
class Program
{
    static void Main(string[] args)
    {
        var host = Host.CreateDefaultBuilder(args)
            .ConfigureServices((hostContext, services) =>
            {
                services.AddTelegramBot(config =>
                {
                    config.BotToken = "YOUR_BOT_TOKEN";
                    // Add other configuration options if needed
                })
                .AddMessageHandler<HelpCommandHandler>("/help")
                .SetDefaultMessageHandler<DefaultMessageHandler>();
            })
            .Build();

        host.Run();
    }
}
```

## Configuration

The Telegram Bot Framework uses a configuration file or environment variables to set up and customize the bot. Here's an explanation of the key configuration values:

- `BotToken`: This is the unique token assigned to your bot by the BotFather on Telegram. It serves as the authentication mechanism to connect your bot to the Telegram Bot API. You should replace `"YOUR_BOT_TOKEN"` with your actual bot token.

- `SkipSslValidation`: This boolean value determines whether SSL validation should be skipped or not. Setting it to `true` can be useful during development if you're using self-signed SSL certificates. However, it's recommended to set it to `false` in production to ensure secure communication with the Telegram Bot API.

- `MessageWorkers`: This integer value specifies the number of message worker threads to handle incoming messages. Increasing the number of workers can improve the bot's responsiveness, especially for high-traffic bots. You can adjust this value based on the expected message load and the resources available for your deployment.

To configure these values, you can use various methods such as a JSON configuration file (`appsettings.json`), environment variables, or a combination of both. Here's an example of configuring these values in `appsettings.json`:

```json
{
  "TelegramConfiguration": {
    "BotToken": "YOUR_BOT_TOKEN",
    "SkipSslValidation": false,
    "MessageWorkers": 2
  }
}
```

You can replace `"YOUR_BOT_TOKEN"` with your actual bot token obtained from the BotFather on Telegram. Adjust the other values as needed based on your bot's requirements and deployment environment.

Please note that it's important to keep sensitive information, such as the bot token, secure and avoid exposing it publicly or committing it to version control systems. Consider using environment variables or set [dotnet secrets](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets):
```
dotnet user-secrets set "BotConfiguration:BotToken" "Your token here"
```

```csharp
// Startup.cs
services.Configure<BotConfiguration>(Configuration.GetSection("TelegramConfiguration"));
```

## Command Handling

To handle commands in the AKI.TelegramBot framework, follow these steps:

### Defining commands and their corresponding handlers

You can define commands and their corresponding handlers by creating classes that inherit from the `TelegramCommandHandlerBase` class. Here's an example of a `StartCommandHandler`:

```csharp
public class StartCommandHandler : TelegramCommandHandlerBase
{
    public override async Task HandleAsync(TelegramContext context, CancellationToken cancellationToken)
    {
        // Handle the /start command
        await context.TelegramBotClient.SendTextMessageAsync(
            chatId: context.ChatId,
            text: "Welcome to the bot!",
            cancellationToken: cancellationToken
        );
    }
}
```

### Command registration and routing

To register and route commands to their respective handlers, you can use the `AddCommandHandler` method in the bot configuration. For example:

```csharp
services.AddTelegramBot(config)
                .AddMessageHandler<StartCommandHandler>("/start");
```

In this example, the `StartCommandHandler` will be invoked when the `/start` command is received.

## Callback Handling

To handle callbacks from inline keyboards and interactive elements, follow these steps:

### Defining callback handlers

You can define callback handlers by creating classes that inherit from the `TelegramCallbackHandlerBase` class. Here's an example of a `SettingsCallbackHandler`:

```csharp
public class SettingsCallbackHandler : TelegramCallbackHandlerBase
{
    public override async Task HandleAsync(TelegramContext context, CancellationToken cancellationToken)
    {
        // Handle settings-related callbacks
        var callbackData = context.CallbackData;
        // Handle different settings options based on the callback data
        // ...
    }
}
```

### Callback registration and routing

To register and route callbacks to their respective handlers, you can use the `AddCallbackHandler` method in the bot configuration. For example:

```csharp

services.AddTelegramBot(config)
                .AddCallbackHandler<SettingsCallbackHandler>();
```

In this example, the `SettingsCallbackHandler` will be invoked when a callback related to settings is received.

## Middleware

Middleware in the AKI.TelegramBot framework allows you to add additional processing logic to the bot's message handling pipeline. Here's how you can work with middleware:

### Implementing custom middleware

You can implement custom middleware by creating classes that implement the `ITelegramMiddleware` interface. Here's an example of a `LoggingMiddleware`:

```csharp
public class LoggingMiddleware : ITelegramMiddleware
{
    public async Task RunAsync(NextAction next, TelegramContext context)
    {
        // Perform actions before the next middleware or handler
        Console.WriteLine("Handling incoming request...");

        // Call the next middleware or handler
        await next();

        // Perform actions after the next middleware or handler
        Console.WriteLine("Request handled successfully.");
    }
}
```

### Middleware order and pipeline management

The order in which middleware components are added to the bot configuration determines the order in which they are executed. You can use the `AddMiddleware` method in the bot configuration to add middleware components at specific positions in the pipeline.

```csharp

services.AddTelegramBot(config)
                .AddMiddleware<LoggingMiddleware>();

```

In this example, the `LoggingMiddleware` will be executed before the default message handler.

## Bot Setup

The Bot Setup is responsible for configuring the initial setup and behavior of your Telegram bot. It typically includes tasks such as setting up commands, registering handlers, and performing any necessary startup or shutdown operations.

### Example

Here's a simplified example of the `BotSetup` class:

```csharp
public class BotSetup : IBotSetup
{
    private readonly ITelegramBotClient _telegramBotClient;
    private readonly ILogger<BotSetup> _logger;

    public BotSetup(ITelegramBotClient telegramBotClient, ILogger<BotSetup> logger)
    {
        _telegramBotClient = telegramBotClient;
        _logger = logger;
    }

    public async Task OnStartAsync()
    {
        var commands = new[]
        {
            new BotCommand { Command = "/start", Description = "Start the bot" },
            new BotCommand { Command = "/help", Description = "Get help information" }
        };

        await _telegramBotClient.SetMyCommandsAsync(commands);
        _logger.LogInformation("Commands set successfully.");
    }

    public Task OnStopAsync()
    {
        // Perform any necessary cleanup or shutdown operations
        return Task.CompletedTask;
    }
}
```

In this example, the `OnStartAsync` method sets two commands (`/start` and `/help`) for your bot using the `SetMyCommandsAsync` method provided by the `ITelegramBotClient` interface. The `commands` array is created with the desired commands and their descriptions.

The `OnStopAsync` method is provided for any necessary cleanup or shutdown operations that need to be performed when the bot is stopped.

To use the `BotSetup` class, you can add it as a dependency in your application's dependency injection container and invoke the `OnStartAsync` and `OnStopAsync` methods at the appropriate times during the bot's lifecycle.

```csharp
services.AddSingleton<IBotSetup, BotSetup>();
```

Please note that you may need to adjust the logic inside the `OnStartAsync` and `OnStopAsync` methods based on your specific requirements.

## Integration with Telegram Bot API

- Sending and receiving messages
- Managing chats and users
- Working with inline keyboards and inline queries
- Examples of API integration for advanced bot functionality

```csharp
// Sending a message
await botClient.SendTextMessageAsync(chatId: chatId, text: "Hello, world!");
```
