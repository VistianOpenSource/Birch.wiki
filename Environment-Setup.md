Per platform Birch expects the environment to have been created prior to any user interface code being used.

In your startup code you 

1. Create an environment builder.
1. Adjust any parameters you may choose.
1. Create the environment.  

The differing options that can be specified are all available under the static **Settings** class. This not only includes parameters related to logging, but also things like collection comparers, scheduling options, transaction models, state options and metrics monitoring. 

All settings for Birch should be done through the environment builder; this ensures that after **Create** has been called, the environment is valid.

If the environment hasn't been created prior to use you will receive a warning message about this.

~~~~
var pe = PlatformEnvironment.Instance;

var loggerFactory = LoggerFactory.Create(b => b.AddProvider(new  Microsoft.Extensions.Logging.Debug.DebugLoggerProvider()));
var logger = loggerFactory.CreateLogger("Birch");

var builder=pe.CreateEnvironmentBuilder()
        .With(Settings.LoggingRules, new LoggingRulesList({Rule.For(Categories.Reflection), Rule.For(Categories.Collections)});
        .With(Settings.Logging, logger);
        .With<LayoutCompletedHandler>(Settings.LayoutMetrics, (metrics) =>
        {
            Logging.Instance.LogInformation(LayoutMetricsFormatter.Format(metrics));
        });

builder.Create();


~~~~