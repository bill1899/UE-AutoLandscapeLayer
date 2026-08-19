# UE自动地形层（The process of the UE AutoLandscapeLayer）

## 一、概述

**使用的技术：材质蓝图、Landscpe、Landscape Grass、PCG、GAEA**

在这个自动地形层中，主要围绕材质蓝图和Lanscape编辑器来制作，Landscape Grass负责场景中不可交互的植被网格实例化渲染，而PCG负责场景中可交互植被网格的生成与渲染，GAEA主要用来制作地形高度图。另外，由于该着色器复杂度比较高，后续还会使用RVT降低该着色器的复杂度，这样能提升运行时的效率。

---

## 二、整体结构

在项目中截取了整个着色器的核心部分，截图内容展示如下：

<p align="center">
    <img src="Image/材质蓝图1.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面的截图主要可以划分为两个核心区域，分别是左侧不同图层的评论气泡和右侧的评论气泡，这两个区域是根据不同的职责划分而成的。左侧的区域主要负责每一层材质的PBR效果，右侧区域是根据不同的规则条件切换材质图层，以及后续使用RVT优化着色器复杂度和根据不同的材质生成LandsacpeGrass。它的大致流程图展示如下：

```mermaid
flowchart TD
    A[自动地形材质流程]
    A --> B[PBR制作阶段]
    B --> C[规则制定阶段]
    C --> D[植被生成阶段]
    D --> E[性能优化阶段]
    E --> F[PCG阶段]
    F --> G[渲染输出]

    subgraph B[PBR制作阶段]
        direction LR
            B1[基础颜色贴图] 
            B1 --> B2[法线贴图]
            B2 --> B3[环境光遮蔽贴图]
            B3 --> B4[粗糙度贴图]
            B4 --> B5[金属度贴图]
    end

    subgraph C[规则制定阶段]
        direction LR
            C1[坡度过度规则]
            C1 --> C2[高度过度规则]
            C2 --> C3[纹理过度规则]
    end

    subgraph D[植被生成阶段]
        direction LR
            D1[第一层植被]
            D1 --> D2[第二层植被]
            D2 --> D3[第三层植被]
            D3 --> D4[第四层植被]
    end

    subgraph E[性能优化阶段]
        direction LR
            E1[RVT纹理]
            E1 --> E2[Lumen实时全局光照]
            E2 --> E3[距离剔除]
            E3 --> E4[纹理压缩]
            E4 --> E5[LOD切换]
    end
```

---

## 三、PBR制作阶段

### 1、整体流程

在给每个地形层制作PBR时，都需要使用一些参数来控制调节每张贴图的最中效果，每个贴图的调节内容参数，可以用下面这个流程图展示，同时这也是在UE中制作一个master material的主要流程。

```mermaid
flowchart TD
    A[PBR制作]
    A --> B[基础颜色贴图参数]
    B --> C[法线贴图参数]
    C --> D[环境光遮蔽贴图参数]
    D --> E[粗糙度贴图参数]
    E --> F[金属度贴图参数]

    subgraph B[基础颜色贴图参数]
        direction LR
            B1[亮度]
            B1 --> B2[饱和度]
            B2 --> B3[对比度]
            B3 --> B4[色调]
    end

    subgraph C[法线贴图参数]
        direction LR
            C1[法线强度]
    end

    subgraph D[环境光遮蔽贴图参数]
        direction LR
            D1[环境光遮蔽强度]
    end

    subgraph E[粗糙度贴图参数]
        direction LR
            E1[粗糙度最小值]
            E1 --> E2[粗糙度最大值]
    end

    subgraph F[金属度贴图参数]
        direction LR
            F1[金属度强度]
    end
```

### 2、核心结构

<p align="center">
    <img src="Image/材质蓝图2.png" width="60%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面截图中的材质函数是一个抽象过后的关于地形材质处理的模板函数，它适用于任何具备完整PBR贴图的材质，其中：

