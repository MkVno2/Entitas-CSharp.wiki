# Overview
Entitas is fast, light and gets rid of unnecessary complexity. There are less than a handful classes you have to know to rocket start your game or application:

* [Entity](#Entity)
* [Context](#Context)
* [Group](#Group)
* [Collector](#Collector)

```
+------------------+
|     Context      |
|------------------|
|    e       e     |      +-----------+
|        e     e---|----> |  Entity   |
|  e        e      |      |-----------|
|     e  e       e |      | Component |
| e            e   |      |           |      +-----------+
|    e     e       |      | Component-|----> | Component |
|  e    e     e    |      |           |      |-----------|
|    e      e    e |      | Component |      |   Data    |
+------------------+      +-----------+      +-----------+
  |
  |
  |     +-------------+  Groups:
  |     |      e      |  Subsets of entities in the context
  |     |   e     e   |  for blazing fast querying
  +---> |        +------------+
        |     e  |    |       |
        |  e     | e  |  e    |
        +--------|----+    e  |
                 |     e      |
                 |  e     e   |
                 +------------+
```

## <a name="Entity"></a>Entity
An entity is a container holding data to represent certain objects in your application. You can add, replace or remove data from entities in form of `IComponent`. Entities have corresponding events to let you know if components were added, replaced or removed.

Here's how you can interact with an entity. To enjoy a more natural and more readable API, simply use the code generator that comes with Entitas. In this example you can see some generated methods for `PositionComponent`, `HealthComponent`, `MovableComponent`.

```csharp
entity.AddPosition(3, 7);
entity.AddHealth(100);
entity.isMovable = true;

entity.ReplacePosition(10, 100);
entity.ReplaceHealth(entity.health.value - 1);
entity.isMovable = false;

entity.RemovePosition();

var hasPos = entity.hasPosition;
var movable = entity.isMovable;
```

## <a name="Context">Context
The Context is the factory where you create and destroy entities. Use it to filter entities of interest.

```csharp
// Contexts.game is kindly generated for you by the code generator
var gameContext = Contexts.game;
var entity = gameContext.CreateEntity();
entity.isMovable = true;

// Returns all entities having MovableComponent and PositionComponent.
// Matchers are also generated for you.
var entities = gameContext.GetEntities(Matcher<GameEntity>.AllOf(GameMatcher.Movable, GameMatcher.Position));
foreach (var e in entities) {
    // do something
}
```

## <a name="Group">Group
Groups enable super quick filtering on entities in the context. They are continuously updated when entities change and can return groups of entities instantly. Imagine you have thousands of entities and you only want those who have a `PositionComponent` - just ask the context for this group, it already has the result waiting for you in no time.

```csharp
gameContext.GetGroup(GameMatcher.Position).GetEntities();
```

Both the group and fetched entities are cached, so even calling this method multiple times is super fast. Always prefer using groups when possible. `gameContext.GetEntities(GameMatcher.Movable)` internally uses groups, too.

Groups have events for `OnEntityAdded`, `OnEntityRemoved` and `OnEntityUpdated` to directly react to changes in the group.

```csharp
gameContext.GetGroup(GameMatcher.Position).OnEntityAdded += (group, entity, index, component) => {
    // Do something
};
```

If you want to aggregate and process changes, consider using a Collector.

## <a name="Collector">Collector
The Collector provides an easy way to react to changes in a group over time. Let's say you want to collect and process all the entities where a `PositionComponent` was added or replaced.

```csharp
var group = gameContext.GetGroup(GameMatcher.Position);
var collector = group.CreateCollector(GroupEvent.Added);
```

Later
```csharp
foreach (var e in collector.collectedEntities) {
    // do something with all the entities
    // that have been collected to this point of time
}
collector.ClearCollectedEntities();
```

To stop observing, simply deactivate the collector.

```csharp
collector.Deactivate();
```
