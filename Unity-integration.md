# Entitas生成器简介

Entitas.Unity.CodeGenerator提供了一个自动生成代码的方法，你可使用在菜单的 Tools->Entitas->Generate选项来调用它。

![Entitas.Unity.CodeGenerator](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity-MenuItems.png)

它还会插入Entitas首选项，您可以在其中指定保存生成的文件的文件夹路径。您可以指定多个上下文，并为您生成相应的上下文和上下文属性。

![Entitas.Unity.CodeGenerator](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Preferences.png)

# Entitas其他界面介绍
Visual Debugging使您能够在Unity Editor中实际查看和检查所有实体。使用生成Contexts.context或添加ContextObserver到您的上下文。就这么简单

```csharp
#if (!ENTITAS_DISABLE_VISUAL_DEBUGGING && UNITY_EDITOR)

var context = Contexts.sharedInstance.game;
var contextObserver = new Entitas.VisualDebugging.Unity.ContextObserver(context);
Object.DontDestroyOnLoad(contextObserver.gameObject);

#endif
```

使用后ContextObserver，上下文及其实体将自动显示在层次结构中。

![Entitas.Unity.VisualDebugging-Preferences-Hierarchy](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Hierarchy.png)

![Entitas.Unity.VisualDebugging-ContextObserver](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-ContextObserver.png)

尽管实体不是游戏对象而组件不是MonoBehaviours，但您可以像检查组件一样检查它们。将列出所选实体的所有组件，并公开其所有字段。您可以在运行时操作或删除组件，甚至可以销毁它们的根实体。支持所有的默认的Unity drawers，您可以轻松创建自己的drawers ITypeDrawer来绘制自定义对象。
 [查看如何实现它](https://github.com/MkVno2/Entitas-CSharp-OYM/tree/master/Entitas.Unity/Assets/Entitas/Unity/VisualDebugging/Entity/Editor/TypeDrawer)

![Entitas.Unity.VisualDebugging-Entity](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Entity.png)

当您选择多个实体时，您可以手动销毁其中一些实体或批量销毁所有实体。

![Entitas.Unity.VisualDebugging-Entity-MultiTarget](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Entity-MultiTarget.png)

Entitas.Unity.VisualDebugging还会插入Entitas首选项，您可以在其中指定用于保存生成IDefaultInstanceCreator和ITypeDrawer实现的文件夹。

使用DebugSystems时Systems，您可以轻松监控所有系统，更轻松地识别运行比较慢的系统。

![Entitas.Unity.VisualDebugging-DebugSystems](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-DebugSystems.png)

了解更多 [示例项目](https://github.com/sschmid/Entitas-CSharp/wiki/Example-projects)