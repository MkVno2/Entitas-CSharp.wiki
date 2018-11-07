参考译文：https://blog.csdn.net/u012662020/article/details/80574960

这个帖子用来说明如何使用Entitas来构建我的游戏工程。我会假定你对Entitas如何工作已经有了相当好的理解。这并不是一篇详细介绍Entitas特性的教程。相反，它旨在解释如何使用Entitas构建代码，并且最大程度地提高清晰度、稳定性和灵活性，尤其是在大型的工程中。我当然不会声称这是权威的，这只是我学会使用Entitas开发某些项目后的一些方法。

我将尝试涵盖以下主题。我会使用Unity作为示例来说明views和views controllers的概念，但是这种思维方式可以应用到各种引擎。

* 定义Data, Logic, View layers
* 维护他们之间的分离
* 使用接口进行抽象
* 控制反转
* 抽象的视图层 (views and view controllers)

## 定义

**Data**: 游戏的 *状态*。比如血量、物品栏、经验、敌人类型、AI状态、移动速度等等。在Entitas中这些数据都被存储到*Components*中。

**Logic**: 游戏数据遵循改变的规则比如 PlaceInInventory(), BuildItem(), FireWeapon() 等等。在Entitas中我们称呼它为*Systems*.

**View**: 代码负责展示给玩家游戏的状态，比如渲染，动画，音频，UI等等。在我的例子当中，他们都挂载在*MonoBehaviours*的*GameObjects*上。
**Services**: 外部的信息来源或者信息池。比如：寻路，排行榜，反作弊，社交，物理，甚至是引擎本身。
 
**Input**: 外部的模拟输入，通常通过有限的入口进入部分游戏逻辑。比如：控制器、键盘、鼠标、网络输入等。

## 架构

任何游戏的核心都只是CPU上的数值模拟. 每一款游戏都不过是一组数据（游戏的**状态**）的集合，这些数据会经历周期性的数值变换（游戏的**逻辑**）. 游戏的**状态**得分、血量、经验值、NPC对话、物品栏等等等等。 游戏的 *逻辑* 规定了这些数据可以经历的转换规则 (调用`PlaceItemInInventory()`用已定义的方式改变游戏状态).整个模拟系统可以不依赖于任何额外的层而存在。

通常,一个游戏和纯粹的数值模拟器之间的区别在于循环中有外部的使用者,使用者有能力在外部使用模拟器已定义的逻辑改变游戏状态。. 随着用户的加入，就有了连接模拟器与用户的需求。这就是"View Layer".这一层代码库的一部分负责展现游戏状态，通过将角色渲染到屏幕上、播放音频、更新UI控件等方式。没有这一层用户就没有办法理解模拟器或者与模拟器进行有效的交互。

大多数游戏架构的目标在于维护 *logic and data* layers and the *view* 的层.而我们的核心想法就是模拟层不应该关心或者知道他们是如何被渲染到屏幕上的。比如当玩家受到攻击后改变血量的方法，就不应该包含渲染特效或者播放音频的代码。

我维护这种分离的方式是依照下图来构建我的工程。我将试着叙述图中的每一部分，然后使用接口或helps来拓展类似于抽象这样的概念。

