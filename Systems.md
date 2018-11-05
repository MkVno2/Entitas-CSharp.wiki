# 系统(Systems)

有4种不同类型的系统：

IInitializeSystem：仅在开始执行一次（system.Initialize()）
IExecuteSystem：每一帧都执行一次（system.Execute()）
ReactiveSystem：仅当检测到组发生改变（替换，删除）后执行一次（system.Execute(Entity[])）
ICleanupSystem：每一帧仅在完成了其他系统以后执行一次（system.Cleanup（））

我们建议你为单个的任务或者行为创建系统，并按定义的顺序执行他们。这有助你确保您的应用具有确定性。

```csharp
var systems = new Systems()
    .Add(new SomeInitializeSystem(contexts))
    .Add(new SomeReactiveSystem(contexts))
    .Add(new SomeExecuteSystem(contexts));
```


请注意，在创建系统的时候并没有编号，所有的系统都将以[fluent interface-style](https://en.wikipedia.org/wiki/Fluent_interface). 规则加载。

这里我们提供了一个启动脚本应该具有的相关代码：

```csharp
使用 Entitas ;
使用 UnityEngine ;

公共 类 GameController：MonoBehaviour {

    公共 服务 服务 =  服务。单 ;

    系统 _ 系统 ;

    void  Awake（）{
        var  contexts  =  上下文。sharedInstance ;
        服务。初始化（上下文，这个）;
        _systems  =  new  GameSystems（contexts）;
    }

    void  Start（）{
        _systems。Initialize（）;
    }

    void  Update（）{
        _systems。执行（）;
        _systems。清理（）;
    }

    void  OnDestroy（）{
        _systems。TearDown（）;
    }
}
```
# 初始化系统(InitializeSystem)
初始化系统在程序的开始时运行一次。它们实现了`IInitializeSystem`接口的定义方法`Initialize()`。这是你设置游戏初始化状态的地方，与Unity的`Start()`方法类似。
 

```csharp
using Entitas;

public class MyInitSystem : IInitializeSystem {

    public void Initialize() {
        // Initialization code here
    }

}
```

# 执行系统(ExecuteSystem)
执行系统会在每一帧之后被调用，它们实现了`IExecuteSystem`接口的定义方法`Execute()`，这是一个你放置每一帧你需要执行的方法的地方。类似于Unity的`Update()`方法。

```csharp
using Entitas;

public class MyExecSystem : IExecuteSystem {

    public void Execute() {
        // per-frame code goes here
    }

}
```

# CleanupSystem 
Cleanup systems run at the end of each frame, after all other systems have completed their work. They implement the interface `ICleanupSystem`, which defines the method `Cleanup()`. These are useful if you want to create entities that only exist for one frame (see example mixed system below).

```csharp
public class MyCleanupSystem : ICleanupSystem {
 
    public void Cleanup() {
        // cleanup code here 
        // runs after every execute and reactive system has completed
    }

}
```   

# ReactiveSystem
Entitas also provides a special system called `ReactiveSystem`, which is using a Group Observer under the hood. It holds changed entities of interest at your fingertips. Imagine you have 100 fighting units on the battlefield but only 10 of them changed their position. Instead of using a normal IExecuteSystem and updating all 100 views depending on the position you can use a IReactiveSystem which will only update the views of the 10 changed units. So efficient :).

Unlike the other systems, ReactiveSystems inherit from a base class `ReactiveSystem<TEntity>` instead of implementing an interface. Entitas generates an entity Type for each context in your game. If your contexts are `Game`, `GameState` and `Input`, Entitas generates three types: `GameEntity`, `GameStateEntity` and `InputEntity`. Reactive systems require that you provide the specific context and associated entity type to which they react. 

The base class defines some abstract methods you must implement. First you must create a constructor that calls the base constructor and provides it with the appropriate context. You must override 3 methods: `GetTrigger()` returns a collector, this tells the system what events to react to. `Filter()` performs a final check on the entities returned by the collector, ensuring they have the required components attached before `Execute()` is called on each of them. `Execute()` is where the bulk of your game logic resides. 

Note: You should not try to combine a reactive system with an execute system - think of reactive systems as a special case of execute systems. All the other interfaces can be mixed (see example below).

