Logging is an area in which many different solutions exist often meeting many different requirements.

Instead of looking to dictate a logging approach, Birch instead looks to leverage an existing logging approach. In this case it utilises the existing Microsoft logging code. 

Logging is specified as part of the environment setup, for example:

~~~~
var loggerFactory = LoggerFactory.Create(b => b.AddProvider(new Microsoft.Extensions.Logging.Debug.DebugLoggerProvider()));
var logger = loggerFactory.CreateLogger("Birch");

builder.With(Settings.Logging, logger);
...
~~~~
