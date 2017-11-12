
* [Customizing](#custom)
* [xUnit Integration](#xunit)
* [Exit Blueprints](#eb)
* [How it works](#hiw)
* [Debugging](#debugging)


<a name="custom"></a>
## Customizing 

To customize how objects are built, you can create a new [blueprint](https://github.com/Construktion/Construktion/blob/master/Construktion/Blueprints/Blueprint.cs). If the blueprint matches the context, it will be used to build that object. The below blueprint will construct string properties and overrides how the library does it by default.

```c#
public class StringPropertyBlueprint : Blueprint
{ 
    public bool Matches(ConstruktionContext context)
    {
        return context.PropertyInfo?.PropertyType == typeof(string);
    }

    public object Construct(ConstruktionContext context, ConstruktionPipeline pipeline)
    {
        return context.PropertyInfo.Name + "-" + Guid.NewGuid();
    }
}

//usage 
var construktion = new Construktion().With(new StringPropertyBlueprint());
```

Configuration can also be added through the registry class.

```c#
public class CustomRegistry : ConstruktionRegistry
{
    public CustomRegistry()
    {          
        AddBlueprint<MyBlueprint>();

        //return 0 for int and null for int? properties ending in "Id"
        OmitIds();

        //omit string properties named "IgnoreMe"
        OmitProperties(x => x.Name == "IgnoreMe", typeof(string));        
        
        //construct a Service whenever IService is requested
        Register<IService, Service>();

        //use a specific instance
        UseInstance<IService>(new TestService());

        //example IoC container blueprint 
        AddBlueprint<ContainerBlueprint>();
   
        //other options
    }
}
 
var construktion = new Construktion().With(new CustomRegistry());
```

**Note:** the order blueprints are registered **does matter**. If two blueprints match the same context, the first one that was added will be used... FIFO. All custom blueprints will be registered before the library's [defaults](https://github.com/Construktion/Construktion/blob/b45a7b2edd3f7e494e42e02c1315d70a476bd593/Construktion/DefaultBlueprints.cs#L18). 


An [AbstractBlueprint](https://github.com/Construktion/Construktion/blob/master/Construktion/Blueprints/AbstractBlueprint.cs) can also be used for specific types. There's also a [PropertyAttributeBlueprint](https://github.com/Construktion/Construktion/blob/master/Construktion/Blueprints/PropertyAttributeBlueprint.cs) and [ParameterAttributeBlueprint](https://github.com/Construktion/Construktion/blob/master/Construktion/Blueprints/ParameterAttributeBlueprint.cs) for the scenarios where you'd like to handle a specific attribute specially. 

```c#
public class FooBlueprint : AbstractBlueprint<Foo>
{
    public override Foo Construct(ConstruktionContext context, ConstruktionPipeline pipeline)
    {
        return new Foo();       
    }
}
```



<a name="xunit"></a>
## xUnit Integration 

This will get easier, but for the time being, include this [class](https://gist.github.com/JoeGannon/a7ae55a545f8471c7d173744651ac3a7) in your project to enable support for xUnit's theory attribute. Update the namespace, assembly, and construktion instance in the gist and then decorate your test methods with:

```c#
[Theory, ConstruktionData]
public void xUnit(string name, int age)
{

}
```

<a name="eb"><a/>
## Exit Blueprints
There may be scenarios when you want to alter an object after it has already gone through the pipeline of blueprints. The exit blueprints receive a fully constructed object and are the last chance to alter it. These are called at the end of the pipeline after all other blueprints have had a chance to construct the object.
```c#
public class FooExitBlueprint : AbstractExitBlueprint<Foo>
{
    public override bool Matches(Foo item, ConstruktionContext context) => true;

    //foo has already been constructed and sent through the pipeline
    //make any last changes to the object here
    public override Foo Construct(Foo item, ConstruktionPipeline pipeline) => item;
}

//This can also be added through the registry
var construktion = new Construktion().With(new FooExitBlueprint());
```
<a name="hiw"></a>
## How it works  

Construktion uses the [chain of responsibility](https://sourcemaking.com/design_patterns/chain_of_responsibility) design pattern to construct objects. The main extension point are the _Blueprints_. These are the links of our chain and are responsible for creating our objects. They are defined as such:

```c#
public interface Blueprint 
{
    bool Matches(ConstruktionContext context);

    object Construct(ConstruktionContext context, ConstruktionPipeline pipeline);
}
```
If a blueprint matches, it will be used to Construct the context. The ConstruktionContext wraps the object being constructed and has 3 properties, the RequestType (string, bool, etc), PropertyInfo (if it's a property info), and ParameterInfo (if it's a parameter info). 

The ConstruktionPipeline can be used to send child objects/properties through to be constructed. For example, the default nullable type blueprint returns either null, or a non null value of the underlying type.

```c#
public class NullableTypeBlueprint : Blueprint
{
    private readonly Random _random = new Random();

    public bool Matches(ConstruktionContext context)
    {
        var typeInfo = context.RequestType.GetTypeInfo();

        return typeInfo.IsGenericType &&
               typeInfo.GetGenericTypeDefinition() == typeof(Nullable<>);
    }

    public object Construct(ConstruktionContext context, ConstruktionPipeline pipeline)
    {
        var closedType = context.RequestType.GetGenericArguments()[0];

        var useNull = _random.Next(1, 5);

        return useNull == 1 
            ? null 
            : pipeline.Send(new ConstruktionContext(closedType));
    }
}
```
<a name="debugging"></a>
## Debugging

If things aren't working as expected, you can get a debug log in the following way:
```c#
var construktion = new Construktion();
var context = new ConstruktionContext(typeof(MyClass));

var result = construktion.DebuggingConstruct(context, out string log);
```