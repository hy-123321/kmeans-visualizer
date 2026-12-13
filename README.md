# K-Means 聚类算法迭代过程可视化

[![tests](https://github.com/hy-123321/kmeans-visualizer/actions/workflows/tests.yml/badge.svg)](https://github.com/hy-123321/kmeans-visualizer/actions/workflows/tests.yml)

## 一、项目简介

本项目是“拼好组”为《计算机与专业基础研讨》大作业开发的桌面演示程序。程序使用 Python 的 Tkinter 构建界面、Matplotlib 绘制图形，完整模拟 K-Means 聚类算法在二维数据上的迭代过程：散点按所属簇着色，质心随迭代移动，SSE 与轮廓系数实时更新，帮助学习者直观理解无监督学习中的聚类机制。

## 二、安装与运行指南

### 1. 环境依赖

- 操作系统：Windows 10/11、macOS 或 Linux
- Python 版本：Python 3.8 及以上
- 第三方库：NumPy、Matplotlib；Tkinter、csv、math、random 等为标准库，随 Python 自带

```
pip install -r requirements.txt
```

（也可手动安装：`pip install numpy matplotlib`）

### 2. 运行步骤

打开终端（Terminal）或命令提示符，执行以下命令：

```
# 1. 克隆项目到本地
git clone https://github.com/hy-123321/kmeans-visualizer.git

# 2. 进入项目目录
cd kmeans-visualizer

# 3. 安装依赖
pip install -r requirements.txt

# 4. 运行主程序
python K-means.py

# 5. 不弹窗口，只跑单元测试（28 项）
python K-means.py --self-test
```

## 三、项目结构与模块职责

程序按职责划分为若干模块，各模块只通过固定接口交互，便于独立开发和单元测试：

```
K-means.py                     程序入口（python K-means.py）
pyproject.toml                 项目元数据与依赖声明
requirements.txt               运行依赖清单
kmeans_lab/                    源码包
├── config.py                  全局常量、类型别名、数据集清单
├── algorithm.py               KMeans2D 状态机：分配簇、更新质心、收敛判断
├── initialization.py          质心初始化：随机选点与 K-means++
├── data.py                    四种数据形状生成（三簇 / 四簇 / 同心圆 / 笑脸）
├── metrics.py                 SSE、轮廓系数、K 值推荐
├── view.py                    Matplotlib 绘制：散点、置信椭圆、K 值分析图
├── ui.py                      Tkinter 界面布局与控件样式
├── animation.py               单步补间的帧控制与连续运行调度
├── export.py                  聚类结果 CSV 与可视化图像导出
├── app.py                     控制器：界面状态与各模块的调用关系
├── main.py                    命令行入口与测试调度
└── __init__.py                包信息与版本号
tests/                         单元测试（28 项，覆盖数据、算法、指标、动画、绘制与导出）
tools/
└── generate_figures.py        用真实运行结果生成文档配图
images/                        文档配图（由上述脚本生成）
.github/workflows/tests.yml   持续集成：每次提交自动跑单元测试
docs/
├── MANUAL.md                  操作手册
├── AI_Prompts_Log.md          AI 协作记录
├── 算法说明.md                 算法原理说明（张迎奥）
└── UI设计说明.md               界面设计说明（庞照阳）
```

源文件路径示例：`kmeans_lab/main.py`、`kmeans_lab/ui.py`、`kmeans_lab/algorithm.py`——都在 `kmeans_lab` 目录下，不在仓库根目录。

数据流为：`app` 读取界面设置 → `data` 生成数据 → `algorithm` 迭代并调用 `metrics` 计算指标 → `view` 按当前状态重绘 → `animation` 控制重绘的节奏。算法层不依赖任何界面代码，因此可以脱离图形界面单独测试。

## 四、GitHub 仓库链接与 Git 协作记录

仓库地址：https://github.com/hy-123321/kmeans-visualizer

访问权限：公开（Public）

### 分支记录（Branch History）：

- **main**：主分支，存放合并后的稳定版本。
- **feature/ui**：界面布局与图形绘制分支。
- **feature/core**：核心算法与控制器分支。
- **docs/requirements**：需求与设计文档编写分支。

### 冲突解决记录（Merge Conflict Resolution）

「置信椭圆显示开关」与「动画速度调节」两个功能分别由张迎奥、叶世航在各自的分支（`feature/ellipse-toggle`、`feature/animation-speed`）上开发。两者都修改了 `kmeans_lab/app.py` 和 `kmeans_lab/ui.py` 的同一位置，合并动画速度分支时 Git 无法自动判定，产生两处冲突：

| 冲突文件 | 冲突内容 | 双方修改 | 解决方式 |
|---|---|---|---|
| `kmeans_lab/app.py` | `__init__` 中的界面状态变量 | 张迎奥新增 `show_ellipse`；叶世航新增 `speed_var` | 两个功能都需要，两行都保留 |
| `kmeans_lab/ui.py` | 「重新初始化质心」按钮后的控件 | 张迎奥新增「显示置信椭圆」勾选框；叶世航新增「动画速度」滑块 | 滑块在前、勾选框在后，两个控件都保留 |

解决过程：查看 `<<<<<<<` / `=======` / `>>>>>>>` 冲突标记 → 确认两个功能互不冲突、都应保留 → 手工合并并删除标记 → 检查冲突标记清零 → 运行 `python K-means.py --self-test` 确认测试通过 → 提交合并（`e3bafe6`）。

### 核心提交记录（Commit History）节选：

以下条目与 `git log --oneline` 输出一致，可在仓库 Commits 页面逐条核对。

- 8daa59f [袁恒宇] merge: 合并庞照阳的小组信息 UI 与文档
- c188e95 [袁恒宇] merge: 合并 feature/animation-speed（动画速度调节）
- e3bafe6 [叶世航] fix: 解决动画速度与椭圆开关的合并冲突
- e9bdf34 [叶世航] feat(animation): 增加动画速度调节，并补充对应测试
- a84a305 [袁恒宇] merge: 合并 feature/ellipse-toggle（置信椭圆开关）
- 932810f [张迎奥] feat(ui): 增加置信椭圆显示开关
- ed51503 [张迎奥] chore: 补丁文件不入库，忽略 *.patch
- 7e59659 [张迎奥] docs: 算法说明改为自己表述
- 8733680 [袁恒宇] ci: 矩阵只保留 Python 3.12，移除已 EOL 的 3.9

## 五、软件运行截图

程序主界面：

<img width="2476" height="1634" alt="K-means可视化程序截图" src="https://github.com/user-attachments/assets/9b438744-9166-4be5-9040-6c03a40313b6" />

画布上的聚类结果（数据：四簇高斯分布，种子 42，跑至收敛）：

| 三簇高斯 K=3 | 四簇高斯 K=4 | 同心圆 K=2（非凸失效） |
|---|---|---|
| ![](images/01_blobs_k3.png) | ![](images/03_four_blobs_k4.png) | ![](images/05_rings_k2.png) |

K 值分析（肘部法与轮廓系数，K=2–8）：

![](images/07_k_analysis.png)

> 以上配图由 `tools/generate_figures.py` 用同一套算法模块运行生成，可在项目根目录执行 `python tools/generate_figures.py` 复现。

## 六、主要功能说明

- **数据生成**：内置三簇高斯、四簇高斯、同心圆、笑脸轮廓四种数据形状，可调节样本数（60–500）、随机种子与数据离散程度，相同参数可复现同一批数据。
- **簇数 K**：支持 K = 2–8，切换后立即重新聚类。
- **质心初始化**：支持 K-means++ 与随机选点两种方式，也可在图上依次点击 K 个位置手动指定初始质心（Esc 取消）。
- **单步迭代 / 连续运行**：单步执行一轮“分配簇 + 更新质心”，质心以补间动画移动到新位置；连续运行按固定节奏自动迭代，可随时暂停。
- **动画速度调节**：侧栏提供 0.5–2 倍速滑块，实时调整补间动画与连续运行的节奏，便于在演示时放慢观察、加快跳过。
- **实时可视化**：散点按簇着色，质心以黑色叉号标记，彩色虚线为各簇的 95% 置信椭圆（按协方差矩阵计算），箭头指示质心在本轮从旧位置到新位置的位移。
- **置信椭圆开关**：可通过侧栏勾选框随时显示或隐藏置信椭圆，关掉后画布只剩散点与质心，便于观察簇的真实边界与离群点。
- **指标面板**：实时显示迭代轮数、簇内平方和（SSE）、轮廓系数与有效簇数；状态栏给出 SSE 相对初始状态的下降比例。
- **结果面板**：列出每个簇的样本数与质心坐标。
- **K 值分析**：对 K = 2–8 分别聚类至收敛，绘制 SSE 肘部曲线与轮廓系数曲线，自动标注推荐 K 值并给出综合建议。
- **结果导出**：导出每个样本的坐标、所属簇与对应质心为 CSV；可将当前可视化保存为 PNG / PDF / SVG / EPS 图像。
- **小组信息**：侧栏底部展示小组名「拼好组」与成员名单。

## 七、贡献者名单

本程序由“拼好组”共同开发：

- **袁恒宇**（项目经理 PM）：统筹进度与规范、核心算法、代码合并与冲突解决、README 编写
- **庞照阳**（UI/UX 交互设计师）：界面布局与配色、小组信息展示、操作手册与界面设计说明
- **张迎奥**（算法工程师）：数据生成、质心初始化、置信椭圆开关与算法说明
- **叶世航**（动画与文档）：动画控制与速度调节、合并冲突解决、测试

## 八、开源协议

本项目采用 MIT License 开源协议。欢迎将其用于计算机科学的教学与展示！