```csharp
using System.Collections.Generic;
using Entitas;

public class MyReactiveSystem : ReactiveSystem<MyContextEntity> {

    public MyReactiveSystem (Contexts contexts) : base(contexts.MyContext) {
        // pass the context of interest to the base constructor
    }

    protected override ICollector<MyContextEntity> GetTrigger(IContext<MyContextEntity> context) {
        // specify which component you are reacting to
        // return context.CreateCollector(MyContextMatcher.MyComponent);

        // you can also specify which type of event you need to react to
        // return context.CreateCollector(MyContextMatcher.MyComponent.Added()); // the default
        // return context.CreateCollector(MyContextMatcher.MyComponent.Removed());
        // return context.CreateCollector(MyContextMatcher.MyComponent.AddedOrRemoved());

        // combine matchers with AnyOf and AllOf
        // return context.CreateCollector(LevelMatcher.AnyOf(MyContextMatcher.Component1, MyContextMatcher.Component2));

        // use multiple matchers
        // return context.CreateCollector(LevelMatcher.MyContextMatcher, MyContextMatcher.Component2.Removed());

        // or any combination of all the above
        // return context.CreateCollector(LevelMatcher.AnyOf(MyContextMatcher.Component1, MyContextMatcher.Component2),
        //                                LevelMatcher.Component3.Removed(),
        //                                LevelMatcher.AllOf(MyContextMatcher.C4, MyContextMatcher.C5).Added());
    }

    protected override bool Filter(MyContextEntity entity) {
        // check for required components
    }

    protected override void Execute(List<MyContextEntity> entities) {
        foreach (var e in entities) {
            // do stuff to the matched entities
        }
    }
}
```

To react to changes of entities from multiple contexts you will need to use multi-reactive system. First you need to declare an interface that will combine entities from multiple contexts that have the same components, and you need to implement that interface for the entity classes via partial classes.

```csharp
public interface PositionViewEntity : IEntity, IPosition, IView {}

public partial class EnemyEntity : PositionViewEntity {}
public partial class ProjectileEntity : PositionViewEntity {}
```

Then create a system inherited from MultiReactiveSystem and pass the new interface.

```csharp
public class ViewSystem : MultiReactiveSystem<PositionViewEntity, Contexts> {

    public ViewSystem(Contexts contexts) : base(contexts) {}

    protected override ICollector[] GetTrigger(Contexts contexts) {
        return new ICollector[] {
            contexts.Enemy.CreateCollector(EnemyMatcher.Position),
            contexts.Projectile.CreateCollector(ProjectileMatcher.Position)
        };
    }

    protected override bool Filter(PositionViewEntityentity) {
        return entity.hasView && entity.hasPosition;
    }

    protected override void Execute(List<PositionViewEntity> entities) {
        foreach(var e in entities) {
            e.View.transform.position = e.Position.value;
        }
    }
}
```
# Features (Entitas-Unity only)
Entitas Features provide you with some extra control over the organisation your systems. Use them to group related systems together. This has the added benefit of separating the visual debugging objects for your systems in the Unity hierarchy. Now they can be inspected in logical groups instead of all at once. 

Features also help you to enforce broader paradigmatic rules in your project. The order of execution of features is determined by the order in which they're added and is always respected by Entitas. Separating your systems into `InputSystems : Feature`, `GameLogicSystems : Feature` and `RenderingSystems : Feature` then initializing them in that order provides an easy way of ensuring that game logic doesn't interfere with rendering.

Features require that you implement a constructor. Use the `Add()` method in the ctor to add systems to the feature. The order in which they are added here defines their execution order at runtime. Features can be used in your GameController to instantiate groups of systems together. 

```csharp
using Entitas;

public class InputSystems : Feature
{
    public InputSystems(Contexts contexts) : base("Input Systems")
    {
        // order is respected 
        Add(new EmitInputSystem(contexts));
        Add(new ProcessInputSystem(contexts));
    }
}
``` 

Then in your GameController:

```csharp
Systems createSystems(Contexts contexts) {

     // order is respected
     return new Feature("Systems")

         // Input executes first
         .Add(new InputSystems(contexts))
         // Update 
         .Add(new GameBoardSystems(contexts))
         .Add(new GameStateSystems(contexts))
         // Render executes after game logic 
         .Add(new ViewSystems(contexts))
         // Destroy executes last
         .Add(new DestroySystem(contexts));
}
```