- Albedo：材质基础颜色贴图，是一个`TextureObject`对象，即2D纹理数组。
- Tile：设置材质的平铺方式。
- RandomScale：材质的随机缩放量。
- RandomOffset：材质的随机偏移量。
- EnableRandomRotation：是否启用材质随机旋转，是一个`bool`参数。
- RandomRotation：材质随机旋转量。
- Handle：一个`vec3`参数，其中内部三个数值分别表示基础颜色的亮度、饱和度和对比度。
- Tint：一个`vec3`参数，表示基础颜色的色调。
- EnableSpecular：是否启用高光参数，是`bool`参数。
- ControlSpecular：控制材质的高光强度。
- NormalTexture：材质法线贴图。
- NormalStrength：法线的强度。
- ORDTexture：环境光遮蔽、粗糙度、置换的通道打包纹理，有些材质会变为ORMTexture这表示该通道打包纹理中置换贴图更改为了金属度贴图。
- AOStrength：环境光遮蔽强度。
- MinRoughnessStrength：粗糙度最小值。
- MaxRoughnessStrength：粗糙度最大值。

### 3、优化方案

#### 优化方案一：TextureBombing
在为地形制作材质时，当地形足够大且纹理平铺足够多时，就会产生纹理重复现象，这会让整个地形观感急剧下降不真实性直线升高，此时用于打破这个现象的方式就是**TextureBombing**，它又被为纹理炸弹，旨在通过随机缩放、旋转、偏移纹理打破纹理平铺的重复感让场景更加真实。

<p align="center">
    <img src="Image/材质蓝图3.png" width="50%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面的截图就是**TextureBombing**的自定义着色器版本，这里我们只使用了随机偏移和旋转，在绝大多数情况下偏移和旋转就已经足够打破纹理的重复性了，为了降低着色器复杂度这里可以不再使用随机缩放。在这个着色器中：

- UV：表示材质的纹理坐标。
- Tile：表示纹理的平铺大小。
- OffsetStrength：代表偏移强度。
- RotationStrength：代表旋转强度。


#### 优化方案二：TriplanarProjection

<p align="center">
    <img src="Image/材质蓝图4.png" width="50%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

在制作地形材质时，当地形高度图距离最近的两个像素点之间的值相差越大，那么就意味着这段地形坡度陡峭，就会形成悬崖地形，然而这就会产生一个严重的问题：**材质的纹理会随着陡峭的悬崖不再正常，它会产生拉伸和畸变，这时就会导致整个地形变得很难看**。此时有一个解决方案应运而生，该方案就是**TriplannarProjection**（又称：三平面投影），它的目标就是解决场景中陡坡或者悬崖的纹理拉伸畸变问题，原理也很好理解：就是分别计算陡坡在X、Y、Z三个轴所占的权重，接着将三个权重分别乘以采样的纹理图像得到贡献，最后再将所有贡献进行线性插值得到最后的效果。其中：

- Albedo：表示使用的基础颜色贴图。
- TriplannarBlendSharpness：控制三平面混合锐度。
- TriplannarTile：平铺大小和方式
- Handle：处理三平面后基础颜色的亮度、饱和度、对比度。
- Tint：处理基础颜色的色调。
- EnableSpecular：是否启用镜面高光。
- ControlSpecular：控制镜面高光的强度。
- NormalTexture：三平面投影的法线贴图
- NormalStrength：法线强度控制。
- ORDTexture：通道打包纹理，包含环境光遮蔽、粗糙度以及置换信息。
- AOStrength：环境光遮蔽强度控制
- MinRoughnessStrength：粗糙度的最小值
- MaxRoughnessStrength：粗糙度的最大值

---

## 四、规则制定阶段

### 1、坡度规则

<p align="center">
    <img src="Image/材质蓝图5.png" width="50%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面的截图就是坡度过度规则的材质函数，它的构成很简单，仅仅只有四个参数来约束过度规则。

- BaseLayer：材质属性，需要接受一个完整的材质输出。
- SlopeMaterial：坡度的材质属性，也需要一个完整的材质输出。
- SlopeMaskStrength：控制坡度遮罩的强度。
- SlopeMaskSharpness：控制怕坡度遮罩的锐度。
- GrassSlopeMaskResult：控制植被坡度遮罩的范围，用于后续植被的生成规则。

