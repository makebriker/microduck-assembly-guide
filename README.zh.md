# Microduck HD-1910 图解装配教程

用 15 个飞特 HD-1910 舵机一步步组装 Microduck 机器鸭：腿、躯干、脖子和头部。每个舵机都有编号，每根线、每颗螺丝都画出来。

语言: [English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · **简体中文**

[可旋转的 3D 版本](https://makebriker.github.io/microduck-assembly-guide/#zh) · [可打印 PDF](pdf/microduck-hd1910-zh.pdf)

> 机器翻译，尚未经母语者校对。如有疑问，以英文版为准。

> **我们还没有在实机上装过：UNVERIFIED（未验证）。** 零件位置来自 3D 文件，装配顺序参考 kissqy 的 HD-1910 实机照片和 kryakva 的教程。走线、电路板和电池只是示意。

![Microduck HD-1910](img/cover.webp)

**黄色编号** = 当前要装的舵机。**白色编号** = 已经装好的舵机。**虚线编号** = 被其他零件挡住的舵机。**红色** = 螺丝。**洋红色** = 线缆。**◎** = 轴承。**⎯** = 舵机线。**✓** = 完成后的样子。左右以鸭子自身为准。

## 目录

- <a href="#S">**舵机设置**</a>: <a href="#S1">S1</a> <a href="#S2">S2</a> <a href="#S3">S3</a> <a href="#S4">S4</a> <a href="#S5">S5</a> <a href="#S6">S6</a> <a href="#S7">S7</a> <a href="#S8">S8</a>
- <a href="#R">**右腿**</a>: <a href="#R1">R1</a> <a href="#R2">R2</a> <a href="#R3">R3</a> <a href="#R4">R4</a> <a href="#R5">R5</a> <a href="#R6">R6</a> <a href="#R7">R7</a>
- <a href="#L">**左腿**</a>: <a href="#L1">L1</a> <a href="#L2">L2</a> <a href="#L3">L3</a> <a href="#L4">L4</a> <a href="#L5">L5</a> <a href="#L6">L6</a> <a href="#L7">L7</a>
- <a href="#T">**躯干和髋部**</a>: <a href="#T1">T1</a> <a href="#T2">T2</a> <a href="#T3">T3</a> <a href="#T4">T4</a> <a href="#T5">T5</a> <a href="#T6">T6</a> <a href="#T7">T7</a> <a href="#T8">T8</a> <a href="#T9">T9</a> <a href="#T10">T10</a> <a href="#T11">T11</a>
- <a href="#H">**脖子和头部**</a>: <a href="#H1">H1</a> <a href="#H2">H2</a> <a href="#H3">H3</a> <a href="#H4">H4</a> <a href="#H5">H5</a> <a href="#H6">H6</a> <a href="#H7">H7</a> <a href="#H8">H8</a> <a href="#H9">H9</a> <a href="#H10">H10</a> <a href="#H11">H11</a> <a href="#H12">H12</a> <a href="#H13">H13</a>

## 舵机编号

![10–14, 20–24, 30–34](img/servo-map.webp)

**一次只接一个**舵机写编号，贴上标签，装配前把它回到中位 **2048**。同一条线上有两个相同编号的舵机时，绝不要写编号。步骤 S1–S8 说明具体做法。

| 舵机 | 关节 | 舵盘朝向 |
|---|---|---|
| **10** | 右髋，旋转 | 向下 |
| **11** | 右髋，侧摆 | 向前 |
| **12** | 右髋，前后 | 朝鸭子中线 |
| **13** | 右膝 | 朝鸭子中线 |
| **14** | 右踝 | 朝外侧 |
| **20** | 左髋，旋转 | 向下 |
| **21** | 左髋，侧摆 | 向前 |
| **22** | 左髋，前后 | 朝鸭子中线 |
| **23** | 左膝 | 朝鸭子中线 |
| **24** | 左踝 | 朝外侧 |
| **30** | 脖子，前后 | 向左 |
| **31** | 头部，点头 | 向左 |
| **32** | 头部，转头 | 向下 |
| **33** | 头部，侧倾 | 向前 |
| **34** | 嘴 | 向左 |


## 接线

![HUB → 10–14, 20–24, 30–34 → HAT](img/wiring.webp)

- HUB 分出四条支路：**10 → 11 → 12 → 13 → 14**、**20 → 21 → 22 → 23 → 24**、**30 → 31 → 32 → 33 → 34 → HAT**，以及姿态传感器 **IMU（编号 200）**。哪条支路插 HUB 的哪个插座都可以。
- 舵机上的两个插座完全相同，任意一个都可以当“输入”。
- HD-1910 引脚：**1 信号，2 V，3 地**。XL330 的顺序相反，所以 XL330 的线或转接头没有用万用表量过就不要用。
- **舵机 34 → HAT 需要交叉线**（2.0 mm 插头转 2.5 mm 插头，1 脚和 3 脚对调）。第一次上电前先用万用表量。
- 腿部电流从 HUB 直接到腿，绝不经过 HAT（最大 3 A）。
- 在电池和 HUB 之间装一个 5 A 保险丝和一个开关。
- 只在**断电**时插拔。HD-1910 的电压绝不能超过 **8.4 V**；充满的电池正好在这个上限。桌面调试请用 7.4 V 并限流。

## 开始之前

- 15 个舵机都已写好编号、贴好标签，并停在 2048。之后舵盘没有再动过。
- 最后一步之前保持断电，电池不装入。
- 后盘：舵机 **30 和 31 的背面需要从动盘**，因为有螺丝要拧进去。kryakva 把其他舵机的后盘拆掉。在我们的零件上 **UNVERIFIED**。
- 用万用表量每根舵机线：只有 1–1、2–2、3–3 相通，其他都不通。所有导线都是黑色的，而且有些线是按“反向”出售的。

**根据步骤统计.** 螺丝: 11 × M2.5×6, 6 × M2×4, 102 × M2×5, 9 × M2×6, 4 × ⌀2.3–2.5 ?. 轴承: 3 × 10×15×3, 11 × 16×22×4. BOM 里没有 M2×4，需要另外购买。

## 螺丝长度很重要

舵盘只有 **2.5 mm** 厚，后面 0.5 mm 就是舵机外壳。螺丝太长会顶到外壳，**卡死或损坏舵机**。这些尺寸是根据飞特的 3D 模型和我们的打印件算出来的，没有一个在实物上试过（**UNVERIFIED**）。

| 位置 | 步骤 | 螺丝头下的塑料厚度 | 拧入 / 可用深度 | 使用 |
|---|---|---|---|---|
| 拧入舵盘 | R2, R3, R6, T8, T10, H2, H5 | 2.6–3.0 mm | 2.0–2.4 / 2.5 mm | **M2×5** |
| 穿过较厚塑料，拧入舵盘或后盘 | H3, H11 | 3.3–3.4 mm | 1.6–1.7 / 2.5 mm | **M2×5** |
| 嘴装到舵盘上 | H8 | 3.7–4.2 mm | 1.8–2.3 / 2.5 mm | **M2×6** |
| 拧入舵机外壳 | R1, R4, T3, T7, H1, H4 | 1.8–2.0 mm | 3.0–3.2 / 3.5 mm | **M2×5** |
| 前板 | T9 | 1.5 mm | 3.5 / 3.5 mm | **M2×5** |
| 躯干底板和髋支架背面 | T1, T9 | 0.8–1.0 mm | 3.0–3.2 / 3.5 mm | **M2×4** |
| 躯干底板 + 电池架凸耳 | T3 | 3.4 mm | 2.6 / 3.5 mm | **M2×6** |
| 踝部装入脚 | R5 | 1.5 mm | 4.5 / 12 mm | **M2×6** |
| 塑料对塑料 | T6 | – | – | **M2×5** |
| 塑料对塑料 | T7 | – | – | **M2×6** |
| 塑料对塑料 | H7, H9, H12 | 1.6–2.4 mm | – | **M2.5×6** |
| 大腿盖，舵机背面中心 | T11 | 1.5 mm | – / 4.1 mm | **⌀2.3–2.5 ?** |


- **先用手试一颗螺丝。** 如果螺丝头还没贴到面就变紧，退出来换短一点的。每装好一个舵盘连接，都用手转一下关节：手感必须和之前一样。
- 塑料较厚的地方，M2×5 只能咬住 1.6 mm，M2×6 会拧入 2.6–2.7 mm。这已经穿过舵盘，但刚好还没碰到外壳。只有 M2×5 固定不住时才用它，而且要先用手试。
- BOM 里只有自攻螺丝。舵盘孔是 1.6 mm，这是 M2 **机牙**螺纹的常见底孔。先看一眼舵盘孔：如果有螺纹，就用机牙螺丝。

<a id="S"></a>

# 舵机设置

组装之前，15 个舵机每个都要做一遍。需要 FE-URT-2 调试板、一台 Windows 电脑和飞特的 [FD](https://www.feetechrc.com/software.html) 软件（我们用的是 1.9.8.3）。图中的蓝色数字对应下面各行的编号。这些步骤我们用自己的舵机做过。

<a id="S1"></a>

## S1. 连接一个舵机

![S1](img/S1.webp)

1. 把**一个**舵机接到 URT-2 上白色的 3 针 `TTL-Bus` 插座。两边插头不同（2.0 mm 和 2.5 mm），所以需要一根转接线。舵机上的插座在贴有标签那一面的缺口里。
2. 先用万用表量这根线：舵机 1 脚接 `S`，2 脚接 `V1`，3 脚接 `G`。我们的线是白色接 `S`、红色接 `V1`、黑色接 `G`。颜色可能不同，以万用表为准。
3. 用 USB **数据线**把 URT-2 接到电脑。舵机由 USB 供电。

✓ **检查:** Windows 设备管理器的 **Ports (COM & LPT)**（端口）下出现带 **CH343** 的一行。记住它的 COM 号。

⚠ **注意:** 开关 `3V3` / `5V` 只决定信号电平；我们用 `3V3` 可以正常工作。

<a id="S2"></a>

## S2. 用电池供电

![S2](img/S2.webp)

1. 凡是带负载转动，都要再接电池或电源，并且 **USB 保持连接**。**+** 接 `V1`，**−** 接 `G`，也就是 `TTL-Bus` 一侧的那一对。`V2` / `G` 那一对保持空着。
2. 用 7.4 V，绝不超过 **8.4 V**。板子最高可接 12 V，但舵机不行。先量一下电池电压，并在 **+** 线上串一个 2 A 保险丝。
3. 通电：先 USB，后电池。断电：先电池，后 USB。
4. 查找舵机和写编号，只用 USB 就够了：调试板会把约 5 V 供给舵机。舵机上没有固定任何东西时，我们也是这样把它转到中位的。这时蓝色螺丝端子保持空着。

✓ **检查:** 用万用表量 `V1` 和 `G` 之间：只接 USB 时约 5 V，接上电池后为电池电压。

⚠ **注意:** 两个可以同时接吗？可以，这就是厂家自己的接法：[飞特的说明页](https://akizukidenshi.com/goodsaffix/URT-2.pdf)画的就是 USB 和外部电源同时连接，[ArmDojo 的教程](https://armdojo.com/blogs/guides/feetech-servo-setup-guide-fe-urt-2-wiring-voltage-ids)对 HD-1910 也是这样写的。有些制作教程提醒电流可能倒流进电脑；在我们的板子上没有发现这种迹象。接线以板上的字母为准：飞特说明页里有一张图把 + 和 − 标反了。

<a id="S3"></a>

## S3. 让 FD 连上调试板

![S3](img/S3.webp)

1. 启动 FD。在 **Com** 处选择你的 COM 号。
2. 把 **BaudR** 设为 **1000000**。FD 启动时是 115200，新舵机在这个速率下不会应答。
3. 点击 **Open**。

✓ **检查:** 按钮现在显示 **Close**。

⚠ **注意:** 列表里没有 COM 号？先换一根 USB 线：有些线只能充电。再试试 WCH 的 `CH341SER` 驱动。

<a id="S4"></a>

## S4. 找到舵机

![S4](img/S4.webp)

1. 点击 **Search**。
2. 新舵机会出现在列表里，ID 为 **1**，名称为 HDS1910。
3. 点击它所在的行，选中它。

✓ **检查:** 列表上方显示 **Select ID:1**。右侧 **Voltage** 在 USB 供电时约为 4.5 V，接电池时为电池电压，**State** 显示 **Normal**。

⚠ **注意:** 什么都没找到？检查 **BaudR** 和线缆。只接一个舵机：新舵机的编号都是 1，会互相干扰。

<a id="S5"></a>

## S5. 写入编号

![S5](img/S5.webp)

1. 打开 **Programming** 选项卡。
2. 点击 **Main ID** 这一行。
3. 在右下角输入新编号，例如 **10**。需要哪个编号，见上面的舵机编号表。
4. 点击旁边的 **Save** 按钮，**不是**上方的那个。

⚠ **注意:** 这张表里的其他内容都不要改。

<a id="S6"></a>

## S6. 出现“Parameter save failed”是正常的

![S6](img/S6.webp)

1. FD 这时可能提示 **Parameter save failed**（参数保存失败）。点击 **OK**，不要再次保存。
2. 点击 **Search**。
3. 舵机以新编号出现。

✓ **检查:** 列表里只有新编号。

⚠ **注意:** 舵机会立刻改用新编号应答，而 FD 很可能还在等旧编号。如果列表里仍是旧编号，请重做步骤 S5。

<a id="S7"></a>

## S7. 转到 2048

![S7](img/S7.webp)

1. 舵机上不能固定任何东西，输出轴必须能自由转动。打开 **Debug** 选项卡，点击舵机所在的行。
2. 填入 **Acc 10**、**Speed 200** 和 **Goal 2048**。
3. 点击 **Set**。如果舵机不动，勾选 **Torque Enable**，再点一次 **Set**。
4. 等它停稳，再看 **Position**。

✓ **检查:** **Position** 显示 2048，多一步或少一步都可以。

⚠ **注意:** **Acc** 绝不要留在 0：那表示最大加速度，舵机会猛地一跳。不需要用 **Offset** 按钮。

<a id="S8"></a>

## S8. 贴标签，然后做下一个

![S8](img/S8.webp)

1. 如果接了电池，先断开电池，再拔 USB 线，最后拔舵机。
2. 把编号写在舵机上白色的 **ID** 栏里，或者贴上标签。
3. 之后不要再转动输出轴。如果动过了，请重做步骤 S7。
4. 对下一个舵机重复步骤 S1 到 S7。每完成一个，就在图上打勾。

✓ **检查:** 15 个舵机，15 个不同的编号，全部停在 2048。

⚠ **注意:** 舵盘还没装？现在装上：舵机停在 2048，并且已经拔线。选择孔位与外壳边缘对得最齐的位置。在我们的零件上 **UNVERIFIED**。

<a id="R"></a>

# 右腿

在桌面上组装，先不接躯干。

<a id="R1"></a>

## R1. 舵机 12 和 13 装到大腿板

![R1](img/R1.webp)

1. 把舵机 **12** 和舵机 **13** 并排放好，舵盘朝同一方向。12 平躺，13 尾部朝上竖放。
2. 把 `upper_leg_rigidity_plate` 盖到两个舵盘上。每个舵盘都在各自圆环的正中。
3. 每个舵机两颗螺丝。

✓ **检查:** 两个舵盘转动时都不碰到板子。

实物照片（kissqy）: [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="R2"></a>

## R2. 髋支架装到舵机 12

![R2](img/R2.webp)

1. 把 16×22×4 轴承压到 `hip_l` 的圆台肩上。
2. 舵机 12 在 2048：按图把 `hip_l` 装到舵盘上。第二个圆面朝鸭子前方。
3. 四颗螺丝，对角交替拧紧。轴承最后落在板子的圆环里。

✓ **检查:** 支架平贴在舵盘上，并能自由摆动。

⚠ **注意:** 两条腿用的文件都叫 `hip_l`：它们是同一个零件，并不是左侧件。

实物照片（kissqy）: [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="R3"></a>

## R3. 小腿装到舵机 13

![R3](img/R3.webp)

1. 把 16×22×4 轴承压到 `leg` 的圆台肩上。
2. 舵机 13 在 2048：让小腿**竖直向下**。
3. 四个孔排成 X 形，不是 + 形。舵盘有 8 个孔，所以**不用转动舵盘**就能对上。四颗螺丝。

✓ **检查:** 在 2048 时膝盖是直的。

⚠ **注意:** 如果孔对不上，请停下。不要为了凑孔去转舵盘或舵机。

实物照片（kissqy）: [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="R4"></a>

## R4. 舵机 14 装到小腿

![R4](img/R4.webp)

1. 舵机 **14** 装在小腿的**内侧**，舵盘**朝外**，背离小腿。
2. 它的背面中心对准小腿下端的圆轴。
3. 两颗螺丝穿过小腿拧入舵机。

✓ **检查:** 舵机 14 的两个插座都还够得着。

实物照片（kissqy）: [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="R5"></a>

## R5. 脚

![R5](img/R5.webp)

1. 把小的 10×15×3 轴承从里面压入 `ankle_right` 的**内侧**壁。
2. 把 `ankle_right` 放进 `foot_right`。从上面拧一颗 M2×6 螺丝。
3. 把软的 `sole_right` 套到底部。

⚠ **注意:** 我们的 `ankle_right` 是一个整体的 U 形件。kissqy 的版本分成两件，所以照片看起来不一样。

实物照片（kissqy）: [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="R6"></a>

## R6. 脚装到舵机 14

![R6](img/R6.webp)

1. 把脚从下方送上来。小腿的圆轴插入小轴承，舵盘位于有四个孔的壁后面。
2. 舵机 14 在 2048：让脚底保持水平。
3. 从外侧拧四颗螺丝。

✓ **检查:** 脚能自由地前后摆动，在 2048 时脚底水平。

实物照片（kissqy）: [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="R7"></a>

## R7. 线缆 12 → 13 → 14

![R7](img/R7.webp)

1. 一根线从 12 **下方**的插座接到 13 **前方**的插座。
2. 一根线从 13 **后方**的插座接到 14 **后方**的插座。
3. 12 **上方**的插座留给步骤 T10。14 的另一个插座空着：它是这条链的末端。

✓ **检查:** 把膝和踝向两个方向都弯到底。线不会绷紧，也不会被夹住。

实物照片（kissqy）: [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="L"></a>

# 左腿

右腿的镜像：用舵机 20–24 代替 10–14。

<a id="L1"></a>

## L1. 舵机 22 和 23 装到大腿板

![L1](img/L1.webp)

1. 把舵机 **22** 和舵机 **23** 并排放好，舵盘朝同一方向。22 平躺，23 尾部朝上竖放。
2. 把 `upper_leg_rigidity_plate` 盖到两个舵盘上。每个舵盘都在各自圆环的正中。
3. 每个舵机两颗螺丝。

✓ **检查:** 两个舵盘转动时都不碰到板子。

实物照片（kissqy）: [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="L2"></a>

## L2. 髋支架装到舵机 22

![L2](img/L2.webp)

1. 把 16×22×4 轴承压到 `hip_l` 的圆台肩上。
2. 舵机 22 在 2048：按图把 `hip_l` 装到舵盘上。第二个圆面朝鸭子前方。
3. 四颗螺丝，对角交替拧紧。轴承最后落在板子的圆环里。

✓ **检查:** 支架平贴在舵盘上，并能自由摆动。

⚠ **注意:** 两条腿用的文件都叫 `hip_l`：它们是同一个零件，并不是左侧件。

实物照片（kissqy）: [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="L3"></a>

## L3. 小腿装到舵机 23

![L3](img/L3.webp)

1. 把 16×22×4 轴承压到 `leg` 的圆台肩上。
2. 舵机 23 在 2048：让小腿**竖直向下**。
3. 四个孔排成 X 形，不是 + 形。舵盘有 8 个孔，所以**不用转动舵盘**就能对上。四颗螺丝。

✓ **检查:** 在 2048 时膝盖是直的。

⚠ **注意:** 如果孔对不上，请停下。不要为了凑孔去转舵盘或舵机。

实物照片（kissqy）: [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="L4"></a>

## L4. 舵机 24 装到小腿

![L4](img/L4.webp)

1. 舵机 **24** 装在小腿的**内侧**，舵盘**朝外**，背离小腿。
2. 它的背面中心对准小腿下端的圆轴。
3. 两颗螺丝穿过小腿拧入舵机。

✓ **检查:** 舵机 24 的两个插座都还够得着。

实物照片（kissqy）: [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="L5"></a>

## L5. 脚

![L5](img/L5.webp)

1. 把小的 10×15×3 轴承从里面压入 `ankle_left` 的**内侧**壁。
2. 把 `ankle_left` 放进 `foot_left`。从上面拧一颗 M2×6 螺丝。
3. 把软的 `sole_left` 套到底部。

⚠ **注意:** 我们的 `ankle_left` 是一个整体的 U 形件。kissqy 的版本分成两件，所以照片看起来不一样。

实物照片（kissqy）: [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="L6"></a>

## L6. 脚装到舵机 24

![L6](img/L6.webp)

1. 把脚从下方送上来。小腿的圆轴插入小轴承，舵盘位于有四个孔的壁后面。
2. 舵机 24 在 2048：让脚底保持水平。
3. 从外侧拧四颗螺丝。

✓ **检查:** 脚能自由地前后摆动，在 2048 时脚底水平。

实物照片（kissqy）: [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="L7"></a>

## L7. 线缆 22 → 23 → 24

![L7](img/L7.webp)

1. 一根线从 22 **下方**的插座接到 23 **前方**的插座。
2. 一根线从 23 **后方**的插座接到 24 **后方**的插座。
3. 22 **上方**的插座留给步骤 T10。24 的另一个插座空着：它是这条链的末端。

✓ **检查:** 把膝和踝向两个方向都弯到底。线不会绷紧，也不会被夹住。

实物照片（kissqy）: [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="T"></a>

# 躯干和髋部

先插好舵机线，再装会挡住插座的零件。本章最后装上双腿。

<a id="T1"></a>

## T1. 舵机 10 和 20 装到躯干底板

![T1](img/T1.webp)

1. 把舵机 **10** 放进 `trunk_base` 的右侧开口，舵机 **20** 放进左侧开口，**舵盘朝下**穿过孔。前缘由小定位销定位。
2. 每个舵机从下方拧一颗 M2×4 螺丝到**外侧**后孔。
3. 两个**内侧**后孔先空着：步骤 T3 会用到。

✓ **检查:** 右是指鸭子自身的右侧。舵机在底板上方，舵盘在下方。

实物照片（kissqy）: [torso-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-01-studio.webp)

<a id="T2"></a>

## T2. 腿部线缆穿过槽口

![T2](img/T2.webp)

1. 在舵机 10 的**内侧**插座插一根线，在舵机 20 的内侧插座也插一根。
2. 两根线都向下穿过底板上的槽口。分别标上 **11** 和 **21**。

✓ **检查:** 两根线都垂在底板下方，不碰舵盘。

实物照片（kissqy）: [torso-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-02-studio.webp) · [torso-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-03-studio.webp)

<a id="T3"></a>

## T3. 电池架

![T3](img/T3.webp)

1. 把 `power_support` 从后方装上。下凸耳在底板下面，上凸耳压在舵机上面。
2. 从下方拧两颗 M2×6 螺丝，穿过底板和凸耳。
3. 从上方拧两颗 M2×5 螺丝到舵机里。

✓ **检查:** 电池架是直的，腿部线缆没有被凸耳夹住。

实物照片（kissqy）: [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp)

<a id="T4"></a>

## T4. HUB 及其线缆

![T4](img/T4.webp)

1. 我们的 HUB 套件只焊了三个插座。先在空着的 `CN7` 位置焊上第四个同型号的 3 针插座。
2. 把 HUB 横放在舵机 10 和 20 上。
3. 从 HUB 各接一根线到 10 和 20 的**外侧**插座。
4. 第三根线向上通往脖子。标上 **30**。
5. 第四根线垂在电池架前面，留给 IMU。标上 **200**。

✓ **检查:** 合上任何零件之前先量 HUB：V 和 G 之间没有短路，四个插座的引脚顺序都与舵机一致。

⚠ **注意:** 图中的 HUB 只是示意。kissqy 用螺丝把 HUB 固定在自己的支架上；我们的 HUB 套件在这里怎么固定仍是 **UNVERIFIED**。焊接面不能碰到金属。`CN7` 是否接到总线上也是 **UNVERIFIED**：像其他插座一样量一下。如果不想焊接，也可以把 IMU 接到 HAT 的第二个总线插座，用一根长的交叉线穿过脖子。

实物照片（kissqy）: [torso-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-04-studio.webp) · [torso-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-05-studio.webp)

<a id="T5"></a>

## T5. 姿态传感器（IMU）

![T5](img/T5.webp)

1. 把标着 **200** 的线插到 IMU2DXL 板的插座上。
2. 把板子平贴固定在电池架正面，紧靠躯干底板下方，插座朝**上**。它必须完全不能晃动。
3. 把多余的线沿电池架侧面收好，避开电池滑入的路径。

✓ **检查:** 板子固定牢靠、方正。记下板上箭头的朝向：软件需要用到。

⚠ **注意:** 这块板在舵机总线上以编号 **200** 应答（2026-12-29 台架检查）。它不是舵机：绝不要给它分配舵机编号。电池架上有四个小孔，间距 21.2 × 25.7 mm，是为 kissqy 的板设计的；IMU2DXL 能不能装上仍是 **UNVERIFIED**。装不上就用薄的双面泡棉胶。安装方式与 kissqy 不同时，需要重新校准。

实物照片（kissqy）: [torso-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-06-studio.webp) · [torso-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-08-studio.webp)

<a id="T6"></a>

## T6. 电池取电板

![T6](img/T6.webp)

1. 把香蕉取电板插入电池架顶部的槽里，两根金色插针朝向电池仓内。
2. 用 `banana_pcb_locker` 和两颗 M2×5 螺丝锁住。
3. 把红黑线接到 HUB：+ 接 V，− 接 G。保险丝和开关就装在这对线上。

✓ **检查:** 用万用表量：+ 通到 V，− 通到 G，两者之间不相通。

⚠ **注意:** 以丝印和万用表为准，不要看线的颜色。电池先不要装。

实物照片（kissqy）: [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp) · [torso-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-11-studio.webp) · [banana-battery-rear-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-rear-white.jpg)

<a id="T7"></a>

## T7. 身体外壳

![T7](img/T7.webp)

1. 先合上 `left_shell`，再合上 `right_shell`。脖子线从顶部引出。
2. 每片外壳从上方拧一颗 M2×5，拧入舵机 10 和 20 的后部。
3. 背面一颗 M2×6 把两片外壳连在一起。

✓ **检查:** 两根金色插针伸进电池仓，不碰外壳。没有线被夹住，电池通道畅通。

实物照片（kissqy）: [torso-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-12-studio.webp) · [torso-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-13-studio.webp)

<a id="T8"></a>

## T8. 髋支架

![T8](img/T8.webp)

1. 把 16×22×4 轴承压到每个 `yaw2roll` 的圆台肩上。
2. 舵机 10 和 20 在 2048：把支架装到舵盘上，开口朝**前**。让线 11 和 21 从支架旁边绕过。
3. 每个支架从下方拧四颗螺丝。

✓ **检查:** 两个支架都能自由转动。

⚠ **注意:** 要在装舵机 11 和 21 之前完成：它们会挡住这些螺丝。

实物照片（kissqy）: [torso-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-14-studio.webp) · [torso-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-15-studio.webp)

<a id="T9"></a>

## T9. 舵机 11 和 21

![T9](img/T9.webp)

1. 把舵机 **11** 滑入右支架，**21** 滑入左支架，**舵盘朝前**，尾部朝下。
2. 每个舵机从**背面**拧两颗 M2×4 螺丝。
3. 前板 `bearing_roll`：上面两颗 M2×5 拧入支架，下面两颗拧入舵机。然后把 16×22×4 轴承压到它的圆环上。
4. 把预留的线插入 11 和 21 的**外侧**插座。

✓ **检查:** 两侧髋部左右摆动时都不会扯到线。

实物照片（kissqy）: [torso-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-16-studio.webp) · [torso-17](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-17-studio.webp) · [torso-18](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-18-studio.webp) · [torso-19](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-19-studio.webp)

<a id="T10"></a>

## T10. 装上双腿

![T10](img/T10.webp)

1. 舵机 11、12、21 和 22 在 2048：让每条腿竖直向下。
2. 把 `hip_l` 装到 11（右腿）或 21（左腿）的舵盘上。每侧从**前面**拧四颗螺丝。
3. 一根线从 11 的**内侧**插座越过腿的上方，接到 12 **上方**的插座。21 到 22 同样处理。

✓ **检查:** 让每条腿向外、向内、向前、向后摆动。线始终不会绷紧。

实物照片（kissqy）: [leg-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-14-studio.webp) · [leg-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-15-studio.webp)

<a id="T11"></a>

## T11. 大腿盖

![T11](img/T11.webp)

1. 先检查所有腿部线缆：盖子会遮住 12 和 22 的插座。
2. 从外侧装上 `right_upper_leg` 和 `left_upper_leg`。
3. 在舵机 12、13、22 和 23 的背面中心各拧一颗螺丝。

✓ **检查:** 再把髋和膝弯到底检查一次。

⚠ **注意:** 这颗螺丝的尺寸是 **UNVERIFIED**。孔深只有约 4.1 mm，M2.5×6 看起来长了 0.4 mm。kryakva 在自己的盖子上用 M2.3×4。不要硬拧。

实物照片（kissqy）: [leg-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-16-studio.webp)

<a id="H"></a>

# 脖子和头部

脖子和头部在桌面上装好，再整体装到躯干上。

<a id="H1"></a>

## H1. 脖子：舵机 30 和 31

![H1](img/H1.webp)

1. 舵机 **30** 在下，尾部朝上；舵机 **31** 在上，尾部朝下；两个舵盘都朝**左**。
2. 两侧各一块 `neck` 板，每块四颗 M2×5 螺丝。
3. 一根短线连接 30 和 31。

✓ **检查:** 两个舵机都保留后盘。两个舵盘和两个后盘都能自由转动。

<a id="H2"></a>

## H2. 脖子叉架装到舵机 32

![H2](img/H2.webp)

1. 舵机 **32**：舵盘朝**下**，尾部朝鸭子右侧。
2. 从下方装上 16×22×4 轴承和 `neck_pitch`。舵机 32 在 2048：叉口朝下，左右各一臂。
3. 从下方在两臂之间拧四颗螺丝。

✓ **检查:** 叉架能自由转动。

⚠ **注意:** 原版机器人用舵机 32 上的一块附加板（`yaw_bearing_surface`）固定这个轴承。我们的打印件里没有这块板，所以轴承靠什么固定仍是 **UNVERIFIED**。这一步要在装脖子之前做：脖子会挡住螺丝。

<a id="H3"></a>

## H3. 头部支架装到舵机 33

![H3](img/H3.webp)

1. 舵机 **33**：舵盘朝**前**，尾部朝鸭子右侧。
2. 先把第一个 16×22×4 轴承套到舵盘一侧，再把 `yaw_roll_motion` 装到舵盘上。舵机 33 在 2048：支架保持水平。
3. 从前面拧四颗螺丝，然后把第二个轴承压到前轴上。

✓ **检查:** 支架在两个轴承里都能自由转动。

⚠ **注意:** 要在装舵机 32 之前完成：它会挡住这些螺丝。

<a id="H4"></a>

## H4. 舵机 32 装入头部支架

![H4](img/H4.webp)

1. 把舵机 **32** 连同叉架向上推入 `yaw_roll_motion`。
2. 从上方拧四颗螺丝。
3. 一根线连接 32 和 33。

✓ **检查:** 用手转动 32 和 33。线的余量对两个动作都够。

<a id="H5"></a>

## H5. 脖子装入叉架

![H5](img/H5.webp)

1. 把脖子顶部向上推入 `neck_pitch` 的两臂之间。舵机 31 在 2048：脖子与叉架成一直线。
2. 从左侧拧四颗螺丝到 31 的舵盘，从右侧拧四颗到它的后盘。
3. 一根线连接 31 和 32。

✓ **检查:** 让头部支架点头和转动。线不能卡在叉架里。

<a id="H6"></a>

## H6. 装入头部下壳

![H6](img/H6.webp)

1. 把 10×15×3 轴承压入 `bottom_head_shell` 在鸭子**右侧**的侧壁。
2. 把脖子从开口放下去。前后两个侧倾轴承落入半圆形座里。
3. 把舵机 **34** 放进左侧的托座，舵盘朝**左**。
4. 一根线连接 33 和 34。

✓ **检查:** 两个侧倾轴承都完全落座。头部能自由侧倾。

实物照片（kissqy）: [head-lower-shell](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/head-lower-shell-studio.webp) · [beak-bearing](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-bearing-studio.webp)

<a id="H7"></a>

## H7. 舵机压架

![H7](img/H7.webp)

1. 把 `motor_support` 盖在舵机 33、34 和轴承上。
2. 从上方拧四颗 M2.5×6 螺丝。

✓ **检查:** 舵机 34 不能动，头部仍能自由侧倾。如果发卡，松开螺丝，重新放好轴承。

<a id="H8"></a>

## H8. 嘴

![H8](img/H8.webp)

1. 用双面胶把软的 `jaw_soft` 贴到 `jaw` 上。
2. 把嘴从下方装上。它的销轴插入右侧的小轴承，四个孔对准左侧 34 的舵盘。
3. 舵机 34 在 2048：嘴是闭合的。从左侧拧四颗 M2×6 螺丝。

✓ **检查:** 嘴开合时没有摩擦。

实物照片（kissqy）: [beak-installed](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-installed-studio.webp)

<a id="H9"></a>

## H9. 脸部：眼睛、传感器、主控

![H9](img/H9.webp)

1. 把眼睛零件 `noenoeil` 用胶水或胶带固定到 `face_part`。
2. 先装 ToF 测距传感器，再装摄像头。
3. 把摄像头排线插入 ZERO 3W，然后用四颗 M2.5×6 固定 ZERO。
4. 把 HAT 插到 ZERO 的排针上，再把 ToF 的四根线插到 HAT。

✓ **检查:** 排线插正并锁好，没有金属碰到 ZERO 的背面。

⚠ **注意:** 对照你的 HAT 和传感器上的丝印核对插头顺序。通用四芯线的颜色没有统一标准。

实物照片（kissqy）: [01-tof-mount](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/01-tof-mount.jpg) · [02-camera-ribbon](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/02-camera-ribbon.jpg) · [03-zero-clearance](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/03-zero-clearance.jpg)

<a id="H10"></a>

## H10. 脸部和喇叭装入头部

![H10](img/H10.webp)

1. 把装好的脸部放进下壳前端。不要用螺丝固定：两片头壳会夹住它。
2. 把喇叭平放固定在舵机压架后方、舵机 33 上方，并插到 HAT。
3. 用**交叉线**从 34 的空插座接到 HAT。

✓ **检查:** 再量一次交叉线：电池电压只能出现在中间那个引脚。

⚠ **注意:** 喇叭的黑线**不是**地线。绝不要把它接到 G。

实物照片（kissqy）: [04-hat-wiring](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/04-hat-wiring.jpg) · [05-head-overview](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/05-head-overview.jpg)

<a id="H11"></a>

## H11. 头部装到躯干

![H11](img/H11.webp)

1. 把脖子放到身体外壳的两个耳片之间。舵机 30 在 2048：脖子的角度如图。
2. 从左侧拧四颗螺丝到 30 的舵盘，从右侧拧四颗到它的后盘。
3. 把预留的 HUB 线插入 30 的空插座。

✓ **检查:** 让脖子和头部走完整个行程。线不会绷紧。每个关节都留一个松弛的线圈。

实物照片（kissqy）: [05-head-neck](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/05-head-neck.jpg)

<a id="H12"></a>

## H12. 合上头部

![H12](img/H12.webp)

1. 用双面胶把 `soft_mouth_top` 贴到前缘下方。
2. 盖上 `top_head_shell`，它会夹住脸部。
3. 从下方拧三颗 M2.5×6 螺丝。

✓ **检查:** 没有线被夹住。嘴、点头、转头和侧倾仍能自由活动。

<a id="H13"></a>

## H13. 装电池并首次上电

![H13](img/H13.webp)

1. 把鸭子放在**支架**上，双脚悬空，开关关闭。
2. 量电池电压：绝不能超过 **8.4 V**。
3. 把 NP-F550 从下方向上滑入，直到两根金色插针插进它的触点。
4. 打开开关，**先测试急停**。之后才能校准和运动。

✓ **检查:** 没有任何部件发热，Studio 列出全部 15 个舵机。

⚠ **注意:** 有异味、发热或舵机卡住：立即关掉开关并取出电池。

实物照片（kissqy）: [banana-battery-front-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-front-white.jpg)

# 其他现成教程

| 教程 | 内容 | 注意差别 |
|---|---|---|
| [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy) | HD-1910 实机装配照片最好的一份 | 使用自己的打印件，部分与我们的不同 |
| [axsystemshq/kryakva](https://github.com/axsystemshq/kryakva) | HD-1910 交互式 3D 教程，英文和俄文 | 零件重新设计过：螺丝长度不适用于我们的零件 |
| [lsk0522/microduck](https://github.com/lsk0522/microduck) | 35 页韩文 PDF，附螺丝表 | 针对原版 XL330 零件 |
| [fanhao375/microduck-replica-cad](https://github.com/fanhao375/microduck-replica-cad) | 我们打印件的来源，附 21 页说明书 | 展示零件视图，而不是步骤 |


# 致谢与许可

**CC BY-NC-SA 4.0**：注明出处并采用相同许可即可分享和修改，**禁止商业用途**。完整来源列表见 [LICENSE.md](LICENSE.md)。非官方项目：与 Pollen Robotics 或飞特没有关联。
