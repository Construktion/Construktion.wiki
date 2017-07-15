
* [How it works](#hiw)
* [Customizing](#custom)
* [Non default constructors](#ctor)
* [Attribute Based Construktion](#attr)
* [xUnit Integration](#xunit)
* [Fixie Integration](#fixie)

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
If a blueprint matches, it will be used to Construct the context. The ConstruktionContext wraps the object being constructed and has 3 properties, the RequestType (string, bool, etc), PropertyInfo (if it's a property info), and ParameterInfo (if it's a parameter info). The ConstruktionPipeline contains all registered blueprints and can be used to send subsequent objects through it to be constructed. For example, the nullable type blueprint returns either null, or a non null value of the underlying type.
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
  
 

<a name="custom"></a>
## Customizing 

To build your own custom objects or overwrite any of Construktion's defaults, you can register a new blueprint. This particular blueprint would change how string properties are built

```c# 
var construktion = new Construktion().With(new CustomStringBlueprint());
```
```c#
public class CustomStringBlueprint: Blueprint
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

It's important to know that the order blueprints are registered **matters**. If two blueprints match the same request, the first one registered is used... FIFO. Custom blueprints are registered before any of the library's built in defaults. 

For more advanced customizations you can create a custom registry class.
```c#
var construktion = new Construktion().With(new CustomRegistry());

public class CustomRegistry : ConstruktionRegistry
{
    public CustomRegistry()
    {
        AddBlueprint<MyBlueprint>();

        //construct a Service whenever IService is requested
        Register<IService, Service>();

        //use a specific instance
        UseInstance<IService>(new TestService());

        //construct a property from its attribute
        AddPropertyAttribute<MyAttribute>(x => x.Value);

        //return 0 for int and null for int? properties ending in "Id"
        OmitIds();
        
        //other options
    }
}
```


<a name="ctor"></a>
## Non default constructors
Construktion is capable of building objects with non default constructors and chooses the "Greediest" constructor by default. Just as long as Construktion knows how to build all of the constructor arguements it will be able to handle the request. Which means, if an interface is used as a constructor argument, you must either register a custom blueprint to handle that interface, or register an implementation for the interface. If you're using an IoC container, registering a 
"ContainerBlueprint" would be another way to accomplish this.


<a name="attr"></a>
## Attribute Based Construktion

To construct properties from an attribute you can create your own blueprint, implement the [AbstractAttributeBlueprint](https://github.com/Construktion/Construktion/blob/master/Construktion/Blueprints/AbstractAttributeBlueprint.cs) or 
probably the more convenient way, register an [AttributeBlueprint](https://github.com/Construktion/Construktion/blob/master/Construktion/Blueprints/Simple/AttributeBlueprint.cs). 

```c#
public class CustomBlueprintRegistry : BlueprintRegistry
{
    public CustomBlueprintRegistry()
    {
        AddAttributeBlueprint<Set>(x => x.Value);
    }
}

public class Set : Attribute
{
    public object Value { get; }

    public Set(object value)
    {
        Value = value;
    }
}
```

<a name="xunit"></a>
## xUnit Integration 

Until an xUnit nuget is cut, you can use this [gist](https://gist.github.com/JoeGannon/a7ae55a545f8471c7d173744651ac3a7) to enable support using xUnit's theory attribute. Make sure to update
the DataDiscoverer attribute with your namespace and assembly. You'll then be able to decorate test cases with the custom attribute.
```c#
[Theory, ConstruktionData]
public void xUnit(string name, int age)
{

}
```
This attribute uses Construktion's built in defaults. If you would like to use your own customized construktion
instance, you can create a derived type and pass in your instance through the constructor.


<a name="fixie"></a>
## Fixie Integration 

Coming soon