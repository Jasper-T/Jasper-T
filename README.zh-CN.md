# 嗨，我是 Jasper！👋

[English](https://github.com/Jasper-T) · **简体中文**

我是一名算法工程师，主要做**计算机视觉和大模型推理**。不管模型跑在 GPU 服务器上，还是边缘设备上，我都喜欢弄清楚每一毫秒花在了哪里。🔍

我也喜欢写些小工具，帮自己搞明白开发中遇到的问题。比如，“这个标注框怎么有一半跑到图片外面去了？” 😅

## 🧑‍💻 我平时在做什么

- ⚡ **给推理提速** — 我用 Nsight Systems 和 Nsight Compute 定位性能瓶颈。在一个目标检测项目里，我把 JPEG 解码移到 GPU 上，将多个预处理步骤融合成一个 CUDA 核函数，再用 CUDA Graph 降低核函数启动开销。这几项优化让单帧推理延迟降低了 **30%**。
- 🔌 **让模型切换推理后端** — 我写了一套推理 SDK，让 YOLO 和 DETR 系列模型在 TensorRT、ONNX Runtime 和昇腾 OM 之间切换时，能复用同一套前后处理代码。
- 💬 **部署和评测大模型** — 第一个 Token 要等多久？后面的 Token 生成得有多快？我用 vLLM 和 SGLang 做对比测试，看看张量并行、预填充与解码分离部署会怎样影响延迟和吞吐量。

## 🧰 我的开源工具箱

为了让不同的 Python 脚本能用同一套方式处理标注，我写了 [dsetkit](https://github.com/Jasper-T/dsetkit)。现在 Vision Workbench 和 web-post 也都在用它。

| 项目 | 可以用它做什么 |
| --- | --- |
| 🚀 [ai-inference](https://github.com/Jasper-T/ai-inference) | 用同一套 Python SDK 在 ONNX Runtime 或静态昇腾 OM 后端运行 YOLO、RT-DETR 等模型，自动处理分批、补齐和结果合并。 |
| 🐳 [ai-dev-env](https://github.com/Jasper-T/ai-dev-env) | 为 Linux x86_64 构建 CUDA 开发和推理 Docker 镜像，用 CPU 或 GPU 启动脚本将项目目录挂载到容器中。 |
| 📦 [dsetkit](https://github.com/Jasper-T/dsetkit) | 在 YOLO、Pascal VOC 和 LabelMe 之间转换标注格式，找出缺少对应图片的标注文件，用 Python 计算目标检测指标。 |
| 🖼️ [Vision Workbench](https://github.com/Jasper-T/vision-workbench) | 在网页或桌面端查看标注框、合并多个数据集，复现训练集、验证集和测试集的划分。 |
| 🧪 [web-post](https://github.com/Jasper-T/post_web) | 把图片发给推理 API，查看原始响应，对照真实标注检查预测结果。 |
| 🤖 [ai-skills](https://github.com/Jasper-T/ai-skills) | 给编程智能体装上可复用的技能和工作流，帮你对比算法实现、规划代码改动，并根据暂存区的变更起草提交信息。 |

遇到棘手的标注问题，或者预测结果出乎意料？欢迎到对应仓库提个 Issue，一起看看！🙌
