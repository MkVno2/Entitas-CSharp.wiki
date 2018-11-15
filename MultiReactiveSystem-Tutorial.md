# 前言
Entitas版本0.42引入了一个要求很高的新功能 - 能够使用单个反应系统同时对来自多个环境的实体进行操作。这对于游戏的每个部分都需要的反应系统非常有用。例如，用于销毁实体的系统在每个上下文中都是有用的。查看系统通常也非常通用，并且在多个上下文中很有用。本教程将指导您完成第一个MultiReactiveSystem的实现过程。

# 第一步
创建一个新的untiy项目，安装Entitas库。使用Entitas偏好设置一个文件夹来存放生成的代码，并定义三个上下文(Game, Input, Ui)。点击**generate**可以生成基于Context类与feature类或者独立的Game, Input 与 Ui的上下文。如果你不知道如何设置，也不知道这意味着什么。请参考早期的教材 [Hello World! Tutorial](https://github.com/OneYoungMean/Entitas-CSharp-OYM/wiki/Unity-Tutorial-Hello-World).

阅读这篇教程的前提是您知道如何创建GameController以实际运行您创建的系统。如果您对此不熟悉，请再看一下 [Hello World!](https://github.com/OneYoungMean/Entitas-CSharp-OYM/wiki/Unity-Tutorial-Hello-World) or [Simple View and Movement](https://github.com/OneYoungMean/Entitas-CSharp-OYM/wiki/Unity-Tutorial---Simple-Entity-View-and-Movement) 等教程

# 简单的多个删除系统交互
我们将介绍的第一个示例是DestroySystem，它可以在我们所有的三种系统中运行。第一步我们需要一个component定义在其他的上下文当中。这是一个简单的component标签，如果如果缺少Ui的相关上下文，则可以通过Entitas首选项添加Ui上下文。

*Components.cs*
```csharp
using Entitas;
using UnityEngine;

[Game, Input, Ui]
public class DestroyedComponent : IComponent 
{
}
```
The first step when creating the multi-reactive system is to define an interface that allows us to call the generated methods without knowing which context the entity has come from. The Entitas code generator will find all components with multiple context tags and generate an interface for each. From our component above, the generator will create an `IDestroyedEntity` interface. Classes which implement `IDestroyedEntity` must have the `.isDestroyed` property. 

From here we can define an interface that says "I'm an Entity, I can have a DestroyedComponent". The multi-reactive system operates on this interface rather than on the GameEntity, UiEntity or InputEntity directly.

Once this interface is defined we need to tell the compiler that all of our different, context-specific entities will implement this interface. They can then be safely fed into the system.

*MultiDestroySystem.cs*
```csharp
using System.Collections.Generic;
using Entitas;
using Entitas.Unity;
using UnityEngine;

// IDestroyed: "I'm an Entity, I can have a DestroyedComponent"
public interface IDestroyableEntity : IEntity, IDestroyedEntity { }

// tell the compiler that our context-specific entities implement IDestroyed
public partial class GameEntity : IDestroyableEntity { }
public partial class InputEntity : IDestroyableEntity { }
public partial class UiEntity : IDestroyableEntity { }

// inherit from MultiReactiveSystem using the IDestroyed interface defined above
public class MultiDestroySystem : MultiReactiveSystem<IDestroyableEntity, Contexts>
{
    // base class takes in all contexts, not just one as in normal ReactiveSystems
    public MultiDestroySystem(Contexts contexts) : base(contexts)
    {
    }

    // return an ICollector[] with a collector from each context
    protected override ICollector[] GetTrigger(Contexts contexts)
    {
        return new ICollector[] {
            contexts.game.CreateCollector(GameMatcher.Destroyed),
            contexts.input.CreateCollector(InputMatcher.Destroyed),
            contexts.ui.CreateCollector(UiMatcher.Destroyed)
        };
    }

    protected override bool Filter(IDestroyableEntity entity)
    {
        return entity.isDestroyed;
    }

    protected override void Execute(List<IDestroyableEntity> entities)
    {
        foreach (var e in entities)
        {
            Debug.Log("Destroyed Entity from " + e.contextInfo.name + " context");
            e.Destroy();
        }
    }
}
```
Now run your game and find the context observers in your unity hierarchy (under DontDestroyOnLoad). Find a context, create an entity, then add the Destroyed component to it. Observe the message in the console. Try this with each of your contexts. Now you have one Destroy System to rule them all! 

# MultiDestroySystem with View

It is common for entity destruction to require destruction of a View GameObject in unity. To show this use case, we will also define a simple 'ViewComponent'. For more information on views in entitas, see the [Simple View and Movement Tutorial](https://github.com/sschmid/Entitas-CSharp/wiki/Unity-Tutorial---Simple-Entity-View-and-Movement). Once *components.cs* is saved, return to Unity, compile and generate (ctrl-shift-G).

*Components.cs (contd.)*
```csharp
[Game, Input, Ui]
public class ViewComponent : IComponent 
{
    public GameObject gameObject;
}
```

To perform operations on the Views we need our `IDestroyableEntity` interface to implement `IViewEntity` as well as `IDestroyedEntity`. `IView` entities implement the properties `hasView` and `view`, and the "Add", "Remove" and "Replace" methods we use to manipulate it. We will add this to the interface definition. 

*MultiDestroySystem.cs*
```csharp
using System.Collections.Generic;
using Entitas;
using Entitas.Unity;
using UnityEngine;

// IDestroyed: "I'm an Entity, I can have a DestroyedComponent AND I can have a ViewComponent"
public interface IDestroyableEntity : IEntity, IDestroyedEntity, IViewEntity { }

// tell the compiler that our context-specific entities implement IDestroyed
public partial class GameEntity : IDestroyableEntity { }
public partial class InputEntity : IDestroyableEntity { }
public partial class UiEntity : IDestroyableEntity { }

// inherit from MultiReactiveSystem using the IDestroyed interface defined above
public class MultiDestroySystem : MultiReactiveSystem<IDestroyableEntity , Contexts>
{
    public MultiDestroySystem(Contexts contexts) : base(contexts)
    {
    }

    protected override ICollector[] GetTrigger(Contexts contexts)
    {
        return new ICollector[] {
            contexts.game.CreateCollector(GameMatcher.Destroyed),
            contexts.input.CreateCollector(InputMatcher.Destroyed),
            contexts.ui.CreateCollector(UiMatcher.Destroyed)
        };
    }

    protected override bool Filter(IDestroyableEntity entity)
    {
        return entity.isDestroyed;
    }

    protected override void Execute(List<IDestroyableEntity> entities)
    {
        foreach (var e in entities)
        {
            // now we can access the ViewComponent and the DestroyedComponent
            if (e.hasView)
            {
                GameObject go = e.view.gameObject;
                go.Unlink();
                Object.Destroy(go);
            }
            Debug.Log("Destroyed Entity from " + e.contextInfo.name + " context");
            e.Destroy();
        }
    }
}
```
This example shows you how to write interfaces to allow you to access multiple components from within multi-reactive systems. Please note that these components must be defined on the same contexts for you to use them in multi-systems. If we only defined the View component in [Game] and [Ui] for example, `InputEntity` would not be able to implement `IViewEntity` because it would not implement the generated methods associated with the view component.

# Performing context-specific actions in multi-reactive systems

Sometimes we must use a specific context in a system - if we need to access a method from it, or to pass a reference of it to another object. When adding a ViewComponent to an entity in Unity for example, it is common to use the EntityLink functionality by calling `gameObject.Link(entity, context)`. In our above examples we do not have a handy reference to the specific context for each entity that enters the system, so we cannot pass it to the link method. Entities do however, carry a `contextInfo` field that we can use to find the context it belongs to.

Through the use of extention methods, it is possible to write functionality to retrieve the context reference using its name. We can use this extention in the multi-reactive systems to get references to the `IContext` for each entity. Note that `IContext` does not implement all the methods that each individual context does, but it is sufficient to pass to the link method which we will need to call in the system below.

Here is a static class that stores a map from the string name of a context to its `IContext` reference. The dictionary is filled in lazily (i.e. when it is first required). The extention method for the `Contexts` class returns the `IContext` associated with the passed name.

*ContextExtentions.cs*
```csharp
using System.Collections.Generic;
using Entitas;

public static class ContextExtentions
{
    private static readonly Dictionary<string, IContext> _contextsLookup = new Dictionary<string, IContext>();

    public static IContext GetContextByName(this Contexts contexts, string name)
    {
        if (_contextsLookup.Count == 0) SetContextsDictionary(contexts);
        return _contextsLookup[name];
    }

    private static void SetContextsDictionary(Contexts contexts)
    {
        foreach (var context in contexts.allContexts)
        {
            _contextsLookup.Add(context.contextInfo.name, context);
        }
    }
}
```

For this example we will use need one more Component. A simple flag that indicates we want to add a view to an entity. 

*Components.cs (contd.)*
```csharp
[Game, Input, Ui]
public class AssignViewComponent : IComponent
{
}
```
Now we can write a MultiReactiveSystem for adding views to entities across any context. As in the [Simple View and Movement](https://github.com/sschmid/Entitas-CSharp/wiki/Unity-Tutorial---Simple-Entity-View-and-Movement) tutorial, we will create parent GameObjects to store the views for organisation within the unity hierarchy. We can use a dictionary to find the appropriate parent for each view.

*MultiAddViewSystem.cs*
```csharp
using System.Collections.Generic;
using Entitas;
using Entitas.Unity;
using UnityEngine;

// IViewEntity: "I am an Entity, I can have an AssignViewComponent and a ViewComponent"
public interface IViewableEntity : IAssignViewEntity, IViewEntity, IEntity {}
public partial class GameEntity : IViewableEntity {}
public partial class InputEntity : IViewableEntity {}
public partial class UiEntity : IViewableEntity {}

public class MultiAddViewSystem: MultiReactiveSystem<IViewableEntity, Contexts>
{
    private readonly Transform _topViewContainer = new GameObject("Views").transform;
    private readonly Dictionary<string, Transform> _viewContainers = new Dictionary<string, Transform>();
    private readonly Contexts _contexts;

    public MultiAddViewSystem(Contexts contexts) : base(contexts)
    {
        _contexts = contexts;
        // create a view container for each context name
        foreach (var context in contexts.allContexts)
        {
            string contextName = context.contextInfo.name;
            Transform contextViewContainer = new GameObject(contextName + " Views").transform;
            contextViewContainer.SetParent(_topViewContainer);
            _viewContainers.Add(contextName, contextViewContainer);
        }
    }

    protected override ICollector[] GetTrigger(Contexts contexts)
    {
        return new ICollector[] {
            contexts.game.CreateCollector(GameMatcher.AssignView),
            contexts.input.CreateCollector(InputMatcher.AssignView),
            contexts.ui.CreateCollector(UiMatcher.AssignView)
        };
    }

    protected override bool Filter(IViewableEntityentity)
    {
        return entity.isAssignView && !entity.hasView;
    }

    protected override void Execute(List<IViewableEntity> entities)
    {
        foreach (var e in entities)
        {
            string contextName = e.contextInfo.name;
            GameObject go = new GameObject(contextName  + " View");
            go.transform.SetParent(_viewContainers[contextName]);
            e.AddView(go);
            go.Link(e, _contexts.GetContextByName(contextName));
            e.isAssignView = false;
        }
    }
}
```
Here we are using the context name to access two dictionaries, one to provide a reference to `IContext` that we can pass to the entity link method, the other to find the correct view container to set as the parent of our new view GameObject.

# Conclusion
Multi-reactive systems help eliminate the need for many separate systems with exactly the same code in each. Without them we would need a GameDestroySystem, a UiDestroySystem and an InputDestroySystem - each of which would run exactly the same code inside, but with different context-specific types (GameMatcher, GameContext, GameEntity etc). Thus MultiReactiveSystems help you to [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) out your Entitas code base.