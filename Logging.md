Birch doesn't dictate a specific approach to logging, instead it looks to leverage existing logging approaches.

In this case it utilises the existing Microsoft logging code. 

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