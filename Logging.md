Birch looks to leverage existing logging approaches, allow developers plumb their own logging solutions into it. Specifically it looks to utilise the interfaces defined within the Microsoft logging solution.

Logging is specified as part of the environment setup, for example:

~~~~
var loggerFactory = LoggerFactory.Create(b => b.AddProvider(new Microsoft.Extensions.Logging.Debug.DebugLoggerProvider()));
var logger = loggerFactory.CreateLogger("Birch");

builder.With(Settings.Logging, logger);
...
~~~~

To use Logging within code, the static class **Logging** is used, for example

~~~~
Logging.Instance.LogInformation($"Booted");
~~~~