![Architecture Diagram](https://i.imgur.com/RDWkaPX.png)

## 功能的抽象

抽象（在当前特定的语境中） is the process of removing strong coupling between *what* you want to do and *how* you want to do it（大致意思是指，在你想做的和你需要的之间进行强解耦）。举个很简单的例子，你需要准备一个写日志的功能，日志需要提供给用户查看。

**Naive approach（拿衣服的方法）**
最拿衣服的方法，我确定大多数读者已经知道如何避免了（然而我没能避免），就是在每一个需要写日志的system中调用Debug.Log。这将立刻给代码库带来很高的耦合度，以后维护起来将是一场噩梦。

**拿衣服的方法带来的问题**

我们假设如果你想要用更合适的方法，比如将日志写入文件的方法来代替Debug.Log，会发生什么？如果是添加一个游戏中的调试控制台，并将信息记录下来呢？你将不得不浏览整个代码库，然后添加或者替换这些方法调用。这是一场真正的噩梦，即使是一个中等大小的项目。

这些代码可读性差，易混淆，没有进行职责的分离。果你已经完成过一个Unity项目，你可能觉得很OK因为这些事Unity都已经做了打日志这件事。在这里我告诉你，这一点都不OK。你的CharacterController不应该直接去解析用户输入，不应该跟踪物品栏，不应该播放脚步声音频，也不应该发布facebook消息，而应该控制角色移动，并且只用于控制角色移动。你应该尝试分离你代码所关注的地方。

**代码解耦-Entitas方法**

假设你对这些问题太熟悉了，所以希望寻求用Entitas来解决。那现在就来谈一谈Entitas方式的好处：

在Entitas中我们通过创建LogMessageComponent(string message)的方法，然后设计一个ReactiveSystem来实现这个功能，这个system用来收集信息并且做具体的代码实现。有了这个设置，我们可以很容易地创建一个Entity，给它挂上组件以使它能够向控制台打印信息。

```csharp
using UnityEngine;
using Entitias; 
using System.Collections.Generic;

// debug message component
[Debug] 
public sealed class DebugLogComponent : IComponent {
    public string message;
}

// reactive system to handle messages
public class HandleDebugLogMessageSystem : ReactiveSystem<DebugEntity> {

    // collector: Debug.Matcher.DebugLog

    // filter: entity.hasDebugLog

    public void Execute (List<DebugEntity> entities) {
        foreach (var e in entities) {
            Debug.Log(e.debugLog.message);
            e.isDestroyed = true;
        }
    }
}
```

现在，不论什么时候想要创建日志信息，创建一个Entity然后交给System处理。具体的实现我们可以想改多少次就改多少次，并且只在代码的一个地方改（System中）。

**只有Entitas时的问题**

这种方法对某些用户来说足够了，尤其是类似于MatchOne这样的小项目。但是它本身并不是没有问题。我们添加了对UnityEngine的一个很强的依赖，因为我们在System中使用了它的API。我们也在System中直接写了功能的实现。

使用Debug.Log()在这种情况下似乎不是问题，毕竟只是一行代码。但是如果里面包含解析json文件的操作或者需要发送网络消息怎么办？现在你的系统里有很多具体的代码实现。也有很多依赖和using 声明（UnityEngine/JSON library/Networking Library等等）。代码的可读性很差，如果考虑到工具库变化的话还很容易出错。如果有一天改变了引擎，所有游戏代码需要完全重写。

使用Debug.Log()在这种情况下似乎不是问题，毕竟只有一行代码。但是，如果里面包含解析json文件的操作或者需要发送网络消息怎么办？现在你的系统里有很多具体的代码实现。也有很多依赖和using 声明（UnityEngine/JSON/.NET等等）。不仅代码的可读性会很差，同时如果工具库发生变化还会非常容易出错，如果有一天改变了引擎，你的游戏代码就全部需要重写。

## 使用接口的示例

在c#中，解决依赖性和提高代码清晰度的方法是使用接口。一个接口就类似于一个约定。告诉编译器你的类实现了一个接口，就好比你说“这个类作为这个接口出现时具有相同的公共的API”。

当我声明接口时我会想“我的游戏需要从这个接口中获得什么样的信息或功能”，然后我会试着为它提供一个描述性的、简单的API。对于日志功能来说我们只需要一个方法，一个简单的·LogMessage(string message) 。用接口实现如下：

```csharp
// the interface 
public interface ILogService {
    void LogMessage(string message);
}

// a class that implements the interface
using UnityEngine;
public class UnityDebugLogService : ILogService {
    public void LogMessage(string message) {
        Debug.Log(message);
    }
}

// another class that does things differently but still implements the interface
using SomeJsonLib;
public class JsonLogService : ILogService {
    string filepath;
    string filename;
    bool prettyPrint;
    // etc...
    public void LogMessage(string message) {
        // open file
        // parse contents
        // write new contents
        // close file
    }
}
```

通过继承`ILogService`，你可以保证编译器中会有`void LogMessage（string message）`的方法。这意味着您可以像以前一样在反应系统中使用它。在该系统只能关注`ILogService`。如果我们给系统传递一个`JsonLogService`，我们将获得一个带有日志消息的json文件，但是我们将无法访问`JsonLogService`类的公共字符串字段，因为在接口中天门没有被定义。值得注意的是，现在我们已经将`ILogService`的实例传递给系统的构造方法。我会在下文中稍后给出解释：

```csharp
// the previous reactive system becomes 
public class HandleDebugLogMessageSystem : ReactiveSystem<DebugEntity> {

    ILogService _logService;
    
    // contructor needs a new argument to get a reference to the log service
    public HandleDebugLogMessageSystem(Contexts contexts, ILogService logService) {
         // could be a UnityDebugLogService or a JsonLogService
        _logService = logService; 
    }
    
    // collector: Debug.Matcher.DebugLog
    // filter: entity.hasDebugLog

    public void Execute (List<DebugEntity> entities) {
        foreach (var e in entities) {
            _logService.LogMessage(e.DebugLog.message); // using the interface to call the method
            e.isDestroyed = true;
        }
    }
}
```

A more complex example from my projects is `IInputService`. Again, I am thinking, what do i need to know about the user input? Can i define a simple set of properties and methods that would get me what i need? Here is part of my interface:

```csharp
// interface
public interface IInputService {
    Vector2D leftStick {get;}
    Vector2D rightStick {get;}
    bool action1WasPressed {get;}
    bool action1IsPressed {get;}
    bool action1WasReleased {get;}
    float action1PressedTime {get;}
    // ... and a bunch more
}

// (partial) unity implentation
using UnityEngine;
public class UnityInputService : IInputService {
   // thank god we can hide this ugly unity api in here
   Vector2D leftStick {get {return new Vector2D(Input.GetAxis('horizontal'), Input.GetAxis('Vertical'));} }
   // you must implement ALL properties from the interface
   // ... 
}
```

I can now write an `EmitInputSystem` to pull the input data into Entitas. Now it is game data that can be reacted on to do other things. The beauty of this approach is that i can swap out my unity implentation for one that uses an asset store solution such as InControl without changing any game code. Notice that in the system below the code only queries the interface.

```csharp
public class EmitInputSystem : IInitalizeSystem, IExecuteSystem {    
    Contexts _contexts;
    IInputService _inputService; 
    InputEntity _inputEntity;
    
    // contructor needs a new argument to get a reference to the log service
    public EmitInputSystem (Contexts contexts, IInputService inputService) {
        _contexts = contexts;
        _inputService= inputService;
    }

    public void Initialize() {
        // use unique flag component to create an entity to store input components        
        _contexts.input.isInputManger = true;
        _inputEntity = _contexts.input.inputEntity;
    }

    // clean simple api, 
    // descriptive, 
    // obvious what it does
    // resistant to change
    // no using statements
    public void Execute () {
        inputEntity.isButtonAInput = _inputService.button1Pressed;
        inputEntity.ReplaceLeftStickInput(_inputService.leftStick);
        // ... lots more queries
    }
}
```

By now I hope you can see what I mean when I say "abstraction". I am *abstracting* the logic from the implentation, the *what* from the *how*. For the input service I am saying that all I care about is that I can query whether the user has pressed ButtonA, i dont care whether this comes from a keyboard or a mouse or a smartphone through a network connection. None of that matters to the part of my game where I'm actually reading the input. 

For the time service I am saying "give me the time delta", i dont need to know if it was Unity or XNA or Unreal that provided it, i just need to know what it is so i can figure out how much to move this guy around on the screen.


## Inversion of control

We have introduced one complication into our code which we didn't have before: now we have to get a reference to an instance of the service interface into the system somehow. In the above examples I've passed it in via the constructor, but this would lead to lots of systems with different constructors. What we'd like is to have our service instances to be globally accessible. We'd also like to have only one place in our code base, somewhere near application start, where we decide *which* implementations of these interfaces we will use. From there we need to create instances of them and make them globally accessible so they can be queried in systems without having to pass them into every individual constructor. Luckily this is super-easy to do with Entitas.

My approach to this is to first create a helper class that has a reference to each service in it:

*Services.cs*
```csharp
public class Services
{
    public readonly IViewService View;
    public readonly IApplicationService Application;
    public readonly ITimeService Time;
    public readonly IInputService Input;
    public readonly IAiService Ai;
    public readonly IConfigurationService Config;
    public readonly ICameraService Camera;
    public readonly IPhysicsService Physics;

    public Services(IViewService view, IApplicationService application, ITimeService time, IInputService input, IAiService ai, IConfigurationService config, ICameraService camera, IPhysicsService physics)
    {
        View = view;
        Application = application;
        Time = time;
        Input = input;
        Ai = ai;
        Config = config;
        Camera = camera;
        Physics = physics;
    }
}
```

Now in my game controller I can simply initialise it as follows:

```csharp
var _services = new Services(
    new UnityViewService(), // responsible for creating gameobjects for views
    new UnityApplicationService(), // gives app functionality like .Quit()
    new UnityTimeService(), // gives .deltaTime, .fixedDeltaTime etc
    new InControlInputService(), // provides user input
    // next two are monobehaviours attached to gamecontroller
    GetComponent<UnityAiService>(), // async steering calculations on MB
    GetComponent<UnityConfigurationService>(), // editor accessable global config
    new UnityCameraService(), // camera bounds, zoom, fov, orthsize etc
    new UnityPhysicsService() // raycast, checkcircle, checksphere etc.
);
```

In my `MetaContext` I have a set of unique components that hold instances of these interfaces. For example: 

```csharp
[Meta, Unique]
public sealed class TimeServiceComponent : IComponent {
    public ITimeService instance;
}
```

Finally I have a `Feature`, the very first to run in my systems heirarchy, called `ServiceRegistrationSystems`. This takes in an extra `Services` argument in its constructor, then passes the services down to initialize systems. These systems simple assign the instances in `Services` to the unique components in the meta context. 

*ServiceRegistrationSystems.cs*
```csharp
public class ServiceRegistrationSystems : Feature
{
    public ServiceRegistrationSystems(Contexts contexts, Services services)
    {
        Add(new RegisterViewServiceSystem(contexts, services.View));
        Add(new RegisterTimeServiceSystem(contexts, services.Time));
        Add(new RegisterApplicationServiceSystem(contexts, services.Application));
        Add(new RegisterInputServiceSystem(contexts, services.Input));
        Add(new RegisterAiServiceSystem(contexts, services.Ai));
        Add(new RegisterConfigurationServiceSystem(contexts, services.Config));
        Add(new RegisterCameraServiceSystem(contexts, services.Camera));
        Add(new RegisterPhysicsServiceSystem(contexts, services.Physics));
        Add(new ServiceRegistrationCompleteSystem(contexts));
    }
}
```

*Example of one of the registration systems*
```csharp
public class RegisterTimeServiceSystem : IInitializeSystem
{
    private readonly MetaContext _metaContext;
    private readonly ITimeService _timeService;

    public RegisterTimeServiceSystem(Contexts contexts, ITimeService timeService)
    {
        _metaContext = contexts.meta;
        _timeService = timeService;
    }

    public void Initialize()
    {
        _metaContext.ReplaceTimeService(_timeService);
    }
}
```

The result is we now have global access to the service instances through the Contexts instance (`_contexts.meta.timeService.instance`). We also created all of them in one place, so it is trivial to go back, change implentation or mock up dummy implentations for tests. You could also easily use compiler directives to give you platform specific, or debug-build specific implentations. We have "inverted control" of dependency resolution, from deep within our systems classes to right at the top of our applciation.


## View Layer Abstraction

So far, we've looked at the service interfaces from left of the diagram, now let's take a look at the View interfaces from the right hand side. The work in much the same way. As we've  said, the View layer is the stuff concerned with displaying the game state to the player - animations, sounds, sprites, meshes, renderers etc. The goal here is again to remove concrete dependencies on a particular game engine or 3rd party library, and also to have clean, descriptive code inside our systems without any nitty-gritty implentation details.

A naive approach would be to have a `ViewComponent` with a reference to a gameobject on it. Then perhaps a simple flag component `AssignViewComponent` to indicate we need to create a new gameobject to act as the view for this entity. To use this you'd write a reactive system that reacts on `AssignView` and filters for `!entity.hasView` to ensure we don't add a view where it's not needed. In this system you'd have to use the unity API directly inside your system code and even inside your components. This of course fails to acheive all the goals we have set for ourselves.

Here we can make use of the service patten described above, along with a further set of abstractions for the views. Again, think about what data and functionality you actually need from your views, and write an interface for it. This will be how your systems code sets or gets data from your views. I call this a "ViewController" - that is the piece of code that controls the View objects directly. Typically this will contain tranform information (position / scale / rotation) as well as things like tags, layers, names, enable / disable status.

The view, by its nature, is bound to an entity, and it may need to do work with information from both that entity and other parts of your game state. For this I want to pass in references to the entity and the Contexts instance when i set up the view. I will also want the ability to destroy the view from inside my entitas code. Here is a simple example:

```csharp
public interface IViewController {
    Vector2D Position {get; set;}
    Vector2D Scale {get; set;}
    bool Active {get; set;}
    void InitializeView(Contexts contexts, IEntity Entity);
    void DestroyView();
}
``` 

Here is an implentation of this interface for Unity:

```csharp
public class UnityGameView : MonoBehaviour, IViewController {

    protected Contexts _contexts;
    protected GameEntity _entity;

    public Vector2D Position {
        get {return transform.position.ToVector2D();} 
        set {transform.position = value.ToVector2();}
    }

    public Vector2D Scale // as above but with tranform.localScale

    public bool Active {get {return gameObject.activeSelf;} set {gameObject.SetActive(value);} }

    public void InitializeView(Contexts contexts, IEntity Entity) {
        _contexts = contexts;
        _entity = (GameEntity)entity;
    }

    public void DestroyView() {
        Object.Destroy(this);
    }
}
```

We will need a service to create these views and binds them to entities. This is my `IViewService` and its implentation for Unity.

A component to hold the view controller
```csharp
[Game]
public sealed class ViewComponent : IComponent {
    public IViewController instance;
}
```

An interface to define the two things i need to be able to ask the view service for
```csharp
public interface IViewService {   
    // create a view from a premade asset (e.g. a prefab)
    IViewController LoadAsset(Contexts contexts, IEntity entity, string assetName);
}
```

A Unity implementation of the view service:
```csharp
public class UnityViewService : IViewService {
    public IViewController LoadAsset(Contexts contexts, IEntity entity, string assetName) {
        var viewGo = GameObject.Instantiate(Resources.Load<GameObject>("Prefabs/" + assetName));
        if (viewGo == null) return null;
        var viewController = viewGo.GetComponent<IViewController>();
        if (viewController != null) viewController.InitializeView(contexts, entity);
        return viewController;
    }
}
```

A LoadAssetSystem that loads the asset and binds the view
```csharp
public class LoadAssetSystem : ReactiveSystem<GameEntity>, IInitializeSystem {
    readonly Contexts _contexts;
    readonly IViewService _viewService;

    // collector: GameMatcher.Asset
    // filter: entity.hasAsset && !entity.hasView

    public void Initialize() {    
        // grab the view service instance from the meta context
        _viewService = _contexts.meta.viewService.instance;
    }

    public void Execute(List<GameEntity> entities) {
        foreach (var e in entities) {
            // call the view service to make a new view
            var view = _viewService.LoadAsset(_contexts, e, e.asset.name); 
            if (view != null) e.ReplaceView(view);
        }
    }
}
```

An example position system that uses the abstracted view instead of talking directly to Unity.
```csharp
public class SetViewPositionSystem : ReactiveSystem<GameEntity> {
    // collector: GameMatcher.Position;
    // filter: entity.hasPosition && entity.hasView
    public void Execute(List<GameEntity> entities) {
        foreach (var e in entities) {
            e.view.instance.Position = e.position.value;
        }
    }
}
```

There are no dependencies to Unity engine in our code, components and systems reference only the interfaces we've written. There is no detailed implentation in the code (don't have to worry about accessing gameObjects and trasnforms, we are simply setting a property in an interface). 

