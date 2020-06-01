Per platform Birch expects the environment to have be setup prior to any user interface code being used.

In your startup code you add the code to create an environment builder, adjust any parameters you may choose and then create the environment.  

The differing options that can be specified are all available under the static **Settings** class. This not only includes parameters related to logging, but also things like collection comparers, scheduling options, transaction models, state options and metrics monitoring. 

All settings for Birch should be done through the environment builder; this ensures that after **Create** has been called, the environment is a valid one.

If this code hasn't been executed prior to usage of the library, you will receive a warning message about this.

~~~~
var pe = PlatformEnvironment.Instance;

var builder=pe.CreateEnvironmentBuilder();

var loggerFactory = LoggerFactory.Create(b => b.AddProvider(new Microsoft.Extensions.Logging.Debug.DebugLoggerProvider()));
            var logger = loggerFactory.CreateLogger("Birch");

builder.With(Settings.LoggingRules, builder.With(Settings.LoggingRules, new LoggingRulesList(){Rule.For(Categories.Reflection),Rule.For(Categories.Collections)});
builder.With(Settings.Logging, logger);
builder.With<LayoutCompletedHandler>(Settings.LayoutMetrics, (metrics) =>
    {
        Logging.Instance.LogInformation(LayoutMetricsFormatter.Format(metrics));
    });

builder.Create();


~~~~