![Entitas](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/master/Readme/Images/Entitas-Header.png)
# 什么是Entitas？?
Entitas是一个超快速且轻量级的C＃实体组件系统（ECS）框架，专门用于Unity引擎。内部缓存和快速的组件访问使其成为首屈一指的。它还经过精心设计，可在垃圾收集环境中以最佳方式工作

# Unity安装
只需要从[Releases]下载最新的 **Entitas.zip** from (https://github.com/sschmid/Entitas-CSharp/releases), 然后复制到Unity的Assets/Entitas文件夹中. 有关在Unity中设置Entitas的更多详细说明，请查看[[step-by-step installation guide|Unity-Installation-Guide]].对于纯C＃项目，您可以下载[**EntitasPure**](https://github.com/sschmid/EntitasPure) 模板项目以快速启动和运行。

#免费和付费版
核心Entitas框架是完全免费且开源的，并附带一个可选的代码生成器，可大大减少您必须编写的样板代码量。但是，在使用它进行重构时需要小心，因为这通常会破坏生成的代码，并且在修复所有错误之前，您将无法重新生成代码。查看常见问题[[FAQ|FAQ]]的解决方法。

要完全消除此问题并帮助支持Entitas的进一步开发，您可以选择从Unity Asset Store 购买Entitas。此版本附带新的Roslyn代码生成器。即使代码中存在错误，这个独立的代码生成器也能正常工作，这使得重构完全无痛，同时也大大减少了迭代时间！查看下面的介绍视频，了解它的工作原理。

[<img src="https://img.youtube.com/vi/LGKsqSg5FHg/maxresdefault.jpg" 
alt="Entitas What's New" border="10" />](https://youtu.be/LGKsqSg5FHg)

# Roadmap & Activity

[![Throughput Graph](https://graphs.waffle.io/sschmid/Entitas-CSharp/throughput.svg)](https://waffle.io/sschmid/Entitas-CSharp)