### 为什么做标注
首先，说明下为什么要做这个工作，Openlayer不像Mapbox那样自带碰撞检测的标注，所以很多时候需要依赖于GeoServer这样的服务器来提供矢量要素服务和标注。标注呢，是展现POI信息的重要手段，一般可以通过在GeoServer 这样的服务器中配置SLD图层样式来提供标注。通过后端渲染，然后把带有标注的切片返回前端进行展现。在这种情况下，前端是不参与标注生成的。 但这种情况下标注就不可交互，所以想尝试下为Openlayer提供一个方便的前端标注工具。

### 如何实现
![Label_FlowChart](https://github.com/alex2wong/Jqmap2/blob/master/Asset/label_flow.png?raw=true)<br>
上图是本项目设计的**标注碰撞检测流程**，其中主要涉及到几个关键问题：
1. 如何判定标注碰撞
2. 如何实现**图层的权重**，或者同一个图层中要素的权重
3. 如何提高计算性能

#### 碰撞检测
关于第一个问题，最简单的解法是计算标注之间的距离，也就是两个标注的**中心点距离和阈值**的关系。如果小于我们设定的阈值，那就判定为碰撞了，应该隐藏权重低者。图示和公式如下：
![distance strategy](https://github.com/alex2wong/Jqmap2/blob/master/Asset/label_flow2.png?raw=true)
对于某一个需要判定的标注，计算ta和其他已经确认为可渲染的标注间的距离（dist），并且计算当前标注的字符长度*与resolution相关的常量作为bufferDist，确认都没有碰撞才能安全渲染，并且加入VisitedLabels数组。

#### 图层权重
图层权重，OpenLayer默认情况下是先渲染ZIndex 较低的图层，所以ZIndex较低的图层中feature将会先进入碰撞检测，优先级较高。
图层中要素间的权重需要在option的权重字段中配置 TODO
#### 提高性能
TODO

### 如何使用
本工具将简单封装为一个静态类，可通过option配置，并作为标注的生成函数使用。
可控制的参数包括：
<table>
<tr><td>option字段名称</td><td>用途</td><td>示例</td>
</tr>
<tr><td>maxRes</td><td>小于此分辨率才显示标注文字</td><td>2000</td>
</tr>
<tr><td>field</td><td>用于作为标注的字段</td><td>"name"</td>
</tr>
<tr><td>Classfield</td><td>用于作为标注优先级的字段，即权重</td><td>"class"</td>
</tr>
<tr><td>size</td><td>字体大小, 用于计算buffer大小</td><td>"16px"</td>
</tr>
<tr><td>chinese</td><td>中文或英文, 用于计算buffer大小</td><td>true</td>
</tr>
</table>

```
function roadStyleFunction(feature, resolution) {
  styleFunctionTimer += 1;
  return new ol.style.Style({
      stroke : new ol.style.Stroke({
        color: 'rgba(255,255,10,0.7)',
        width: 5/(feature.getProperties()["CLASS"]%40)
      }),
      // 根据配置 返回道路的文字标注！！
      text: createTextStyle(feature, resolution, {
          maxRes: 120,
          field: "NAME",
          Classfield: "CLASS",
          size: "12px",
          chinese: true
      })
  });
}
```