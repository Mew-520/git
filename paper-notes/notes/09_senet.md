# 论文笔记 09 · SENet（挤压与激励网络）

| 项 | 内容 |
|---|---|
| 论文 | *Squeeze-and-Excitation Networks* |
| 作者 | Jie Hu, Li Shen, Samuel Albanie, Gang Sun, Enhua Wu（中科院软件所；国科大；牛津 VGG；Momenta；澳门大学；中科院自动化所） |
| 会议 | CVPR 2018 / TPAMI 2020 扩展版 · arXiv:1709.01507 |
| 任务书定位 | 第 2 周 · 骨干网络与网络增强模块 · 🟢 AI 辅助阅读 |
| 阅读要点 | Channel attention 经典实现 |
| 阅读日期 | 2026-12-31 |
| 配套讲义 | [handouts/09_senet-handout.md](../handouts/09_senet-handout.md)（桌面另存 Word 版） |

---

## 1. 一句话说清

**解决什么问题：** 卷积输出是"所有输入通道在局部感受野内的加权和"，通道之间的关系被隐式、局部地纠缠在滤波器权重里，且与样本无关；空间维已有大量工作（多分支、空间注意力），通道维却缺少显式的、随输入变化的建模。

**怎么解决的：** 提出 **SE 块**：**Squeeze**（全局平均池化得到通道描述符 z）→ **Excitation**（瓶颈 FC + ReLU + FC + Sigmoid 学出通道门控 s）→ **Scale**（逐通道相乘）。它即插即用、新增算力仅 0.26% GFLOPs，在 ImageNet / CIFAR / Places365 / COCO 一致涨点，作为基础模型拿下 ILSVRC 2017 分类第一，并成为通道注意力的事实标准。

## 2. 核心图/公式