<p align="center">
    <img src="Image/材质蓝图6.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面的截图就是坡度遮罩材质函数的具体内容，通过这张图片可以明白它的工作原理：让地形中每个顶点的法线方向与世界空间的Z轴（即法线方向）计算点积结果，再把这个结果作为线性插值的系数，混合基础材质和坡度材质，同时使用两个参数来控制衔接处的强度和锐利度，让过度更加自然。同时这个结果也可以作为植被的生成规则用来控制植被的生成范围。

### 2、高度规则

<p align="center">
    <img src="Image/材质蓝图8.png" width="50%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面截图就是高度过度规则的材质函数，其中有两个参数：

- HeightOffset：高度位移量，这里是指世界空间的高度位置。
- HeightFalloff：高度过度量，通常用来平滑过度两个材质的衔接区域。

<p align="center">
    <img src="Image/材质蓝图7.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

而这个就是高度过度规则的材质函数，它的内部内容要比坡度规则简单一点，原理就是：获取地形的顶点在世界空间的高度位置，用两个参数分别控制它的高度位置量和过度量，最后最为线性插值的系数来混和不同的材质属性。

### 3、优化方案

虽然给这个地形材质制定好了材质的过度规则，但是特定的场景中还需要进一步的设定过度规则，比如在这个项目中就存在雪地地形，这是一种特殊的地形，现有的过度规则不能完全适配它，原因在于高度规则是使用世界空间高度值来过度不同材质地形，只要确定了过度的具体条件，那么过度后的两侧就会完全被其他材质所覆盖，但是在现实世界中雪地并不是固定不动的，当地形存在倾斜并且角度足够大时，雪就无法堆积此处的材质应该为土壤或者岩石的材质，所以这时的优化方案就是将坡度和高度规则共同作为地形的过度条件，这样就会让场景更加真实。

<p align="center">
    <img src="Image/材质蓝图9.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面整张图片就是将高度和坡度作为过度规则后的材质函数结构。这个函数由于整合了坡度材质函数和高度材质函数的内容，所以它看起来也会更复杂一些。

- BaseMaterial：基础层的材质属性。
- TopMaterial：上层的材质属性。
- HeightOffset：高度位置量。
- HeightFallOff：高度过度量
- SlopeMaskStrength：坡度遮罩强度。
- SlopeMaskSharpness：坡度遮罩锐度。

<p align="center">
    <img src="Image/材质蓝图10.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

它的内部结构如上图展示，首先计算处地形坐标的世界空间的高度过度规则，然后是坡度过度规则，之后使用减法运算排除不符合不符合坡度规则的坐标点，最后将整个计算的结果作为线性插值的系数，用于混合不同的材质属性。这样就能很好的避免在陡坡处仍能堆积雪的反物理现象。

---

## 五、植被生成阶段

### 1、生成规则
植被生成阶段是整个流程中难度最低的阶段，由于UE引擎已经将地形材质和地形草植被通过材质蓝图给整理好了，这使得在植被生成的的实际操作中变得十分容易。

<p align="center">
    <img src="Image/材质蓝图11.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面的截图就是地形草类型的植被生成规则，这里复用了之前制定的高度规则和坡度规则，这些规则会约束植被生成在规定的高度区域和坡度范围，脱离规则的区域的植被就会被禁止生成。接着就如下图所示的那样，通过两个静态开关参数来控制是否启用地形草植被，到这一个完整的地形植被也就设置成功了，后续新增地形只需复用之前的高度和坡度材质函数设置生成规则就行了。

<p align="center">
    <img src="Image/材质蓝图12.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

### 2、优化方案

由于我们使用的是地形顶点坐标作为规则制定的核心的条件，这会导致在规则条件相同的区域生成不该生成的植被，比如在高度和坡度完全相同的一片区域，一半是草地地形，另一半是雪地碎石地地形，如果用上面的生成规则生成植被，那么在随时地形也会生成花草植被，这同样也违反了现实世界的物理规则，让场景的真实性极度下降。这时的结局方案是使用`LandscapeSample`节点，这个节点会采样你输入的某一个层地形的名称（注意：该节点的名称必须与地形层的名称完全一致），这时植被就会正确的生成植被在草地地形的一边，碎石地地形完全不会生成任何植被。

