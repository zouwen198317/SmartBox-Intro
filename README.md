# 智能盒子

**一台干四类活：外观缺陷检查 · 工序顺序与超时 · 尺寸测量 · 条码二维码读码**

1. **外观缺陷检查**：缺件、错装、反装、表面划伤、脏污等缺陷，逐件判定；支持颜色识别；
2. 工序顺序与超时：漏一步、顺序错、超时，都判 NG；
3. 尺寸测量：间距、边长、圆、矩形，超公差自动判 NG；
4. 条码二维码读码：一维码、QR、Data Matrix、PDF417。

- 定位 / 对位：模板匹配、坐标系定位，可用于装配对位与定位引导；
- 每件自动判 OK / NG，NG 亮灯蜂鸣，并通知 PLC 停线或剔除；结果和图片存在本地，审厂、追溯都有记录；
- 落地简单：不用工控机、不用显卡，一根网线接相机，插上鼠标键盘就能用。

![智能盒子 · 接口面](images/box-ports.jpg)

📄 彩页 PDF（中英双语）：[SmartBox_Brochure_CN-EN.pdf](brochures/SmartBox_Brochure_CN-EN.pdf)

[中文](#中文) ｜ [English](#english)

---

## 中文

### 一台干四类活

| 要回答的问题 | 做什么 | 输出 |
| --- | --- | --- |
| 装没装、装对没装对、外观有没有瑕疵？ | **外观缺陷检查**：缺件、错装、反装、表面划伤、脏污等缺陷，逐件判定；支持颜色识别 | 按类别、数量、位置判定 OK / NG |
| 步骤做对了没有？顺序对不对？超时没有？ | **工序顺序与超时**：漏一步、顺序错、超时，都判 NG | 步骤状态、超时、快照 |
| 尺寸在不在公差内？ | **尺寸测量**：间距、边长、圆、矩形，超公差自动判 NG | 测量值、标注、公差结果 |
| 码是什么？内容对不对？ | **条码二维码读码**：一维码、QR、Data Matrix、PDF417 | 码文、核对结果、存档图 |

### 四类检测

#### 外观缺陷检查

回答“有没有、是什么、有几个、对不对”：框出识别到的目标并显示类别与分值，按规则输出 OK / NG，可联动产线并留档。

- 类别 · 数量 · 区域规则
- ROI 区域 + 稳定帧确认
- 颜色识别
- 图像留档与回看

![外观缺陷检查界面](images/box-ui-appearance-inspection.jpg)

#### 工序顺序与超时

在作业过程中显示每一步状态：做了没有、顺序对不对、有没有超时，漏一步就判 NG；只看成品，很难追查到漏了哪一步。

- 手动启动 / 启动 ROI 自动触发
- 顺序 / 无序检查
- 超时判定与 NG 处理
- 步骤记录与统计

![工序顺序与超时界面](images/box-ui-step-sequence.jpg)

#### 尺寸测量

回答“尺寸达没达到公差”：内置间距、边长、圆、矩形、基准线等卡尺工具，支持坐标系定位与模板匹配定位。

- 背光闪测与计数
- 公差与按件输出
- 像素读数；毫米值需现场标定

![尺寸测量界面](images/box-ui-dimension.jpg)

#### 条码二维码读码

回答“码是什么、内容对不对”：内置 ZXing-C++ 3.1.1 引擎，读一维码、QR、Data Matrix、PDF417 等。

- ROI 找码 · 同图多码
- AND 模式
- 内容核对与存档

![条码二维码读码界面](images/box-ui-code-reading.jpg)

### 核心特性

- **一机四用**：四套独立软件跑在同一个盒子里，按工位主任务自由选用；
- **无需工控机**：盒子就是主机，鼠标键盘即插即用；
- **一根网线接相机**：GigE 工业相机单线接入，第二网口接 PLC 或工厂网络；
- **本地运行，数据不上云**：算法推理与图像存储都在盒子本地；
- **产线联动**：Modbus TCP 输出 OK / NG；TCP IO 模块驱动三色灯与蜂鸣器；
- **多项目切换**：一台盒子可配置多个检测项目，换型号切项目即可。

### 技术参数

- 一台工业相机 + 一个盒子即可工作
- 计算平台：ARM 架构边缘计算盒子，嵌入式 Linux；NPU 6 TOPS（INT8），算法本地推理
- 内存与存储：4GB LPDDR4 · 32GB eMMC（可扩展 SSD）
- 相机：单路 GigE / USB3.0 工业相机，200 / 500 / 1200 / 2000 万像素可选
- 镜头：C/CS 接口工业镜头，按工位距离与视野选配
- 显示与网络：HDMI × 1 · 千兆以太网 × 2
- 通讯与 IO：Modbus TCP · TCP IO 模块（OK 绿灯 / NG 红灯 / 蜂鸣器）
- 电源与温度：DC 12V / 5A · 工作温度 0℃ ~ 40℃
- 整机组成：智能盒子 + 工业相机 + 配套镜头，支架可选配
- 安装形式：长立柱悬臂式 / 桌面底座短立柱式 / 桌夹 / 穿孔固定 / 定制支架

![智能盒子 · 顶面](images/box-top.jpg)

![工业相机 · 选配](images/box-camera.jpg)

### 现场安装与落地

![现场实拍 · 桌面工位](images/box-install-desktop.jpg)

![现场实拍 · 冲床旁](images/box-install-press.jpg)

**落地四步**

1. **选相机与光源** — 按视野、分辨率与拍摄方式选配工业相机；尺寸工位同步规划光源与标定；
2. **定规则与样件** — 准备合格、异常与边界样件，逐项验证模型、工序区域、公差或码文规则；
3. **接信号与存档** — 核对 OK / NG 输出、通讯地址、信号时序与图像留档权限；
4. **按真实节拍复核** — 以连续生产样件确认处理速度，复查误判及换型、触发或网络异常下的行为。

### 边界与说明

- 精度、节拍与可检项取决于相机像素、镜头、视野、打光、安装距离与样件本身，需以现场样件测试与验收为准；
- 界面截图及其中 FPS、耗时、读数为测试样例数据，不代表具体项目指标；尺寸测量截图为像素值，量产毫米值须经现场标定；
- 系统面向工位级、单路相机检测；超大视野、多路相机与复杂模型训练需另行评估；MES 等更高层对接为定制项；
- 图像留存周期取决于现场图像量与存储配置；数据存本地，不上云。

### 联系

- 邮箱：zoushiwen@yuanjinger.com
- 官网：www.yuanjinger.com

---

## English

**One box, four jobs: appearance / defect inspection · step sequence and timeout · dimensional measurement · 1D / 2D code reading**

1. **Appearance / defect inspection** — missing, wrong or reversed parts, scratches, stains and other surface defects, judged piece by piece; colour recognition supported.
2. Step sequence and timeout: a missed step, wrong order or overtime is NG.
3. Dimensional measurement: distance, edge, circle, rectangle — out-of-tolerance parts are NG.
4. 1D / 2D code reading: barcodes, QR, Data Matrix, PDF417.

- Positioning / alignment: template matching and coordinate positioning for assembly alignment and guidance.
- Every piece is judged OK / NG automatically; on NG the light and buzzer go off and the PLC is told to stop or reject the part. Results and images stay on the box for audits and traceability.
- Simple to deploy: no industrial PC, no GPU — one Ethernet cable to the camera, mouse and keyboard on site.

![Smart Box · interface panel](images/box-ports.jpg)

📄 Brochure (PDF, bilingual): [SmartBox_Brochure_CN-EN.pdf](brochures/SmartBox_Brochure_CN-EN.pdf)

### One box, four jobs

| Question to answer | What it does | Output |
| --- | --- | --- |
| Installed? Installed correctly? Any surface defects? | **Appearance / defect inspection** — missing, wrong or reversed parts, scratches, stains and other surface defects, judged piece by piece; colour recognition supported | OK / NG by class, count and zone |
| Were the steps done right, in order, on time? | **Step sequence and timeout** — a missed step, wrong order or overtime is NG | Step status, timeout, snapshot |
| Are the dimensions within tolerance? | **Dimensional measurement** — distance, edge, circle, rectangle; out-of-tolerance parts are NG | Measured values, annotations, tolerance results |
| What is the code? Does it match? | **1D / 2D code reading** — barcodes, QR, Data Matrix, PDF417 | Code text, check result, archived image |

### Four inspections

#### Appearance / defect inspection

Is it there, what is it, how many, correct? Targets are boxed with class and score; rules drive OK / NG outputs, line linkage and archiving.

- Class · count · zone rules
- ROI + stable-frame confirmation
- Colour recognition
- Image archiving and review

![Appearance / defect inspection UI](images/box-ui-appearance-inspection.jpg)

#### Step sequence and timeout

Shows each step's status during work — done or not, in order, on time; a missed step is NG. A finished part alone cannot show what was skipped.

- Manual start or start-ROI auto-trigger
- Ordered or unordered step checks
- Timeout judgement and NG handling
- Step records and statistics

![Step sequence and timeout UI](images/box-ui-step-sequence.jpg)

#### Dimensional measurement

Geometry within tolerance? Calipers for distances, edges, circles, rectangles and datum lines, with coordinate positioning and template matching.

- Backlight flash measurement and counting
- Tolerances and per-piece output
- Pixel readings; millimetre values require on-site calibration

![Dimensional measurement UI](images/box-ui-dimension.jpg)

#### 1D / 2D code reading

What is the code, and does it match? ZXing-C++ 3.1.1 engine reads 1D barcodes, QR, Data Matrix, PDF417 and more.

- ROI code finding · multiple codes in one image
- AND mode
- Content check and archiving

![1D / 2D code reading UI](images/box-ui-code-reading.jpg)

### Key features

- **Four apps in one**: four independent applications run on one box; pick the one the station needs;
- **No industrial PC**: the box is the host — plug in a mouse and keyboard;
- **One cable to the camera**: GigE camera on port 1; port 2 connects to a PLC or the factory network;
- **Local and private**: inference and image storage stay on the box;
- **Line integration**: OK / NG over Modbus TCP; a TCP IO module drives the stack light and buzzer;
- **Multi-project switching**: several inspection projects per box; switch models in software.

### Specifications

- One industrial camera + one box
- Compute platform: ARM-based edge computing box, embedded Linux; 6 TOPS (INT8) NPU, on-device inference
- Memory and storage: 4GB LPDDR4 · 32GB eMMC, SSD-expandable
- Camera: single GigE / USB3.0 industrial camera; 2 / 5 / 12 / 20 MP options
- Lens: C/CS-mount industrial lens, selected by working distance and FOV
- Display and network: HDMI × 1 · Gigabit Ethernet × 2
- Protocol and IO: Modbus TCP · TCP IO module (OK green / NG red / buzzer)
- Power and temperature: DC 12V / 5A · operating 0°C to 40°C
- In the box: Smart Box + industrial camera + matched lens; bracket optional
- Mounting: long-column cantilever / desktop short column / desk clamp / through-hole / custom bracket

![Smart Box · top](images/box-top.jpg)

![Industrial camera · optional](images/box-camera.jpg)

### Installation and deployment

![On-site · desktop station](images/box-install-desktop.jpg)

![On-site · next to the press](images/box-install-press.jpg)

**Four steps to go live**

1. **Select camera and lighting** — choose the camera by FOV, resolution and capture mode; plan lighting and calibration for dimensional stations;
2. **Define rules and samples** — prepare OK, NG and borderline samples; validate the model, process zones, tolerances or code rules item by item;
3. **Connect signals and archiving** — verify OK / NG outputs, communication addresses, signal timing and image-archive permissions;
4. **Re-check at real takt** — confirm throughput on consecutive parts; review false calls and behaviour under model change, trigger or network faults.

### Notes and boundaries

- Accuracy, takt and inspectable items depend on camera resolution, lens, FOV, lighting, working distance and the parts themselves; on-site sample testing and acceptance apply;
- UI screenshots and their FPS, timing and readings are test-sample data, not project targets; dimension readings are in pixels and require on-site calibration;
- Workstation-level, single-camera inspection; very large FOV, multi-camera and complex model training need separate evaluation; MES integration is custom;
- Image retention depends on on-site image volume and storage configuration; data stays local and is not uploaded to the cloud.

### Contact

- Email: zoushiwen@yuanjinger.com
- Website: www.yuanjinger.com