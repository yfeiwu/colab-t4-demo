# colab-t4-demo · Colab T4 图像任务 Demo

[在线体验](https://yfeiwu.github.io/colab-t4-demo/) · Live demo on GitHub Pages

在 Google Colab 免费 Tesla T4（14 GiB）上，对同一张 COCO 图片一次跑通图像分类、目标检测、语义分割三项经典视觉任务的实测 Demo。页面展示的耗时与显存均为真实运行数据，峰值显存仅约 0.73 GiB。

A measured demo running image classification, object detection, and semantic segmentation on one COCO image with a free Colab Tesla T4 (14 GiB). All timings and VRAM figures are real measurements; peak VRAM was only ~0.73 GiB.

## 三项任务

| 任务 | 模型 | 结果 | 耗时（含预热） |
| --- | --- | --- | --- |
| 图像分类 | ResNet50 | tabby 52.5% · tiger cat 21.0% · Egyptian cat 4.9% | ~1145 ms |
| 目标检测 | Faster R-CNN | 5 个检测框（cat ×2 / remote ×2 / couch），可按类别筛选高亮 | ~565 ms |
| 语义分割 | DeepLabV3 | cat 36.6% · sofa 48.6% · background 14.8%，占比环图 | ~322 ms |

## 页面上有什么

- 左文右图 Hero + 编号章节，瑞士网格排版（UI/UX Pro Max 设计系统：紫 #7C3AED / 粉 #EC4899）
- 分类 Top-3 条形图、检测框叠加与类别筛选、分割环图与堆叠条
- 耗时与显存指标卡，大号等宽数字
- 深色模式、手机端无横向溢出

## 使用

打开[在线页面](https://yfeiwu.github.io/colab-t4-demo/)即可。单文件页面，零外部依赖，也可下载 `index.html` 本地打开。

## 说明

- 演示图片为 COCO 数据集 `000000039769.jpg`（沙发上的两只猫）
- Colab 是远程 GPU 车间：代码在 Colab 虚拟机上运行，本页只展示结果，不做实时推理

## 文件结构

```text
index.html   单文件演示页（数据与样式全部内嵌）
README.md    本说明
```

## 许可

MIT（页面代码）。演示图片版权归 COCO 数据集所有。
