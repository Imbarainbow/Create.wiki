你可以使用蓝图模块来从 `.nbt` 格式的文件中加载结构并将其引入世界。
加载并定位 [蓝图](https://github.com/Imbarainbow/Create/wiki/Schematic) 之后可以通过 [蓝图加农炮](https://github.com/Imbarainbow/Create/wiki/Schematicannon) 来直接在世界中放置结构。
在这个工作流程中，你需要：
* [空白蓝图](https://github.com/Imbarainbow/Create/wiki/Empty-Schematic) x1  
_(蓝图与笔也可以)_
* [蓝图桌](https://github.com/Imbarainbow/Create/wiki/Schematic-Table) x1

### 加载

合成一张 **蓝图桌** 并将其放置在地面上。  
打开蓝图桌并在左侧的输入界面中放置 **空白蓝图**。

![](https://i.imgur.com/FOuoprd.png)

方格区域显示了要加载到物品中的蓝图文件。
你可以将其更改为 `/schematics` 文件夹中任意有效文件。   
* **滚动** 文本来选择你想要加载的蓝图文件。
* 按 √ 按键来确认你的选择。在你确认后，蓝图桌就会将这个蓝图写入物品中。

蓝图桌的处理时间取决于你的蓝图文件的大小。
在技术方面 - 蓝图已经被上传到服务器以便于在服务器游玩时使用。
如果你的蓝图格外的庞大，你可以在上传时关闭蓝图桌界面，过了一段时间后再返回。
  
* 完成后，在输出槽取出 [蓝图](https://github.com/Imbarainbow/Create/wiki/Schematic) 并拿着这个蓝图。

### 初始放置

![](https://i.imgur.com/QWV0Zus.png)

你有两个选择来进行初始放置：使用 **部署** 模式，或者直接输入坐标。

* 如果要放置没有输入坐标的蓝图，请在边界框在所需位置附近时，手持 **蓝图** **右键单击** 来放置蓝图。_（稍后可以改变位置）_
* 如果要在空中定位，按住 **Ctrl** 来以一个固定距离锁定选择的位置。
你可以在按住 **Ctrl** 的同时，通过 **滚轮** 来修改距离。**右键单击** 以确认你的选择。
* [跳过坐标部分](https://github.com/Imbarainbow/Create/wiki/Loading-a-Schematic#微调)

如果您从其他工具，先前的会话或您的朋友那里已经保存了特定的坐标，
你可以通过在 **潜行状态** 下 **右键单击** 来打开蓝图界面。

![](https://i.imgur.com/qomz806.png)

The Coordinates are number inputs，the other options can be cycled with the **Mouse Wheel**.

* Put your desired coordinates in the respective inputs and press **E** or **ESC** to close & confirm.
* If you have comma-separated coordinates `x,y,z` saved on your clipboard，just hit **Ctrl-V** anywhere in the GUI to insert them directly.

### 微调
Once the initial Position is set，a Hologram of the structure will appear (unless the Schematic is owned by another player).  
**Note**: No blocks have been placed yet，it is merely a preview. You can walk through the hologram and it is invisible to other players.  
From here you can use the tools to further adjust the positioning.

![](https://i.imgur.com/XjIAW97.png)

**Scrolling** while [**Left-Alt**] is held will let you cycle between the options and show a little explanation on how to control them. 
* The **Move**，**Rotate** and **Flip** tools are used by pointing at a side of the Schematic，holding down **Ctrl** and then using the **Mouse Wheel**.  
It takes some getting used to，but it allows you to cycle your **Hotbar** in emergencies.
* The **Deploy** tool allows you to repeat the initial positioning with the cursor.  
You can also tweak the coordinates with **Sneak**+**Right-click** at any point.
* In **Creative Mode**，there is an additional option called **Print**，which will proceed to instantly placing the actual blocks of the Structure in the world at the currently shown position and orientation.  
After printing，the blueprint persists and can be Deployed again if needed.

In **Survival Mode**，you are now ready to have this Schematic built by a [Schematicannon](https://github.com/Imbarainbow/Create/wiki/Schematicannon).  
Follow the [Printing workflow](https://github.com/Imbarainbow/Create/wiki/Printing-a-Schematic) to learn how to use the cannon effectively.