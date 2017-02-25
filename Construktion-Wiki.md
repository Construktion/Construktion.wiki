
* [How it works](#hiw)
* [Customizing] (#custom)
* [Non default constructors] (#ctor)
* [Attribute Based Construktion](#attr)
* [XUnit Integration](#xunit)

<a name="hiw">
# How it works  #

Construktion uses an implementation of the [chain of responsibility](https://sourcemaking.com/design_patterns/chain_of_responsibility) design pattern to accomplish it's goal. The workhorses of the project are the _Blueprints_. These are the links of our chain and are responsible for generating random values. They are defined as such:

```c#
public interface Blueprint 
{
    bool Matches(ConstruktionContext context);

    object Construct(ConstruktionContext context, ConstruktionPipeline pipeline);
}
```

Construktion comes with many predefined blueprints to handle common requests such as strings, bools, guids, chars, etc.
The matches method determines if the Blueprint is capable of constructing the request. If it matches, the request will be constructed using that blueprint. Here is an example of the string blueprint. It will generate a string looking something of the form "String-1740".

```c#
public class StringBlueprint : Blueprint
{
    private readonly Random _random = new Random();

    public bool Matches(ConstruktionContext context)
    {
        return context.RequestType == typeof(string);
    }

    public object Construct(ConstruktionContext context, ConstruktionPipeline pipeline)
    {
        var result = context.RequestType.Name + "-" + _random.Next(1, 10000);

        return result;
    }
}
```

The ConstruktionPipeline is our chain and contains all the registered blueprints. If constructing an object is 
more complex, we might have to send the request back through the chain. This example blueprint shows how Construktion
builds out classes. In this case it's necessary to send subsequent objects back through the pipeline.

```c#
public class EmptyCtorBlueprint : Blueprint
{
    public bool Matches(ConstruktionContext context)
    {       
        return context.RequestType.GetTypeInfo().IsClass &&
               context.RequestType.HasDefaultCtor();
    }

    public object Construct(ConstruktionContext context, ConstruktionPipeline pipeline)
    {
        var instance = Activator.CreateInstance(context.RequestType);

        var properties = context.RequestType            
            .GetProperties(BindingFlags.Public | BindingFlags.Instance)
            .Where(x => x.CanWrite);

        foreach (var property in properties)
        {
            var result = pipeline.Construct(new ConstruktionContext(property));

            property.SetValue(instance, result);
        }

        return instance;
    }
}
```
<a name="custom">
# Customizing #

Customizing Construktion is simply a matter of registering new blueprints. You can register a single blueprint

```c# 
var construktion = new Construktion().UseBlueprint(new MyCustomBlueprint());
```
or an entire registry of blueprints
```c#
public class CustomBlueprintRegistry : BlueprintRegistry
{
    public CustomBlueprintRegistry()
    {
        AddBlueprint(new CustomBlueprintA());
        AddBlueprint(new CustomBlueprintB());
    }
}

var construktion = new Construktion().UseRegistry(new CustomBlueprintRegistry());
```

It's important to know that the order blueprints are registered **matters**. If two blueprints match the same request, the first one registered is chosen...FIFO. In the above example, if both blueprints match strings, CustomBlueprintA will be chosen since it was the first registered. 

<a name="ctor">
# Non default constructors #
Construktion is capable of building objects with non default constructors and chooses the "Greediest" constructor by default. Just as long as Construktion knows how to build all of the constructor arguements it will be able to handle the request. Meaning, if an interface is used as a constructor argument, you must either register a custom blueprint to handle that interface, or register an implementation for the interface. If you're using an IoC container, registering a 
"ContainerBlueprint" would be another way to accomplish this.

```c#
public class CustomBlueprintRegistry : BlueprintRegistry
{
    public CustomBlueprintRegistry()
    {
        AddBlueprint(new MyInterfaceBuilderBlueprint());
        //OR
        Register<MyInterface, MyImplementation>();
    }
}
```
<a name="attr">
#Attribute Based Construktion #

To build properties from an attribute you can implement your own blueprint, use the [AbstractAttributeBlueprint](https://github.com/Construktion/Construktion/blob/master/Construktion/Blueprints/AbstractAttributeBlueprint.cs) or 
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

<a name="xunit">
# XUnit Integration #

Coming soon