**图 1：SE 块结构**　$X \in \mathbb{R}^{H'\times W'\times C'} \xrightarrow{F_{tr}} U \in \mathbb{R}^{H\times W\times C} \to$ GAP → FC(C/r) → ReLU → FC(C) → Sigmoid → 逐通道缩放 → $\tilde{X}$。

**式 (1)** 卷积输出（通道关系隐含求和里）：$u_c = v_c * X = \sum_{s=1}^{C'} v_c^s * x^s$，$u_c \in \mathbb{R}^{H\times W}$。

**式 (2) Squeeze（全局信息嵌入）**：

$$
z_c = F_{sq}(u_c) = \frac{1}{H\times W}\sum_{i=1}^{H}\sum_{j=1}^{W} u_c(i,j)
$$

**式 (3) Excitation（自适应重校准）**：$s = F_{ex}(z, W) = \sigma(W_2\, \delta(W_1 z))$，$\delta$ 为 ReLU，$W_1 \in \mathbb{R}^{(C/r)\times C}$，$W_2 \in \mathbb{R}^{C\times (C/r)}$，$r$ 默认 16。

**式 (4) Scale**：$\tilde{x}_c = F_{scale}(u_c, s_c) = s_c \cdot u_c$。

**为什么是 Sigmoid**：门控需满足两条标准 —— ① 能学非线性交互；② **非互斥**（允许多个通道同时被强化），而 Softmax 是竞争式、近 one-hot；Sigmoid 逐通道独立给出 (0,1) 权重。**为什么瓶颈**：把参数从 $C^2$ 压到 $2C^2/r$，限复杂度、助泛化且保留非线性。

**参数量**：$2C^2/r$（去掉 FC 偏置，原文发现 ResNet 上去偏置更好）。$r=16$ 时：$C=64\to512$，$256\to8192$，$512\to32768$，$1024\to131072$，$2048\to524288$。

**插入方式（3.3 节）**：VGG 每卷积 + 激活后插；Inception 以整个模块作 $F_{tr}$；ResNet 取残差分支为 $F_{tr}$，SE 在**与恒等分支相加之前**做。

> 核心图：对照原论文图 1（SE 块）、图 2（SE-Inception）、图 3（SE-ResNet 模块）。可另存截图或手绘到 `figures/` 目录。

## 3. 关键实验数据

**ImageNet 单裁剪 top-5 错误率（%，5.1 节）**

| 模型 | top-5 | 备注 |
|---|---|---|
| ResNet-50 | 7.48 | 基线 |
| SE-ResNet-50 | **6.62** | −0.86；3.87 对 3.86 GFLOPs（+0.26%），参数量 28.1M 对 25.6M；接近 ResNet-101 的 6.52 但算力为其一半 |
| SE-ResNet-101 | 6.07 | ResNet-152 为 6.34 |
| ResNeXt-50 (32×4d) | 5.90 | SE-ResNeXt-50 **5.49**，超过 ResNeXt-101 的 5.57（后者参数/算力近 2 倍） |
| Inception-ResNet-v2（复现） | 5.21 | SE 版 **4.79** |
| MobileNet / ShuffleNet（top-1） | 28.4 / 32.6 | SE 版 **25.3 / 31.0**（−3.1 / −1.6） |

**其他数据集（错误率 %，5.x 节）**

| 数据集 / 模型 | 基线 | SENet |
|---|---|---|
| CIFAR-10 · ResNet-110 | 6.37 | 5.21 |
| CIFAR-10 · ResNet-164 | 5.46 | 4.39 |
| CIFAR-10 · WRN-16-8 | 4.27 | 3.88 |
| CIFAR-10 · Shake-Shake+Cutout | 2.56 | 2.12 |
| CIFAR-100 · ResNet-110 | 26.88 | 23.85 |
| CIFAR-100 · ResNet-164 | 24.33 | 21.31 |
| CIFAR-100 · WRN-16-8 | 20.43 | 19.14 |
| CIFAR-100 · Shake-Even+Cutout | 15.85 | 15.41 |
| Places365 · ResNet-152（top-5） | 11.61 | 11.01（此前 SOTA Places-365-CNN 11.48） |
| COCO Faster R-CNN · ResNet-50（AP / AP@0.5） | 38.0 / 57.9 | 40.4 / 61.0 |
| COCO Faster R-CNN · ResNet-101（AP / AP@0.5） | 39.9 / 60.1 | 41.9 / 62.7 |

**ILSVRC 2017**：集成测试 top-5 **2.251%** 第一（2016 冠军 2.991%，相对降低约 25%）；单模型 SENet-154 @320×320：top-1 18.68%、top-5 4.47%。训练：ImageNet 1.28M 图，SGD 批量 1024、初始 lr 0.6 每 30 epoch ÷10、100 epoch、$r=16$。实测耗时：190 → 209 ms（批量 256、8×Titan X，**+10%**）。

**消融（第 6 节，ImageNet，ResNet-50）**

| 维度 | 结果（top-5 %） | 结论 |
|---|---|---|
| 缩减率 $r$ | $r=16$：top-1 22.28 / top-5 6.03 / 28.1M（原 ResNet-50 23.30 / 6.55 / 25.6M） | 不单调，过小参数暴涨；$r=16$ 平衡 |
| Squeeze | GAP 22.28 / 6.03 对 GMP 22.57 / 6.09 | 平均略好，两者都有效、稳健 |
| Excitation 非线性 | ReLU **6.98**、tanh 6.38，均差于 Sigmoid | ReLU 门控甚至差于无 SE 基线 |
| 插入阶段 | 仅 stage2 / 3 / 4 / 全部：6.48 / 6.32 / 6.22 / **6.03** | 各阶段均有益、互补，全加最好 |
| 集成策略 | SE-PRE 6.00 / SE-POST **6.35** / SE-Identity 6.15 / 标准 6.03 | 相加之后（POST）变差；残差聚合前施加则位置较稳健 |
| 块内位置 | 紧跟残差单元 3×3 卷积之后：6.02，25.8M | 位置更靠前也能达相当精度、参数更少 |

## 4. 我的思考（AI 辅助篇的选做延伸）

- **边界条件 / 何时会崩：** ① 只有通道注意力，全局平均池化把 H×W 压成一个标量，**丢失空间位置信息**；同一通道内不同位置重要性差异大时（小目标密集、需要精细定位），纯通道门控不够 → CBAM（串接空间注意力）、Coordinate Attention（方向池化）是补丁。② 门控依赖 Sigmoid 饱和，$r$ 过小参数量暴涨、过大欠拟合，$C<r$ 时瓶颈维度退化。③ 特征图空间极小（1×1）或背景占比极高时 GAP 统计被背景稀释。④ 部署时 GAP + FC 访存开销使实测延迟增幅（+10%）远大于 FLOPs 增幅（+0.26%），移动端会用 hard-sigmoid 或只部分块加 SE（MobileNetV3）。
- **局限性：** 最该追问的归因问题 —— SE 同时增加了参数与有效深度（+2.5M、+0.26% FLOPs），**涨点有多少来自容量而非注意力**？后续 ECA-Net 等质疑 SE 的增益可能部分来自模型容量，并用 1D 卷积去掉瓶颈把参数降到 $O(C)$。严格对照应是"等参数、等深度但无门控"的基线。另：SE 不改变感受野、不做多尺度、不解决样本不平衡，它是骨干上的"稳定加一点"，不是范式转变。
- **消融为什么这么选：** 作者沿"聚合算子 / 门控函数（含偏置）/ 缩减率 / 插入阶段 / 集成位置 / 块内最终位置"六个设计维度各自控制变量；用"ReLU 门控比不带 SE 还差"这种负结果反证 Sigmoid 的必要性，并如实报告。缺的正是"同参数对照"这一组，这是读论文时自己可以补做的实验。另注意 top-5 出现 6.62（5.1 节单裁剪）与 6.03（第 6 节消融表）两套数字，来自不同表格/设置，引用要注明出处、不可混用。
- **可迁移的想法：** （1）SE 模板（全局统计 → 小 MLP → 逐维门控）可泛化到任意"组"：按通道是 SE、按空间位置是空间注意力、按分支是 SKNet；（2）把 SE 与 Transformer 对照：SE 是沿**通道轴**的全局标量门，Transformer self-attention（17 号）是沿 **token 轴**、位置相关、多头两两加权 —— 两条不同的注意力轴，放在一起理解 CNN 与 ViT 的区别非常清楚；（3）检测/分割骨干里的 SE-FPN、SE-ResNet 检测器都有稳定迁移（COCO +2.0~+2.4 AP）。

## 参考

- 原论文：Hu et al., *Squeeze-and-Excitation Networks*, CVPR 2018；TPAMI 2020 扩展版；arXiv:1709.01507；代码 https://github.com/hujie-frank/SENet
- 中文材料：桌面 `09_SENet_挤压与激励网络_中文翻译.docx`；本仓库讲义 `handouts/09_senet-handout.md`
- 相关论文：CBAM（Woo 2018）、ECA-Net（Wang 2020）、SKNet（Li 2019）、ResNeSt（Zhang 2020）、MobileNetV3（Howard 2019）、EfficientNet（Tan 2019）
