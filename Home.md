
* [Customizing](#custom)
* [How it works](#hiw)
* [xUnit Integration](#xunit)
* [Fixie Integration](#fixie)
* [Debugging](#debugging)


<a name="custom"></a>
## Customizing 

To build your own custom objects or overwrite any of Construktion's defaults, you can register a new "blueprint". This particular blueprint would change how string properties are built

```c# 
var construktion = new Construktion().With(new CustomStringProperties());
```
```c#
public class CustomStringProperties : Blueprint
{ 
    public bool Matches(ConstruktionContext context)
    {
        return context.PropertyInfo?.PropertyType == typeof(string);
    }

    public object Construct(ConstruktionContext context, ConstruktionPipeline pipeline)
    {
        var result = context.PropertyInfo.Name + "-" + Guid.NewGuid();

        return result;
    }
}
```

You could use a base blueprint for a specific type. There's also base PropertyAttribute and ParameterAttribute blueprints.
```c#
public class FooBlueprint : AbstractBlueprint<Foo>
{
    public override Foo Construct(ConstruktionContext context, ConstruktionPipeline pipeline)
    {
        return new Foo
        {
            Name = "Name",
            Age = 10
        };
    }
}
```

It's important to know that the order blueprints are registered **matters**. If two blueprints match the same request, the first one registered is used... FIFO. All custom blueprints will be registered before the library's defaults. 

For more advanced customizations you can create a custom registry class.
```c#
public class CustomRegistry : ConstruktionRegistry
{
    public CustomRegistry()
    {
        AddBlueprint<MyBlueprint>();

        //construct a Service whenever IService is requested
        Register<IService, Service>();

        //use a specific instance
        UseInstance<IService>(new TestService());

        //ignore string properties named "IgnoreMe"
        OmitProperties(x => x.Name == "IgnoreMe", typeof(string));

        //return 0 for int and null for int? properties ending in "Id"
        OmitIds();
        
        //other options
    }
}

//usage 
var construktion = new Construktion().With(new CustomRegistry());
```
<a name="hiw"></a>
## How it works  

Construktion uses an implementation of the [chain of responsibility](https://sourcemaking.com/design_patterns/chain_of_responsibility) design pattern to construct objects. The main extension point are the _Blueprints_. These are the links of our chain and are responsible for generating random objects. They are defined as such:

```c#
public interface Blueprint 
{
    bool Matches(ConstruktionContext context);

    object Construct(ConstruktionContext context, ConstruktionPipeline pipeline);
}
```
If a blueprint matches, it will be used to Construct the context. The ConstruktionContext wraps the object being constructed and has 3 properties, the RequestType (string, bool, etc), PropertyInfo (if it's a property info), and ParameterInfo (if it's a parameter info). The ConstruktionPipeline contains all registered blueprints and can be used to send subsequent objects through it to be constructed. For example, the default nullable type blueprint returns either null, or a non null value of the underlying type.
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


<a name="xunit"></a>
## xUnit Integration 

Include this [class](https://gist.github.com/JoeGannon/a7ae55a545f8471c7d173744651ac3a7) in your project to enable support for xUnit's theory attribute. Update the namespace and assembly, customize the construktion instance as you need and decorate your test methods with:

```c#
[Theory, ConstruktionData]
public void xUnit(string name, int age)
{

}
```
<a name="fixie"></a>
## Fixie Integration 

Coming soon

<a name="debugging"></a>
## Debugging

If things aren't working as expected, you can get a debug log in the following way:
```c#
var debuggingConstruktion = new DebuggingConstruktion();
var context = new ConstruktionContext(typeof(MyClass));

var result = debuggingConstruktion.DebuggingConstruct(context, out string log);
```