<p align="center">
    <img src="Image/材质蓝图13.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

正如上面图片展示的那样，如果地形被分成了Grass、Tree、Rock三层，且这三层在同一个区域和相同的生成规则下，那么为了避免植被重叠或者生成错误，此时使用`LandscapeGrass`和`LandscapeSample`节点就可以有效的规避这些问题。更重要的是如果后续需要使用到**PCG生成**，那么UE也在PCG图表中提供了`GetTextureData`节点用来搭配这两个节点实现程序化生成效果。

---

## 六、性能优化阶段

当这个完整的地形材质蓝图制作完成后把这个材质赋予给场景中的Landscape地形，除了在高端机型上可能不会出现明显掉帧状况，其他大多数情况下都会出现帧率下降问题。其实出现这种问题是必然的，纵观整个着色器你会发现整个过程中采样了很多次纹理图像，还要逐顶点计算**TextureBombing、TriplannarProjection、SlopeMask和heightMask**等优化手段，甚至后续还添加了**landscapeGrass**的生成，这些都会让着色器复杂度进一步升高，当着色器复杂度变高时，自然的运行性能就会降低，帧率也会有所下降。但也有多种方式来提高性能。

### 1、RVT纹理

首先提高性能的第一种办法就是使用**Runtime Virtual Texture**（即运行时虚拟纹理，简称RVT），传统的纹理采样的局限在于：**每创建一个实例都会对纹理进行一次采样，这个采样在硬件层被视为一次从CPU到GPU的数据传输，数据传输意味着拷贝操作就必然会进行内存读写，更加不好的是CPU与GPU之间是两个独立的体系，没有共享的内存，这就需要建立一座CPU和GPU都可以访问的中转站，这个中转站允许CPU和GPU上传和读取数据**。这样一来拷贝操作进行了两次，读写操作也进行了四次，但这只是一次纹理采样过程。当创建的实例越多时，这样的传输步骤就会变得越来越多，那么性能也只会越来越差。而RVT则不同，它的原理是：**利用现代GPU的特性，让CPU把纹理数据上传一次到中转站，GPU从中转站读取数据到本地内存，后面使用GPU与GPU之间数据传输或者直接使用GPU的子通道，减少拷贝甚至将拷贝改为引用的操作**。这样操作极大的降低了运行时的开销，后续只要这个纹理数据没有从GPU中卸载，无论你新建多少实例，CPU与GPU之间的拷贝只会发生一次。这也是RVT为什么能显著降低着色器复杂度，提高性能的原因。

<p align="center">
    <img src="Image/材质蓝图14.png" width="50%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面的截图就是场景在未使用RVT时将视图切换为**着色器复杂度**视图的景象，根据下方的滑条内容可以了解到当前的着色器复杂度很高，渲染性能很差。此时就需要使用RVT来优化着色器复杂度，从而提高场景的性能。

<p align="center">
    <img src="Image/材质蓝图15.png" width="60%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
    <img src="Image/材质蓝图16.png" width="60%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

在这里先将之前配置好的材质属性连接到运行时虚拟纹理输出节点，之后在到内容侧滑菜单中新建一个RVT纹理，接着在这里的虚拟纹理采样节点采样新建的RVT纹理，最后使用重命名节点缓存RVT的输出。后续过程如下图所示，使用一个静态开关参数控制RVT的启用，最终连接到材质输出节点，然后再切换到**着色器复杂度**视图，你能看到整个场景从之前的红色变成了墨绿色，结合下方的滑条内容法线着色器复杂度的确被降低了，场景性能也有所上升。

<p align="center">
    <img src="Image/材质蓝图17.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
    <img src="Image/材质蓝图18.png" width="60%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>



### 2、距离剔除

距离剔除是优化场景性能的核心手段之一，它能通过计算场景中物体到达摄像机的距离来确定哪些物体需要保留，哪些物体需要被剔除，对植被使用距离剔除是它最常用的场景。

<p align="center">
    <img src="Image/地形草设置1.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面的图片展示的内容就是地形草的编辑界面，这里重点关注编辑器中的**起始剔除距离、结束剔除距离、最小LOD**，这三个选项就是跟距离剔除强相关的设置项。

