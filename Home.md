* [Blueprints](#blueprints)
* [Customizing](#customizing)
* [xUnit Integration](#xunit)
* [Fakes and Runtime Types](#fakes)
* [Exit Blueprints](#eb)
* [How it Works](#hiw)
* [Debugging](#debugging)

<a name="blueprints"></a>
## Blueprints

Create a blueprint to customize how objects are built. The library has many default blueprints built in for the most common types.
```c#
public interface Blueprint
{
    bool Matches(ConstruktionContext context);

    object Construct(ConstruktionContext context, ConstruktionPipeline pipeline);
}
```
The Matches method determines the type of objects it will create. Using this blueprint will override the default string property blueprint that's in the library.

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

```
A type safe AbstractBlueprint can also be used. This will construct all types of Foo, whether it be a property, method param, etc. 
```c#
public class FooBlueprint : AbstractBlueprint<Foo>
{
    public override Foo Construct(ConstruktionContext context, ConstruktionPipeline pipeline)
    {
        return new Foo();       
    }
}
```
<a name="customizing"></a>
## Customizing
Blueprints and other customizations can be added through a construktion instance or grouped inside a registry class.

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
 
var construktion = new Construktion().With(new FooBlueprint());
var construktion = new Construktion().With(new CustomRegistry());
```

**Note:** the order blueprints are registered **matters**. If two blueprints match the same context, the first one that was added will be used... FIFO.

<a name="xunit"></a>
## xUnit Integration 

This will get easier, but for the time being, include this [class](https://gist.github.com/JoeGannon/a7ae55a545f8471c7d173744651ac3a7) in your project to enable support for xUnit's theory attribute. Update the namespace, assembly, and construktion instance from the gist and then decorate your test methods with:

```c#
[Theory, ConstruktionData]
public void xUnit(string name, int age)
{

}
```

<a name="fakes"><a/>
## Fakes and Runtime Types

For scenarios when you want to inject fakes and other runtime types, call `pipeline.Inject(context.RequestType, instance)`. 
Below is an example from the [samples](https://github.com/Construktion/Construktion/tree/master/Construktion.Samples) project that demonstrates injecting fakes using FakeItEasy. In this scenario the TeamManager has a dependency on the AgentService. Since we inject the fake AgentService into the pipeline, the instance of TeamManger will receive the fake AgentService.

```c#
public class FakeBuilderBlueprint : Blueprint
{
    public bool Matches(ConstruktionContext context) => context.ParameterInfo?.Name.StartsWith("fake") ?? false;

    public object Construct(ConstruktionContext context, ConstruktionPipeline pipeline)
    {
        var method = typeof(A)
            .GetMethod("Fake", Type.EmptyTypes)
            .MakeGenericMethod(context.ParameterInfo.ParameterType);

        var fake = method.Invoke(null, null);

        pipeline.Inject(context.RequestType, fake);

        return fake;
    }
}

[Theory, ConstruktionData]
public void should_use_fake_builder(Agent agent, AgentService fakeAgentService, TeamManager teamManager)
{
    A.CallTo(() => fakeAgentService.CallAgent(agent.Id)).Returns(true);

    teamManager.Contact(agent);

    agent.ContactedByTeam.ShouldBeTrue();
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
    //make any last minute changes to the object here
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