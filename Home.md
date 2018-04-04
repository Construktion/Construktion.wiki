* [Blueprints](#blueprints)
* [Customizing](#customizing)
* [The Pipeline](#pipeline)
* [Fakes and Runtime Types](#fakes)
* [Exit Blueprints](#eb)
* [XUnit](#xunit)
* [Fixie](#fixie)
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
   
        //construct top level properties only
        MaxDepth(1);
       
        //other options
    }
}
 
var construktion = new Construktion().With(new FooBlueprint());
var construktion = new Construktion().With(new CustomRegistry());
```

**Note:** the order blueprints are registered **matters**. If two blueprints match the same context, the first one that was added will be used... FIFO.

<a name="pipeline"><a/>
## The Pipeline

The pipeline is responsible for organizing how our objects are created. The ConstruktionSettings contains configuration metadata: the current blueprints, recursion settings, constructor strategy, etc. The Send method can be used inside a blueprint to construct additional objects along with the one it's designed for (perhaps it's properties). Inject is covered [here](#fakes).

```c#
public interface ConstruktionPipeline
{
    ConstruktionSettings Settings { get; }

    object Send(ConstruktionContext context);

    void Inject(Type requestType, object value);
}
```

<a name="fakes"><a/>
## Fakes and Runtime Types

For scenarios when you want to inject fakes and other runtime types, call `pipeline.Inject(context.RequestType, instance)`. 
An injected instance will be used anywhere in the object graph when that type is requested. Below is an modified example from the [samples](https://github.com/Construktion/Construktion/tree/master/Construktion.Samples) project that demonstrates injecting fakes using [FakeItEasy](https://github.com/FakeItEasy/FakeItEasy). In this scenario the Restaurant has a dependency on the DeliveryService. Since we inject the fake DeliveryService into the pipeline, the Restaurant will be created with this fake instance.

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
public void example_fake(Order order, DeliveryService fakeDeliveryService, Restaurant restaurant)
{
    A.CallTo(() => fakeDeliveryService.Deliver(order.Id)).Returns(true);

    restaurant.Deliver(order);

    order.Delivered.ShouldBeTrue();
}
```

<a name="eb"><a/>
## Exit Blueprints
There may be scenarios when you want to alter an object after it has already gone through the pipeline of blueprints. The exit blueprints receive a fully constructed object and are the last chance to alter it. These are called at the end of the pipeline after all other blueprints have had a chance to construct the object. If a value is null for any reason, the exit blueprint will not be called. If this behavior isn't desired please open an [issue](https://github.com/Construktion/Construktion/issues). 
```c#
public class FooExitBlueprint : AbstractExitBlueprint<Foo>
{
    public override bool Matches(Foo item, ConstruktionContext context) => true;

    //foo has already been constructed and sent through the pipeline
    //make any last minute changes to the object here
    public override Foo Construct(Foo item, ConstruktionPipeline pipeline) => item;
}

var construktion = new Construktion().With(new FooExitBlueprint());
```

<a name="xunit"></a>
## xUnit Integration 

This will get easier, but for the time being, include this [class](https://gist.github.com/JoeGannon/a7ae55a545f8471c7d173744651ac3a7) in your project to enable support for xUnit's theory attribute. Update the namespace, assembly, and construktion instance from the gist and then decorate your test methods with the attributes below. Refer to the [samples](https://github.com/Construktion/Construktion/tree/master/Construktion.Samples) for an actual example.

```c#
[Theory, ConstruktionData]
public void xUnit(string name, int age)
{

}
```

<a name="fixie"></a>
## Fixie

Configure Fixie's Parameter Source

```c#
public class FixieConvention : Convention
{
  public FixieConvention()
  {
      Parameters.Add(ConstruktionParameterSource);
  }

  public IEnumerable<object[]> ConstruktionParameterSource(MethodInfo method)
  {
      var construktion = new Construktion();
      var parameters = new List<object>();

      foreach (var paramInfo in method.GetParameters())
      {
          var result = construktion.Construct(paramInfo);

          parameters.Add(result);
      }

      return new[] { parameters.ToArray() };
  }
}
```

<a name="hiw"></a>
## How it works  

Construktion uses the [chain of responsibility](https://sourcemaking.com/design_patterns/chain_of_responsibility) design pattern to construct objects. The main extension point are the _Blueprints_. These are the links of our chain and are responsible for creating our objects.

If a blueprint matches, it will be used to Construct the context. The ConstruktionContext wraps the object being constructed and has 3 properties, the RequestType (string, bool, etc), PropertyInfo (if it's a property info), and ParameterInfo (if it's a parameter info). 

It's the job of _ConstruktionPipeline_ to gather all our configurations and create our objects.

<a name="debugging"></a>
## Debugging

If things aren't working as expected, you can get a debug log in the following way:
```c#
var construktion = new Construktion();
var context = new ConstruktionContext(typeof(MyClass));

var result = construktion.DebuggingConstruct(context, out string log);
```