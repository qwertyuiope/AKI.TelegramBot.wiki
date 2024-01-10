Welcome to the AKI.TelegramBot wiki!

## Wiki Topics

1. [Getting Started](#getting-started)
2. [Configuration](#configuration)
3. [Command Handling](#command-handling)
4. [Callback Handling](#callback-handling)
5. [Middleware](#middleware)
6. [Integration with Telegram Bot API](#integration-with-telegram-bot-api)

## Getting Started

- Installation instructions
- Set up Telegram Bot token
- Project structure overview
- Basic usage example

```csharp
class Program
{
    static async Task Main(string[] args)
    {
        // Create Telegram Bot client
        var botToken = "YOUR_BOT_TOKEN";
        var botClient = new TelegramBotClient(botToken);

        // Register and run the bot
        var bot = new TelegramBot(botClient);
        await bot.RunAsync(CancellationToken.None);
    }
}
```

## Configuration

- Bot configuration options
- Setting up the Telegram Bot API connection
- Environmental variables and configuration files

```csharp
// appsettings.json
{
  "TelegramConfiguration": {
    "BotToken": "YOUR_BOT_TOKEN",
    "SkipSslValidation": false,
    "MessageWorkers": 2
  }
}

// Startup.cs
services.Configure<BotConfiguration>(Configuration.GetSection("TelegramConfiguration"));
```

## Command Handling

- Defining commands and their corresponding handlers
- Command registration and routing
- Command arguments and parameters
- Built-in command handlers and examples

```csharp
public class StartCommandHandler : TelegramCommandHandlerBase
{
    public override string Command => "/start";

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

## Callback Handling

- Handling callbacks from inline keyboards and interactive elements
- Defining callback handlers
- Callback registration and routing
- Examples of working with callback data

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

## Middleware

- Overview of middleware in the Telegram Bot framework
- Implementing custom middleware
- Middleware order and pipeline management
- Examples of common middleware usage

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

## Integration with Telegram Bot API

- Sending and receiving messages
- Managing chats and users
- Working with inline keyboards and inline queries
- Examples of API integration for advanced bot functionality

```csharp
// Sending a message
await botClient.SendTextMessageAsync(chatId: chatId, text: "Hello, world!");
```