# Example ReactiveSystem
Below is an example Reactive system that operates in the `Game` context. In this context we have defined two components: `PositionComponent` which stores coordinates on a 2D integer grid and `ViewComponent` which stores a unity GameObject which is responsible for visualization:

```csharp
using Entitas;
using UnityEngine;

[Game]
PositionComponent : IComponent {
    int x;
    int y;
}

[Game]
ViewComponent : IComponent {
    GameObject gameObject;
}
```

The example system listens for changes to Entities' `PositionComponent`. The collector gathers all of the entities whose position has changed in the previous frame (via `entity.ReplacePosition(x, y)`). These Entities are passed through the filter to check that they also have a View added (and therefore a GameObject to move). The entities that have both a changed position and a view have their view GameObject moved to their new position.

```csharp
public class RenderPositionSystem : ReactiveSystem<GameEntity>
{
    // ctor is called during GameController.CreateSystems()
    // this system operates on the Game context so pass this to the base ctor
    public RenderPositionSystem(Contexts contexts) : base(contexts.game) {
    }

    // our collector gathers entities whose Position component has changed
    protected override Collector<GameEntity> GetTrigger(IContext<GameEntity> context)
    {
        return context.CreateCollector(GameMatcher.Position);
    }

    // filter to ensure entity has a view component and that its position component has
    // not been removed by another system since it was collected
    protected override bool Filter(GameEntity entity)
    {
        return entity.hasView && entity.hasPosition;
    }

    // walk the list of entities and move their view GameObject
    protected override void Execute(List<GameEntity> entities)
    {
        foreach (GameEntity e in entities)
        {
            var pos = e.gridPosition.position;
            e.view.gameObject.transform.position = new Vector3(pos.x, pos.y, 0);
        }
    }
}
``` 

# Example Mixed System
This system is both an Execute and a Cleanup system. Its function is to monitor Unity's `Input` class for mouse clicks and create entities with `InputComponent` added. A separate system processes these components, then, in the Cleanup phase these entities are destroyed. 

The advantage of this arrangement is that we could have multiple separate systems listening for `InputComponent` and doing different things with them. None of these systems should be responsible for destroying the entities they process, since we may later add more systems or remove existing ones. Still the entity should be destroyed before the next frame since we will never need it again. This is where `Cleanup()` comes in, allowing the system that created the entities to retain responsibility for destroying them.

This system also shows how you can use groups to easily find entities with specific components attached and keep track of them. Here we've added a constructor to set up the reference to the group of entities with `InputComponent` attached.

```csharp
using Entitas;
using UnityEngine;

public class EmitInputSystem : IExecuteSystem, ICleanupSystem {

    readonly InputContext _context;
    readonly IGroup<InputEntity> _inputs;

    // get a reference to the group of entities with InputComponent attached 
    public EmitInputSystem(Contexts contexts) {
        _context = contexts.input;
        _inputs = _context.GetGroup(InputMatcher.Input);
    }

    // this runs early every frame (defined by its order in GameController.cs)
    public void Execute() {

        // check for unity mouse click
        var input = Input.GetMouseButtonDown(0);        
         
        if(input) {
            // perform a raycast to see if we clicked an object
            var hit = Physics2D.Raycast(Camera.main.ScreenToWorldPoint(Input.mousePosition), Vector2.zero, 100);

            if(hit.collider != null) {

                // we hit an object, so this is a valid input.
                // create a new entity to represent the input
                // give it the position of the object we hit

                var pos = hit.collider.transform.position;
                _context.CreateEntity()
                     .AddInput((int)pos.x, (int)pos.y);
            }
        }
    }

    // ~~~~~~ OTHER SYSTEMS EXECUTE - PROCESS THE ENTITIES CREATED HERE ~~~~~ //

    // all other systems are done so we can destroy the input entities we created
    public void Cleanup() {
        // group.GetEntities() always provides an up-to-date list
        foreach(var e in _inputs.GetEntities()) {
            _context.DestroyEntity(e);
        }
    }
}
```