**Problems with this approach**

There is one obvious flaw - that you are now writing systems in your game code which are responsible for talking to the view layer - this breaks one of our earlier prinicples - that our simulation should not need to know that it is being drawn. There is another way to do set things up in Entitas that does more to enforce fully decoupled views - that is the Entitas "Events" functionality.

## Events

In Match-One, Simon has no ViewComponent. In fact, nothing in the game code even knows it's being drawn at all. Instead his View MonoBehaviours are just event listeners. I will recreate the above example using events to show how this can simplify your game logic even further and fully decouple the simulation layer from the view layer.

First we need a component tagged with the [Event] attribute to generate the listeners and event systems we'll need. Let's use the Position example again.

```csharp
// [Game, Event(true)] (Event(true) DEPRECATED as of Entitas 1.6.0) 
[Game, Event(EventTarget.Self)] // generates events that are bound to the entities that raise them
public sealed class PositionComponent : IComponent {
    public Vector2D value;
}
```

The new attribute will generate a `PositionListenerComponent` and an `IPositionListener` interface. Now I will write another interface that will apply to *all* event listeners so that i can safely intialize them when they're created:

```csharp
public interface IEventListener {
    void RegisterListeners(IEntity entity);
}
```

We will now have no further need for the view component or the return value from our LoadAsset method in the view service, so we can remove them. Finally we will add some code to the view service to identify and initialize these event listeners if it finds them on an asset:

