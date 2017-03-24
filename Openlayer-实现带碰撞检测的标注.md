### 为什么做标注
首先，说明下为什么要做这个工作，Openlayer不像Mapbox那样自带碰撞检测的标注，所以很多时候需要依赖于GeoServer这样的服务器来提供矢量要素服务和标注。标注呢，是展现POI信息的重要手段，一般可以通过在GeoServer 这样的服务器中配置SLD图层样式来提供标注。通过后端渲染，然后把带有标注的切片返回前端进行展现。在这种情况下，前端是不参与标注生成的。 但这种情况下标注就不可交互，所以想尝试下为Openlayer提供一个方便的前端标注工具。

### 如何实现
![Label_FlowChart](https://github.com/alex2wong/Jqmap2/blob/master/Asset/label_flow.png?raw=true)
上图是我设计的**标注碰撞检测流程**，其中主要涉及到几个关键问题：
1. 如何判定标注碰撞了
2. 如何实现**图层的权重**，或者同一个图层中要素的权重
3. 如何提高计算性能

#### 碰撞检测
关于第一个问题，最简单的解法是计算标注之间的距离，也就是两个标注的**中心点距离和阈值**的关系。如果小于我们设定的阈值，那就判定为碰撞了，应该隐藏权重低者。图示和公式如下：
![distance strategy](https://github.com/alex2wong/Jqmap2/blob/master/Asset/label_flow2.png?raw=true)
对于某一个需要判定的标注，计算ta和其他已经确认为可渲染的标注间的距离（dist），并且计算当前标注的字符长度*与resolution相关的常量作为bufferDist，确认都没有碰撞才能安全渲染，并且加入VisitedLabels数组。

#### 图层权重
TODO
#### 提高性能
TODO

### 如何使用
本工具最后想简单封装为一个静态类，可通过options配置，并作为标注的生成函数使用。已经实现多图层碰撞检测。
可控制的参数包括：

