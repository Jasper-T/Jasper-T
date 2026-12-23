# Hey, I'm Jasper! 👋

**English** · [简体中文](https://github.com/Jasper-T/Jasper-T/blob/main/README.zh-CN.md)

I'm a machine learning engineer working on **computer vision and LLM inference**. I like figuring out where the milliseconds go, whether I'm running a model on a GPU server or an edge device. 🔍

I also build tools for the questions that come up along the way, like “Why is this bounding box halfway off the image?” 😅

## 🧑‍💻 What I work on

- ⚡ **Speeding up inference** — I use Nsight Systems and Nsight Compute to track down bottlenecks. On one object detection pipeline, I moved JPEG decoding to the GPU, fused preprocessing into a single CUDA kernel, and used CUDA Graphs to reduce launch overhead. Together, those changes cut per-frame latency by **30%**.
- 🔌 **Switching inference backends** — I built an SDK so I can run YOLO and DETR models with TensorRT, ONNX Runtime, or Ascend OM and reuse the same preprocessing and postprocessing code.
- 💬 **Serving LLMs** — How quickly does the first token arrive? How fast do the rest follow? I benchmark vLLM and SGLang to see how tensor parallelism and running prefill and decoding on separate GPUs affect latency and throughput.

## 🧰 My open-source toolbox

I built [dsetkit](https://github.com/Jasper-T/dsetkit) to give my Python scripts a common way to handle annotations. It now powers both Vision Workbench and web-post.

| Project | What you can do with it |
| --- | --- |
| 🚀 [ai-inference](https://github.com/Jasper-T/ai-inference) | Run YOLO and RT-DETR on ONNX Runtime or Ascend (static OM) with one Python SDK that handles batching, padding, and merging results. |
| 🐳 [ai-dev-env](https://github.com/Jasper-T/ai-dev-env) | Build CUDA Docker images for development and inference on Linux x86_64. Launch scripts mount your project in a CPU or GPU container. |
| 📦 [dsetkit](https://github.com/Jasper-T/dsetkit) | Convert between YOLO, Pascal VOC, and LabelMe, find labels with missing images, and compute detection metrics in Python. |
| 🖼️ [Vision Workbench](https://github.com/Jasper-T/vision-workbench) | Inspect bounding boxes, combine datasets, and recreate the same train, validation, and test splits on the web or desktop. |
| 🧪 [web-post](https://github.com/Jasper-T/post_web) | Send images to an inference API, inspect the raw responses, and compare predictions with ground truth. |
| 🤖 [ai-skills](https://github.com/Jasper-T/ai-skills) | Give your coding agent reusable skills and workflows to compare algorithm implementations, plan changes, and draft commit messages from staged changes. |

Found a tricky annotation or an unexpected prediction? Feel free to open an issue in the relevant repo. I'd love to take a look! 🙌
