# 论文阅读笔记 · 计算机视觉科研入门任务书

本目录对应《计算机视觉科研入门任务书》（张聪课题组，山东大学）第 2–3 周"论文系统阅读"的交付要求：**论文笔记 × 22 篇 + 1 篇流派对比笔记**（W2+W3 共交付）。笔记按任务书规定的四段格式书写，使用 Markdown + LaTeX，便于在 GitHub 上直接阅读与做版本管理。

> 说明：本仓库当前已归档 **第 2 周（骨干网络 & 网络增强模块）中 3 篇 🟢 AI 辅助阅读** 的笔记与配套讲义：06 Dilated Convolution、08 FPN、09 SENet。其余篇目将按阅读进度陆续补齐。

## 目录结构

```
paper-notes/
├── README.md                 # 本文件：索引与使用说明
├── notes/                    # 论文笔记（任务书四段格式）
│   ├── 06_dilated-convolution.md
│   ├── 08_fpn.md
│   └── 09_senet.md
└── handouts/                 # 配套"AI 辅助阅读讲义"的 Markdown 源（桌面另有 Word 版）
    ├── 06_dilated-convolution-handout.md
    ├── 08_fpn-handout.md
    └── 09_senet-handout.md
```

## 笔记索引

| # | 论文 | 阅读方式 | 任务书阅读要点 | 笔记 | 讲义 |
|---|------|---------|---------------|------|------|
| 6 | Dilated Convolution — Multi-Scale Context Aggregation（ICLR 2016） | 🟢 AI 辅助 | 膨胀卷积扩大感受野 | [notes/06_dilated-convolution.md](notes/06_dilated-convolution.md) | [handouts/06](handouts/06_dilated-convolution-handout.md) |
| 8 | FPN — Feature Pyramid Networks（CVPR 2017） | 🟢 AI 辅助 | 多尺度特征融合，后续检测分割标配 | [notes/08_fpn.md](notes/08_fpn.md) | [handouts/08](handouts/08_fpn-handout.md) |
| 9 | SENet — Squeeze-and-Excitation Networks（CVPR 2018 / TPAMI 2020） | 🟢 AI 辅助 | Channel attention 经典实现 | [notes/09_senet.md](notes/09_senet.md) | [handouts/09](handouts/09_senet-handout.md) |

## 任务书规定的笔记格式

```
1. 一句话说清：解决什么问题？怎么解决的？
2. 核心图/公式（手画或截图）
3. 关键实验数据
4. 【精读篇专属】我的思考：局限性？边界条件？消融实验为什么选这些？
```

- 🟢 **AI 辅助可读篇**（本目录当前三篇）：第 1–3 项为必写，第 4 项作为"选做延伸"保留（AI 搭骨架，关键图表/公式/实验自己精读）。
- 🔴 **必须自精读篇**（ResNet、Deformable Conv v1/v2、Faster R-CNN、YOLOv1、Focal Loss、Transformer、ViT、DETR）：四项全写，第 4 项为重点。

## 阅读方法（任务书）

| 阅读方式 | 说明 | 时长 |
|---------|------|------|
| 🤖 AI 辅助读 | 用 LLM 总结核心 idea → 精读关键图表/公式/实验 → 写笔记 | 约 0.5–1 h/篇 |
| 📖 自己精读 | 从头到尾完整读，理解推导细节、设计动机、消融实验逻辑 | 约 2 h/篇 |

配套的"AI 辅助阅读讲义"给出一条 60 分钟路线（讲义导读 → 一页速览 → 问题从哪来 → 方法精读 → 实验数据 → 消融拆解 → 批判性思考 → 谱系定位 → 自测 10 问 → 10 分钟动手代码 → 笔记模板）。讲义中的图号、表号指原论文编号，实验数字取自原论文；标 ★ 处请自己动笔推一遍，不要直接抄结论。

## 更新方式

```bash
cd git            # 本仓库本地目录
git add paper-notes
git commit -m "docs(paper-notes): add note for XX"
git push origin main
```

- 建议每读完一篇就提交一次，commit message 写清篇号与改动（对应任务书"从第一天起每天至少 commit 一次"）。
- 新增笔记请沿用 `notes/NN_short-name.md` 命名，并在上表登记；新增讲义源放 `handouts/`。
- 图片建议放在 `paper-notes/figures/` 下并在笔记中用相对路径引用。

## 备注

- 数字与结论均核对自原论文（如与后续版本有出入，以原论文为准）；笔记为学习整理，含 AI 辅助生成的初稿与人工核对。
- 中文全文译稿（20 篇）与三份讲义 Word 版保存在本地桌面，不纳入本仓库。