- 起始剔除距离：该设置项表示地形草网格体在到达这个距离范围之后才开始进行植被剔除。
- 结束剔除距离：该设置项表示地形草网格体在这个距离范围之外就会被完全剔除，不再渲染显示。
- 最小LOD：该设置项就是网格体LOD切换的核心设置项，一般情况下当网格体存在多个LOD层级时，这里默认值设置为-1，当该值为-1时UE引擎会自动根据距离切换网格体的LOD。

本质上这三个设置项是一起搭配使用的，在开放世界大地图场景中，这三者更是紧密绑定在一起，在**起始剔除距离**之内引擎会自动将最小LOD设置为0，此时网格体完全没有减面；在**起始剔除距离和结束剔除距离之间**引擎将根据这段距离自动分配剩下的LOD层级；而在**结束剔除距离之外**引擎不再渲染网格体会直接完全剔除网格体。下面这张图片将清晰的展示它们配合的场景结果，能很清楚看清远处有一条圆弧分割线，分割线往内越靠近摄像机，网格体细节越来越多；而分割线之外远离摄像机完全没有任何的植被网格体，此时它们已经被完全剔除了。

<p align="center">
    <img src="Image/地形草设置2.png" width="60%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

当然值得一提的是在地形草编辑界面中，除了这三个选项可以提升性能外，还有几个设置项也能提升性能。它们分别是：**草地密度、投射动态阴影**。一个用于控制植被的生成数量，另一个控制植被阴影的生成，这两个同样也很考验性能，合理设置它们可以有效提高场景性能。


### 3、纹理压缩

纹理压缩也是一个优化场景性能的手段，它通过压缩纹理的通道数量来减少纹理占用的空间大小和传输时带宽的大小，任何纹理在计算内存中都是一个数组每个像素在都占有四个数据量，而每个数据都为4字节大小的浮点数，那么这一张1k大小拥有完整RGBA通道且颜色数据值为**R16G16B16A16**的图片所占内存大小为**16777216Byte**换算成计算机常用单位也有**16.78MB**大小，不要觉得这个大小不值一提，要知道这还仅仅是1k大小的图片，在现在的次世代场景中大部分的纹理贴图大小都高达4k甚至有些高达8k，这样的项目随便一张纹理图片都高达上百MB甚至用GB作为单位。当图片大小足够大时，纹理采样的环节开销就会增加，采样开销一旦增加那整个性能就会下降。这时压缩纹理就显得尤为重要，比如一张粗糙度贴图，它虽然有3个或4个颜色通道，但是每一个通道记录的数据完全一样，实际上也就只需要单个通道，那么这里就可以压缩纹理让它变为单通道灰度纹理，此时纹理大小就变为**4.19MB**内存大小降为原来的四分之一，采样时速度的变快同时，多余的带宽节省下来还能用来采样其他纹理。


### 4、通道打包

<p align="center">
    <img src="Image/纹理压缩设置1.png" width="60%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

比如在上面这张截图中，它的内容是一张ORM贴图，从开头大写字母可以知道，它存储的时AO、Roughness、Metallic数据，原因是因为这三张贴图都是RGB通道完全相同的贴图，所以在外部软件中比如PhotoShop、Blender中把这三张贴图的数据用一张贴图的三个不同通道打包起来就制作成了通道打包贴图。它的好处是能进一步减少纹理采样的次数。如果说一个材质包含完整的BaseColor、Normal、AO、Roughness、metallic、甚至displacement贴图，即使提前进行了纹理压缩，但仍然改变不了着色器中的采样次数，传输的开销依然存在，但如果使用了通道打包纹理就可以用一张具备RGBA的图像，一次性存储AO、Roughness、metallic、displacement四张贴图，着色器的采样次数就会从之前的6次变为后续的3次，传输次数变为一半，对于性能的提升肯定毋庸置疑的。

---

## 七、PCG阶段

