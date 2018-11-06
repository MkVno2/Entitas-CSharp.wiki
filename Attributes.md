# 属性概述
代码生成器支持一下用于类，接口和结构的属性：
- **[Context]**: 你可以使用这个属性让它仅在特定的上下文中可以被获取; e.g., `[MyContextName]`, `[Enemies]`, `[UI]`, etc. 提高内存占用率。不仅如此，他还可以创建组件。
- **[Unique]**: 代码生成器将会提供一个额外的方法，来确保最大仅有一个实体在这个组件上存在。
- **[FlagPrefix]**: 这个属性可以给你的组件标记一个自定义的前缀。
- **[PrimaryEntityIndex]**: 可以将实体固定为一个唯一的组件值。
- **[EntityIndex]**: 可用于通过组件值寻找相对应的组件。
- **[CustomComponentName]**: 生成多个名字不同的组件继承自同一个类或者同一个接口。
- **[DontGenerate]**: 代码生成器将会跳过这个属性的组件。
- **[Event]**: 代码生成器将会为反应式的UI 生成相应的组件，系统。接口。
- **[Cleanup]**: 代码生成器将会生成一处组件或者删除组件。

## [Context]上下文属性
_你可以使用这个属性让它仅在特定的上下文中可以被获取; e.g., `[MyContextName]`, `[Enemies]`, `[UI]`, etc. 提高内存占用率。不仅如此，他还可以创建组件。_

上下文属性可以用于以下目的:
- 添加组件到默认的上下文当中.
- 添加组件到自定义的上下文当中.
- 生成一个来自组件的`class`, `interface`或`struct`.

当在一个`class`, `interface` 或者 `struct`中简单使用`[Context]`属性，代码生成器将会创造一个新的类并命名为你的"class名称"+"Component"，然后将此添加到默认上下文当中。举个例子，如果您的类被调用，则将会调用Position生成的组件PositionComponent。

