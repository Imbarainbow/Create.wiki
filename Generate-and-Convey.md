
机械动力中许多机器都需要供能后才可以运行。这种能量被称为旋转动力或 _旋转_。机械动力中也有几个机器可以通过不同方式来产生旋转动力，他们通常被称为 _应力产生装置_ 。仅仅依靠应力产生装置并不能让你有效地推进模组流程，你还需要将产生的旋转动力传递给需要的机器。机械动力中有许多方块可以实现这个功能。所以你最好还是要多模块地协同发展，才能熟悉各个模块的功能以及如何协作运行。在较为棘手的情境下，学习如何处理不同的复杂连接问题的方法是极其重要的。[在下方](#目录) 你将找到应力产生装置的一个列表及其简要说明，以及了解如何传递旋转动力。

你可以将多个应力产生装置连接在一起，使得整个应力网络有更大的应力及容量。当你向应力网络添加 新的应力产生装置时，你需要先检查一下是否与要连接的应力网络旋转方向一致，这是十分重要的。当你将两个旋转方向不同的组件连接到一起时，这些组件会断裂，从而无法运行。但是，要排除这个故障也很直接，很简单——你只需要使你应力产生装置反转，从而与整个应力网络向同一方向旋转就可以解决问题。

### 目录
应力产生装置
* [水车](#水车)
* [鼓风机](#鼓风机)
* [熔炉引擎](#熔炉引擎)

传输装置
* [传动杆](#传动杆)
* [齿轮](#齿轮)
* [传送带](#传送带)
* [连携齿轮箱](#连携齿轮箱)
* [齿轮箱](#齿轮箱)
* [红石齿轮箱](#红石齿轮箱)
* [离合器](#离合器)

## 应力产生装置

### 水车

水车是一种最基本的应力产生装置。水车这个概念听起来很让人感到熟悉，尤其是对于经常玩模组的人来说。想要使水车旋转，你需要做的只是要使得它周围有水流动。你需要注意水流的方向，因为当水流反方向流动时，水车只会以一半的速度运行。

![Water Wheel GIF](https://cdn.discordapp.com/attachments/622867820170182676/690321105470488656/ezgif.com-crop.gif)

[\[^\]](#Table-of-Contents)

### 鼓风机

鼓风机是一种稍微高级一点的应力产生装置。尽管鼓风机可以使用旋转动力来吹风，但他们也可以作为应力产生装置来产生旋转动力。要使得鼓风机成为应力产生装置，它们必须正面朝下，并在其正下方有热源（例如火和岩浆）存在。然后使用红石信号激活鼓风机，它就会开始旋转。

![Encased Fan Gif](https://cdn.discordapp.com/attachments/622867820170182676/690324607391367308/ezgif.com-crop_1.gif)

[\[^\]](#Table-of-Contents)

### 熔炼引擎

熔炼引擎比上述的两个应力产生装置都要昂贵，不过也拥有了更大的应力容量。首先，你需要两部分来使得熔炼引擎开始运作：熔炼引擎本身以及一个飞轮。熔炼引擎需要放置在熔炉上，然后将飞轮装上去。你需要让这个熔炉燃烧来驱动熔炼引擎运作。但是请注意，一旦熔炉熄灭，熔炼引擎也会停止运行。

![Furnace Engine Gif](https://cdn.discordapp.com/attachments/622867820170182676/690327358540218443/ezgif.com-crop_2.gif)

[\[^\]](#Table-of-Contents)

## 传输装置

### 传动杆

传动杆最基础也是最廉价的传递旋转动力的方法。他们会沿直线传播旋转动力到每一个连接的轴上。

![Shaft.gif](https://cdn.discordapp.com/attachments/622867820170182676/690250411147264179/ezgif.com-resize.gif)

Shafts also come in a encased variant, they have the same functionality, just look a bit different 

[\[^\]](#Table-of-Contents)

### Cogwheel

While cogwheels can be used as fancy looking shafts, their main use is a little different. They will relay rotation sideways to other cogwheels while keeping the axis of rotation. Directly adjacent cogwheels will also reverse the direction of rotation.<br>
When mixing large and small cogwheel the [[speed of rotation|Changing Gears]] will also change<br>
Two large cogwheels at an 90° Angle allow for the axis of rotation to be changed.

![Cogwheels GIF](https://cdn.discordapp.com/attachments/622867820170182676/690330887019430048/ezgif.com-optimize.gif)

[\[^\]](#Table-of-Contents)

### Belt

To place down belts you will need 2 shafts facing in the same direction. They can be placed in 3 orientations, horizontal, _vertical_ or _diagonal_ at an _45° angle_ (see below for some examples). Click on the first shaft and you will see some particle effects to where you are looking. When looking at a valid second shaft, these particles will turn green. Once you got a belt in place, it will relay rotation between the two shafts while keeping rotation and speed the same. You can also click a shaft onto any piece of a belt to insert an additional pulley that you can connect components to. Belts can also move items btw, check [[this page|Belts]] for more info on that.

![Belt GIF](https://cdn.discordapp.com/attachments/622867820170182676/690333458144559335/ezgif.com-crop_4.gif)

[\[^\]](#Table-of-Contents)

### Encased Belt

Encased Belts will not transfer items, but are a bit more versatile than their normal counterpart when it comes to relaying rotation. You can connect any number of encased belts in a straight line to form a small network that will all relay the same rotation and speed. They will change their texture to visualize a proper connection if done correctly. This way you can also change the axis of rotation a little easier.

![Encased Belt GIF](https://cdn.discordapp.com/attachments/622867820170182676/690334847625200028/ezgif.com-crop_5.gif)

The analog belt pulley is a more advanced version of an encased belt that also allows some change in speed. Read more on that [[here|Changing Gears#analog-belt-pulley]].

[\[^\]](#Table-of-Contents)

### Gearbox

The gearbox is a simple block that relays rotation between 4 of its faces while reversing straight connections.

[\[^\]](#Table-of-Contents)

### Gearshift

The gearshift is a simple block that acts like a shaft while unpowered, but will reverse direction of rotation when a Redstone signal is applied

[\[^\]](#Table-of-Contents)

### Clutch

The clutch is a simple block that acts like a shaft while unpowered, but will stop conveying rotation entirely when a Redstone signal is applied

[\[^\]](#Table-of-Contents)

***

### Gallery

![](https://i.imgur.com/A0Zqdb3.jpg)

![](https://i.imgur.com/uwOtw6F.jpg)