First update our IViewService:
```csharp
using Entitas;
public interface IViewService {
    // create a view from a premade asset (e.g. a prefab)
    void LoadAsset(
        Contexts contexts,
        IEntity entity,
        string assetName);
}
```

Then update our Unity implementation, UnityViewService. 
```csharp
using UnityEngine;
using Entitas;

public class UnityViewService : IViewService {
    // now returns void instead of IViewController
    public void LoadAsset(Contexts contexts, IEntity entity, string assetName) {

        //Similar to before, but now we don't return anything. 
        var viewGo = GameObject.Instantiate(Resources.Load<GameObject>("Prefabs/" + assetName));
        if (viewGo != null) {
            var viewController = viewGo.GetComponent<IViewController>();
            if(viewController != null) {
                viewController.InitializeView(contexts, entity);
            }

            // except we add some lines to find and initialize any event listeners
            var eventListeners = viewGo.GetComponents<IEventListener>();
            foreach(var listener in eventListeners) {
                listener.RegisterListeners(entity);
            }
        }
    }
}
```

Now we can get rid of all of our `SetViewXXXSystem` classes since we wont be telling the view to do anything. Instead we will be writing monobehaviours that listen for changes in position, such as:

```csharp
public class PositionListener : MonoBehaviour, IEventListener, IPositionListener {
    
    GameEntity _entity;
 
    public void RegisterEventListeners(IEntity entity) {
        _entity = (GameEntity)entity;
        _entity.AddPositionListener(this);
    }

    public void OnPosition(GameEntity e, Vector2D newPosition) {
        transform.position = newPosition.ToVector2();
    }
}
```

