## GPGPU Computing Animation & Skinning测试报告

###  一、原理简介
在目前的Unity中，骨骼动画的播放和蒙皮，都非常依赖于CPU的工作，然而这两种工作，尤其是蒙皮，都是有极高并行性的，CPU本身并行能力弱也使得大规模动画绘制受到了限制，我们可以利用GPU强大的并行能力，实现动画与骨骼蒙皮与大批量动画绘制。

动画的播放分为两部分，第一部分将内存中骨骼运动曲线根据当前帧的时间读出所有骨骼的位置，并组成一个矩阵的数组，其中每个矩阵代表一个骨骼的位置信息。而蒙皮则是根据每个顶点包含的骨骼索引和权重，去读取骨骼的坐标矩阵，并混合多个矩阵，最终用矩阵乘法获得顶点蒙皮后的位置。

在了解了骨骼动画的工作原理之后，我们可以将工作分为三个部分，即生成工具，动画播放与角色渲染。生成工具需要将美术提供的动画转变为贴图或二进制的格式，这样可以在GPU中直接作为Texture2D或StructuredBuffer读取，动画播放阶段会处理动画的状态，比如根据deltaTime推进时间轴，并将状态放到另一个StructuredBuffer中，最后蒙皮到储存顶点的StructruredBuffer中，然后Draw Instance Indirect完成绘制，整个绘制几乎没有CPU消耗，甚至绘制也是一次性完成，对于优化CPU瓶颈的游戏来说，帮助非常大。
参考链接：https://zhuanlan.zhihu.com/p/50640269

### 二、测试内容

本次主要针对四种实现Animation的方式进行性能上的测试。

> 1、Unity Animation

Unity原生的Animation。

> 2、Compute Shader

利用Compute Shader进行所有骨骼数据以及顶点位置的计算，而最终在模型材质的shader中，不需做任何计算，直接读取Compute Shader中计算好的顶点位置即可。

> 3、VF Shader

将所有的计算都放在模型材质的shader中。

> 4、使用顶点位置的烘焙贴图

在烘焙贴图时，不是烘焙骨骼数据，而是直接将顶点数据烘焙在贴图中，在shader中直接读取顶点位置即可。

###  三、测试结果
测试模型数据：

![Test3](https://github.com/Nicholas10128/AAAResearch/blob/master/Images/GPGPU/Test3.png?raw=true)

Compute Shader和VFShader的骨骼数据贴图信息

![Image1](https://github.com/Nicholas10128/AAAResearch/blob/master/Images/GPGPU/Image1.png?raw=true)

顶点数据的贴图信息
          
![Image2](https://github.com/Nicholas10128/AAAResearch/blob/master/Images/GPGPU/Image2.png?raw=true)	 

分别对iOS和Android进行测试

1、iOS测试

iOS测试使用的测试机是iPhone7，操作系统版本为iOS11.2.6。

逐渐增加测试模型的数量，查看帧率，测试结果如下：（正常情况下帧率为30帧）

![Test1](https://github.com/Nicholas10128/AAAResearch/blob/master/Images/GPGPU/Test1.png?raw=true)
 
2、Android测试
Android测试使用的测试机是Samsung Galaxy S8，操作系统版本是Android 8.0.0。
逐渐增加测试模型的数量，查看帧率，测试结果如下：（正常情况下帧率为60帧）
 
![Test2](https://github.com/Nicholas10128/AAAResearch/blob/master/Images/GPGPU/Test2.png?raw=true)


###  四、测试结论
根据帧率观察，在同等情况下，使用顶点纹理实现动画的效率最高，其次是使用Compute Shader和骨骼数据计算顶点位置的方式，再其次是在VFShader中直接计算顶点数据，而Animation的效率是最低的。证明使用GPU计算动画，确实能够提升效率。
需要注意几个点：

1、在Unity中，内置了GPU Skinning的功能，在PlayerSettings中可以选择开关GPU Skinning的功能。

![Result1](https://github.com/Nicholas10128/AAAResearch/blob/master/Images/GPGPU/Result1.png?raw=true)
 
开启GPU Skinning后，Unity会根据一定的策略对动画做优化，此次测试过程中为了得到更加精确的测试结果，均不开启GPU Skinning功能。（从OpenGL ES 3.0 开始支持 GPU Skinning）

2、在Compute Shader中，当计算时使用了过多的寄存器时，可能会导致效率的下降，因此在计算过程中，需要尽量简化计算，只计算需要的关键数据，尽可能使用少的寄存器。此次测试中只保留了顶点位置和UV两个数据，没有进行法线切线的计算。

3、虽然使用顶点纹理实现动画帧率最高，但动画的贴图烘焙量也是最大，对带宽还是有一定影响。

###  五、问题记录
测试过程中，在打包时碰到了一些问题。

1、当Shader中片元着色器的返回值设half时，iOS运行游戏时会报错。 

在Android下没有这个问题。

![Issue1](https://github.com/Nicholas10128/AAAResearch/blob/master/Images/GPGPU/Issue1.jpg?raw=true)

2、在打包时发现有模型Mesh切线信息丢失的问题。后来查了一下发现在PlayerSettings中有一个Optimize Mesh Data的选项，勾选了之后Unity在打包时会对Mesh信息做优化，删除部分它认为无用的Mesh信息，而切线信息就被删除了。关闭这个选项后打包就有切线信息了。此设置与 Model 中的 Optimize Mesh无关，Optimize Mesh是重新面片排序。

![Issue2](https://github.com/Nicholas10128/AAAResearch/blob/master/Images/GPGPU/Issue2.png?raw=true)
 

###  六、疑惑

1、在PC版本上进行测试，10W个模型的情况下，VFShader方式为24帧，CS方式为20帧，与手机测试的结果不匹配，问题待跟进。

2、Shader会因为寄存器的原因导致帧率下降的原因还待确定，没有直接证据证明是这个原因。