如果你希望使用自定义的上下文，你必须在[Entitas首选项窗口](https://github.com/MkVno2/Entitas-CSharp-OYM/wiki/Unity-integration)定义它。创建自定义的上下文，比如'Enemies'，代码生成器将会继承默认上下文的属性，以便您可以简单的使用 `[Enemies]`在你的`class`, `interface`或`struct`作为自定义的上下文属性。你可以代码生成器的生成文件夹当中找到 `{contextName}Attribute.cs`，以查看当前已被自定义的上下文。

### 例

在Entitas首选项窗口中添加一些自定义的上下文，比如Game，GameState，Input等，然后单击 "Generate":

![Entitas.Unity.CodeGeneration](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Preferences.png)

然后，您现在可以在组件中使用新生成的上下文属性。
下面所有操作都是执行两个相同的操作：创建组件并将其添加到一个或者多个上下文当中。

```CSharp
using Entitas;
using Entitas.CodeGeneration;

[Game, Ui]
public class SceneComponent : IComponent
{
    public Scene Value;
}

[Game]
public class Bullet
{
    // Since it doesn't derive from 'IComponent'
    // it will be generated as 'BulletComponent'
}

[Meta]
public struct EditorOnlyVisual
{
    public bool ShowInMode;

    public EditorOnlyVisual(bool show) {
        this.ShowInMode = show;
    }
}
```



## [Unique]独特属性
_代码生成器将会提供一个额外的方法，来确保最大仅有一个实体在这个组件上存在。_

将这个属性添加组件上可以确保仅有一个实例在你的应用中。对于你想要使用单例的情况，这是一个不错的代替方法。如果有多个实体在Component被找到，那么它将以下面的方式抛出异常。同时它将会为组件生成一下附加属性和方法：

- `Context.{ComponentName}Entity`
- `Context.{ComponentName}.{ComponentProperty}` (non-flag components)
- `Context.Set{ComponentName}({ComponentProperty})` (non-flag components)
- `Context.Replace{ComponentName}({ComponentProperty})` (non-flag components)
- `Context.Remove{ComponentName}()` (non-flag components)
- `Context.has{ComponentName}()` (non-flag components)

### 例

定义你的组件:

```CSharp
using Entitas;
using Entitas.CodeGeneration.Attributes;

[Core] // Context name
[Unique]
public class UserComponent : IComponent {
    public string name;
    public int age;
}
```

你现在可以使用以下属性和方法：
```CSharp
var context = Contexts.core;
var e = context.userEntity;
var name = context.user.name;
var has = context.hasUser;

context.SetUser("John", 42);
context.ReplaceUser("Max", 24);
context.RemoveUser();
```

## [FlagPrefix]前缀属性
_这个属性可以给你的组件标记一个自定义的前缀。_

Works only with components that act as flags. Flag components are empty classes, therefore have no fields and act as a form of boolean flag for entities. If this attribute is used in a component with public fields it will silently fail and no custom prefix will be generated.

### Example

Create a flag component:
```CSharp
using Entitas;
using Entitas.CodeGeneration;

[FlagPrefix("flag")]
public class DestroyComponent : IComponent {
}
```
What the code generator would normally provide without the attribute:
```CSharp
entity.isDestroy = true;
```
With the `[FlagPrefix]` attribute:
```CSharp
entity.flagDestroy = true;
```
## PrimaryEntityIndex

Using this attribute on a component value will prevent duplicates of that value being used when adding that component to an entity.  In addition, an accessor function will be added to the appropriate context to allow you to quickly find an entity with a value you are looking for.

### Example

```CSharp
using Entitas;
using Entitas.CodeGeneration.Attributes;

// Core component to provide a name.  Will only allow a single entity with that name.
[Game]
public class NameComponent : IComponent {
    [PrimaryEntityIndex]
    public string value;
}

// Can use Game.GetEntityWithName("Foo");
```

## EntityIndex

Using this attribute on a component value will allow you to search the context for all entities with the component attached and specific values.

### Example

```Csharp
[Game]
public class FactionComponent : IComponent {
    [EntityIndex]
    public string name;
}
// Can now use Game.GetEntitiesWithFaction("Player");
```

## CustomComponentName

With this attribute you can generate multiple components that differ only in name and share the same public fields. All from a single definition. This can be used to to enforce uniformity across multiple components and avoid the tedious task of writing all the components individually.

### Example

The following will automatically generate PositionComponent, VelocityComponent and add them to the default context for you:
```CSharp
[Context, CustomComponentName("Position", "Velocity")]
public struct IntVector2 {
  public int x;
  public int y;
}
```

## DontGenerate

This attribute is self-explanatory, any component with this attribute will be skipped by the code generator.

### Example
```CSharp
using Entitas;
using Entitas.CodeGeneration;

[DontGenerate]
public class FutureFeatureComponent : IComponent {
}
```

## Event (aka Reactive-UI)

`[Event({EventTarget}, {EventType}, {priority})]`

Will generate additional listener interfaces and components that react to component change. Eliminate the need to write `RenderXSystem`s.

### Example
```csharp
[Game, Event(EventTarget.Self)]
public class PositionComponent : IComponent
{
  public float x;
  public float y;
}

public class GameView: Monobehaviour, IPositionListener
{
  // Function to call after adding this View to a GameEntity
  public void RegisterListeners(Contexts contexts, GameEntity entity)
  {
    entity.AddGamePositionListener(this);
  }
  
  public void OnPosition(GameEntity entity, float x, float y)
  {
    transform.position = new Vector2(x,y);
  }
}

// using the same GameController from HelloWorld tutorial
public class GameController : MonoBehaviour
{
  ...
  private static Systems CreateSystems(Contexts contexts)
    {
      return new Feature("Systems")
        // Your systems here
        .Add(new GameEventSystems(contexts));
    }
  }
}
```
In the example above, when a `GameEntity`'s position is changed, the generated `GameEventSystems` will call `OnPosition(entity, x, y);` for all subscribed listeners.

### Parameters

Using the `PositionComponent` example for ease of understanding:

**`EventTarget`**
 - `.Self`: View's `OnPosition` will be called only when the listened `GameEntity`'s position is changed.
 - `.Any`: View's `OnPosition` will be call when *any* `GameEntity`'s position is changed.

First parameter of `OnPosition` is the entity whose Position has changed.

**`EventType`**
 - `.Added` (default): Will generate `IPositionListener`.
 - `.Removed`: Will generate `IPositionRemovedListener`.

**`priority`**

Decide generated systems' execution order.

## Cleanup (Asset Store only)

There are currently two options:
- CleanupMode.DestroyEntity
- CleanupMode.RemoveComponent

`CleanupMode.DestroyEntity` will generate a system that destroys all
entities which have this component.

`CleanupMode.RemoveComponent` will generate a system that will remove
this component from all entities which have this component.

### Example
```CSharp
[Cleanup(CleanupMode.DestroyEntity)]
public sealed class DestroyedComponent : IComponent {
}
```
