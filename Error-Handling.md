Birch allows for customization of error handling.

It is expected that standard application errors are handled by the users code and presented appropriately, but for uncaught exceptions or for those which have been raised by the user interface code, the **IBuildErrorPolicy** can be changed during environment creation to alter the applications behaviour. 

As a general rule, once your application has got this far, its a pretty unrecoverable event!

A simple example implementation which shows a stack trace on Android:

~~~~
/// <summary>
/// Default Android <see cref="IBuildErrorPolicy"/> implementation.
/// </summary>
public class DefaultErrorPolicy:BuildErrorPolicy<AndroidBuildHostInstance>
{
    protected override IElement LayoutErrorFormat(AndroidBuildHostInstance buildHostInstance, Exception exception)
    {
        Logging.Instance.LogError(exception,"Possibly recoverable error during layout");
           
        var exceptions = exception.GetInnerExceptions().Select(e => TextView(e.Message)).ToList();

        exceptions.AddRange(exception.GetInnerExceptions().Select(e => TextView(e.StackTrace)));

        return new Activity(buildHostInstance.Activity, LinearLayout(exceptions)
                .Orientation(Android.Widget.Orientation.Vertical));
    }

    protected override void FatalError(AndroidBuildHostInstance buildHostInstance, Exception exception)
    {
        Logging.Instance.LogError(exception,"Fatal error during layout");

        throw exception;
    }
}
~~~~