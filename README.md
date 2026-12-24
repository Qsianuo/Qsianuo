<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" alt="Qsianuo — AI Application Engineer" width="100%">
  </picture>
</div>

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-Computer%20Vision-8B5CF6?style=flat-square)
![OpenVINO](https://img.shields.io/badge/OpenVINO-Inference-0071C5?style=flat-square&logo=intel&logoColor=white)
![ROCm](https://img.shields.io/badge/AMD-ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
[![Email](https://img.shields.io/badge/Email-Qs2037915574%40outlook.com-0E7C86?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:Qs2037915574@outlook.com)

**专注 AI 应用工程：机器视觉成像方案 · 本地实时语音转写 · INT8 量化与 AMD 平台推理加速。**

</div>

---

## 01 / 精选项目

### [Vision Spec Generator](https://github.com/Qsianuo/vision-spec-generator) · 机器视觉成像方案生成器

[![demo online](https://img.shields.io/badge/demo-online-2EA44F?style=flat-square)](https://qsianuo.github.io/vision-spec-generator/)
[![license GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/Qsianuo/vision-spec-generator/blob/main/LICENSE)

> 输入一张样品图和四行检测需求，输出相机、镜头、光源、控制器四组可落地的成像方案，并附上每一步计算式、出处与自检结论。

- **先诊断再选型**：分析样品图的灰度差、过曝 / 欠曝与清晰度，用图像证据修正光源与硬件方案。
- **四组方案与公式**：根据视野、精度、工作距离与运动条件，推导相机、镜头、光源、控制器的关键指标。
- **自检复算闭环**：将方案代回公式，检查景深、曝光、工作距离、靶面与通道冲突，并反解修复方向（光圈 F 数、速度上限、焦距档位）。
- **零依赖交付**：计算仅用 Python 标准库，输出一页可打印的 HTML 方案书；网页端内置 3D 光学实验室。

<div align="center">

**[在线体验](https://qsianuo.github.io/vision-spec-generator/)**　·　**[查看源码](https://github.com/Qsianuo/vision-spec-generator)**

</div>

### [EchoNote · 声记](https://github.com/Qsianuo/echonote) · 本地录音 + 实时语音转文字

[![release](https://img.shields.io/badge/release-v1.0.4-087F78?style=flat-square)](https://github.com/Qsianuo/echonote/releases/latest)
[![license MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](https://github.com/Qsianuo/echonote/blob/main/LICENSE)
![offline ready](https://img.shields.io/badge/offline-ready-465CC7?style=flat-square)

> 边说边出字，录音不上传；模型装好后完全离线，支持中、英、日、韩等多语言。

- **实时字幕 + 定稿精修**：zipformer 流式出实时字幕，SenseVoice int8 定稿并自动补标点（本机 8.95 s 中文样音、个人模式：2.0 s、RTF 0.23、CER 0.0%），Whisper 可选。
- **完整录音链路**：80 Hz 高通 + 工频陷波 + 两级抗混叠低通 + 自适应增益；支持暂停 / 继续、回放联动与 TXT / SRT / WAV / MD 导出。
- **多端本地运行**：Windows 绿色便携包、Android App（原生 sherpa-onnx）、局域网扫码让 iPhone 免装使用。
- **可验证的离线**：`--offline` 强制断网启动，`--self-test` 自检模型与依赖；v1.0.4 起长录音精修不丢段，并支持术语按读音纠错。

<div align="center">

<img src="https://raw.githubusercontent.com/Qsianuo/echonote/main/docs/screenshot.png" alt="EchoNote 录音与实时字幕界面" width="720">

**[下载 Windows 版](https://github.com/Qsianuo/echonote/releases/latest)**　·　**[查看源码](https://github.com/Qsianuo/echonote)**

</div>

## 02 / 量化与 AMD 平台实验

围绕 YOLO26 目标检测的推理加速与 AMD 平台实践，从 ROCm 环境验证、GPU 训练，到 OpenVINO INT8 量化与 CPU+GPU 异构流水线，全部基于真实设备与可复核数据。

### [YOLO26 ROCm Day 1 Labs](https://github.com/Qsianuo/yolo26-rocm-day1-labs) · ROCm 环境验证与 GPU 训练

在 RX 7900 XTX（gfx1100）+ Windows 原生 ROCm 7.14.1 上实测：**6/6 Notebook 通过**、**16/16 回归测试通过**，含两次 12-Epoch 真实训练。内容覆盖环境预检、推理与阈值、数据标注 QA、GPU 训练、mAP 评估与受控 A/B 实验；另附 Radeon Cloud Linux 部署指南（当前为静态兼容核查，尚未在真实云 GPU 复验）。

### [YOLO26 OpenVINO × ROCm Day 2 Labs](https://github.com/Qsianuo/yolo26-openvino-rocm-day2-labs) · INT8 量化与 CPU+GPU 异步流水线

在 AMD EPYC 9334 + Radeon PRO W7900D 云 / 容器环境完成六组实验：OpenVINO CPU 较 PyTorch CPU **2.28×**；NNCF INT8 量化 **1.26×**（ΔmAP −0.0667，速度收益与精度代价同时报告）；ROCm GPU 分辨率与 Batch 实验；CPU+GPU 异步流水线吞吐 **1.42×**。全程固定官方 `yolo26l.pt`，不换小模型刷数据；关键数字附逐次 CSV、SHA256 与独立审计脚本。

<sub>说明：以上 YOLO26 实验仓库为 Fork / 实验记录；上游项目与原始贡献归属以各仓库信息为准。主页将其作为技术验证经历展示，不列为原创主项目。</sub>

## 03 / 工程方法

<div align="center">

**需求量化**　→　**样本验证**　→　**方案计算**　→　**实现与测试**　→　**结果复核**

</div>

我关注工程结论能否被复现和检查：关键参数有计算依据，实验数据有记录，已验证结果与已知限制明确区分。

---

## 04 / Contribution Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Qsianuo/Qsianuo/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Qsianuo/Qsianuo/output/github-contribution-grid-snake.svg">
  <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/Qsianuo/Qsianuo/output/github-contribution-grid-snake.svg" width="100%">
</picture>

<sub>每一次提交，都是一次可追溯的工程迭代。</sub>

</div>

## 05 / 联系

<div align="center">

**Email**　[Qs2037915574@outlook.com](mailto:Qs2037915574@outlook.com)　·　**GitHub**　[@Qsianuo](https://github.com/Qsianuo)

</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
    <img src="assets/footer-light.svg" alt="Building practical AI systems" width="100%">
  </picture>
</div>
