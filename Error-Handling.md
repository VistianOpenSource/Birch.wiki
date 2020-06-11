Birch allows for customisation of layout error handling.

It is expected that standard application errors are handled by the users code and presented appropriately, but for those which have occurred during layout the **IBuildErrorPolicy** can be changed during environment creation to alter the applications behaviour. 

From the error policy it is possible to restart the BuildHostInstance to completely refresh the view.

A simple example implementation which shows a stack trace on Android:

~~~~
/// <summary>
/// Default Android <see cref="IBuildErrorPolicy"/> implementation.
/// </summary>
public class DefaultErrorPolicy:BuildErrorPolicy<AndroidBuildHostInstance>
{
    public override IElement LayoutErrorFormat(AndroidBuildHostInstance buildHostInstance, Exception exception)
    {
        var exceptions = exception.GetInnerExceptions().Select(e => TextView(e.Message)).ToList();

        exceptions.AddRange(exception.GetInnerExceptions().Select(e => TextView(e.StackTrace)));

        return new Activity(buildHostInstance.Activity, LinearLayout(exceptions).Orientation(Android.Widget.Orientation.Vertical));
    }
}
~~~~