PCG是UE引擎最近的特性目前官方标注为仍处于测试阶段，既然它已经作为插件供开发者使用，那么就说明相应的功能已经具备。我在实际使用PCG的过程中也觉得它功能很多，而且有一部分内容可以和材质蓝图以及Landscape编辑模块联动，用法是多种多样的。该项目中主要是将它与Landsacape的地形顶点数据结合使用，并且主要使用的是PCG的CPU生成，起始从UE5.2开始PCG就开始支持部分节点使用GPU生成，由于GPU生成需要使用**HLSL**着色器语言通常还需要与**世界分区**搭配使用，同时CPU与GPU之间的数据传输存在性能开销，这就意味着PCG的GPU生成适合开放世界大地图而非小地图。但也多亏它的存在使得制作场景的时间降低了很多。

<p align="center">
    <img src="Image/PCG图表1.png" width="80%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

上面截图就是场景中树木和石头的生成规则，这些规则都基于地形顶点数据制定，比如用高度控制树木的种类，坡度控制树木生成的范围，避免生成出现违法物理规则的树木实例。但同样需要提及的是，PCG绝非是专用于生成森林的工具，只要满足大面积且重复存在的网格体，都可以用PCG制定生成规则来创建，这就是PCG强大的地方。它本质是网格体生成管线，其底层是基于**Computer Pipeline**定制而来的，几乎和Niagara系统的底层同源，只不过一个基于**点数据**来生成网格体，另一个基于**材质**来构建特效。

---

## 八、渲染输出阶段

这个阶段会将所有的地形图层连接到着色器的最终输出，从而让这个着色器能够创建材质实例提供给Landsacpe编辑器使用，这样就可以使用地形笔刷在绘制地形时将材质自动应用上去。

<p align="center">
    <img src="Image/渲染输出1.png" width="70%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

在给该材质创建材质实例之前，先通过`LandscapeLayer Blend`节点将定义好的四层材质和自动地形材质进行混合，最后将最终输出节点更改为**材质属性**并将混合后的结果连接到执行引脚。这样意味着在使用笔刷雕刻地形时不仅可以让着色器自动应用材质，还允许设计师手动切换材质绘制笔刷自定义绘制。这极大的提高了制作地形时的灵活性，或许也能让场景变得更加美观。

<p align="center">
    <img src="Image/渲染输出2.png" width="70%" alt="Material" style="border-radius:10px; border:1px solid #dddddd">
</p>

在使用材质实例并导入地形编辑器中生成地形材质图层资产后，就会出现这五个图层选项，虽然它们的界面显示的是同一层材质，但这似乎是UE的一个bug，当实际在场景中绘制这五层材质层时，它们是能正常工作的，所以几乎可以忽略这一bug，因为它对最终结果没有太大的影响。

---

## 九、总结

到此这个地形材质项目就已经完结，上面的所有内容都是在讨论这套材质的内部工作原理以及使用方法，整个项目的门槛也算中等难度，制作它时需要具备一定的材质、地形、RVT和PCG知识，同时还需要具备类似**GAEA**的地形制作软件知识，是典型的多模块混合项目。它的优势也很明显：

- 1、扩展性强：由于在材质蓝图中大量使用了材质函数封装计算过程，这也让整个项目能够轻松复用这些函数，在创建新的地形材质层属性时只需要使用新增一套PBR贴图并使用这些函数，完全不用改动之前的节点连线，符合**开闭原则**。
- 2、自动化程度高：在使用这个地形材质雕刻地形时，不需要频繁切换编辑器模式来放置植被，由于提前设置好了生成规则，地形草和PCG会自动根据规则生成相应的植被。

当然，该项目也仍存在不足的地方：

- 1、静态性强：由于该项目完全使用材质蓝图，没有使用材质参数集和动态材质实例，导致它无法与蓝图联合，这意味着场景中的数据无法进行更新，自然它制作出来的场景只能是静态的场景，几乎没有交互性。
- 2、优化可能性：这个地形材质中虽然使用了多种优化方案来提高场景性能，但是还有提升空间，比如还可以使用虚拟纹理进一步提高场景的性能，甚至还有一些可行方案。

总的来说，该项目到目前来说完成度十分高，在使用UE5.6版本运行时也很流畅，当然后面还有很多方案让这个场景更加完善，但我想说的是把这个作为往更深方向探索的基础是非常不错的，接下来基于它往更深的方向探索也会变得容易许多。