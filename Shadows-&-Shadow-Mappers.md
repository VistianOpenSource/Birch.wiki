A **shadow** is a virtual representation of a platform user interface element. 

A shadow mirrors the user interface element, and provides for storage of additional information against the actual user interface element.

Shadows are created by a **Shadow Mapper**. Each type of Primitive has a Shadow Mapper associated with it. 

ShadowMappers can be either specified by applying a **ShadowMapperAttribute** to a Primitive, or registering a custom one within the **ShadowFactory**.  

~~~~
/// <summary>
/// Our base standard Android primitive
/// </summary>
/// <typeparam name="TView"></typeparam>
[ShadowMapper(typeof(AndroidShadowMapper<>))]
public class AndroidView<TView> : BasePrimitive<TView> where TView : Android.Views.View
{
}
~~~~

The Shadow Factory is 'smart' in that if it sees that the ShadowMapper has generic parameters, it will then take those same parameters from the Primitive and construct the ShadowMapper instance using those parameters. This means a single shadow mapper per platform can accommodate the majority of different Primitive instances.

The shadow mapper for the above AndroidView class.

~~~~
/// <summary>
/// Basic <see cref="IShadowMapper"/> for Android views whereby the actual views are constructed using reflection.
/// </summary>
/// <typeparam name="TView"></typeparam>
[Preserve(AllMembers = true)]
public class AndroidShadowMapper<TView> : BasePrimitiveShadowMapper<AndroidContext, TView, AndroidView<TView>> where TView : Android.Views.View 
{
    protected override TView CreateItem(AndroidContext context, AndroidView<TView> element)
    {
        var view = (TView) Activator.CreateInstance(typeof(TView), context.Context);

        if (context.LayoutParamsFactory != null)
        {
            // hang on, we get the dimensions from the attributes
            var dimensions = element.Attributes.GetAttributeOrDefault(View.DimensionsAttribute);

            view.LayoutParameters = context.LayoutParamsFactory(dimensions??Dimensions.WrapWrap);
        }

        return view;
    }
}
~~~~