If we add this script to a prefaband generated `EventSystems` to the game controller, the gameobject transform will stay perfectly in sync with the entity's PositionComponent without any help from systems. The view's position is fully decoupled from the entity's position in the simulation layer. You can easily add events to any component you like, recreating all the functionality you had in the original IViewController interface, getting rid of it all together in favour of event listeners.

This pattern of loading assets through a service also gives us the ability to control the initialization of and information flow to our views. You could add as many as you like (IAudioPlayer, IAnimator, ICollider etc) and pass each of them references to the contexts and / or the entity they are associated with. You control the order and timing of the initialization (no more wondering when Start() and Update() will get called by Unity, no need to null check everywhere in case Start() got called too early).

Now you can have views handle things on their own - view controllers become simple event listeners, reacting to changes in components of interest, but with no need to ever send information back to the simulation layer (except perhaps to hang an xxxListenerComponent on an entity during intialization). You can implement an entire animation system in Unity through monobehaviour event listeners without having any reference to it in your simulation layers. The same goes with audio, particles, funky shaders etc. 


## Summing up

This is ideal. We have now acheived all the goals we set out at the start. 

We have fully decoupled our entitias code from our game engine and any 3rd party libraries we've got lying around. 

We have a simulation layer (data in components and logic in systems) that is completely engine agnostic. There is now just one folder in our project containing the actual Unity implentations of our various interfaces. This is the only folder we will have to touch if we decide to move everything out of Unity to XNA tomorrow. 

We have one place at the top of our application where we decide which implentations we will use. We can use this to mock up test situations, try out new 3rd party solutions, or simply change our minds about how things should work, without touch the game logic in any way.

Our simulation layer is fully decoupled from the view layer, and once we've got events up and running we have a code base that doesn't event know it's being drawn. The entire simulation could run happily on a headless server, leaving the view code to run on the client machines.  

Finally, when we look at our game logic, it is clean and easy to read. Complex implementation is hidden away and replaced with simple calls to descripively named methods and properties. We can design our interfaces to only contain fields of interest, we no longer have to see huge intelli-sense dropdowns filled with irrelevant information. We will only have access to what we need.

















