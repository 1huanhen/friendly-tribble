# 安全帽佩戴检测系统

基于 YOLOv8 的工地安全合规检测应用。上传工地图片/视频，自动识别画面中是否佩戴安全帽，并统计佩戴率。

## 1. 项目简介

在建筑施工场景中，未佩戴安全帽是常见安全隐患。传统人工巡查效率低、易遗漏。本项目训练一个目标检测模型，自动识别画面中的「佩戴安全帽」与「未佩戴安全帽」目标，帮助安全管理人员快速发现违规行为。

## 2. 主要功能

- **单图检测**：上传图片，框出每名工人并标注是否佩戴安全帽；内置示例图可一键体验
- **批量检测**：一次上传多张图片，输出汇总表格（佩戴/未佩戴/佩戴率），支持打包下载全部标注结果（ZIP）
- **视频检测**：上传视频逐帧检测，支持播放/暂停/停止重置，实时显示当前帧统计
- **摄像头检测**：调用本地摄像头，点击开启/关闭控制，随时刷新检测帧
- **统计输出**：佩戴/未佩戴数量、佩戴率进度条与合规提示，检测结果明细表（类别/置信度/坐标/可靠性），支持下载标注结果图
- **模型状态栏**：界面顶部实时显示当前权重文件、运行设备（CPU/GPU）、工作模式
- **低置信度过滤**：默认置信度阈值 0.40，滤除边缘残缺目标造成的误检；明细表对置信度 <0.50 的结果标注"⚠️ 偏低，可能误检"

## 3. 技术方案

| 项目 | 内容 |
|---|---|
| 数据集 | 公开 Safety Helmet Detection 数据集（YOLO 格式，约 5000 张） |
| 类别 | 0 = helmet（佩戴），1 = head（未佩戴） |
| 模型 | YOLOv8n（ultralytics）+ COCO 预训练迁移学习 |
| 开发框架 | PyTorch + Streamlit |
| 应用形式 | Web 交互界面（图片/视频/摄像头） |

## 4. 项目结构

```
HelmetDetect/
├── README.md
├── requirements.txt
├── data/              数据集配置与获取说明
├── models/            模型定义、训练与推理
│   ├── train.py       训练脚本
│   ├── predict.py     推理封装
│   └── detect_image.py 命令行检测
├── app/app.py         Streamlit 应用入口
├── outputs/           检测结果
└── docs/              报告与流程图
```

## 5. 环境配置

- Python 3.10（建议；本机演示环境为 Python 3.13 + CPU 版 PyTorch）
- PyTorch（CUDA 12.1 版本，若机器有 NVIDIA GPU；无 GPU 时 CPU 版亦可运行）
- ultralytics >= 8.0、streamlit >= 1.28、opencv-python 等

### 权重与"演示模式"

`models/weights/` 下的权重按以下优先级自动选择：

1. `best.pt` —— 你在自己数据集上训练出的正式安全帽模型（2 类：佩戴/未佩戴）
2. `yolov8n.pt` —— COCO 官方预训练权重，作为**演示回退**

若只有 `yolov8n.pt`，系统进入**演示模式**：界面顶部会醒目标注，
检测框显示 COCO 通用类别（如 `person`），**不会**把"人"误判成"未佩戴安全帽"。
训练出 `best.pt` 后系统自动切换为正式模式，显示佩戴/未佩戴统计与佩戴率。

安装步骤：

```bash
# 1) 安装与 CUDA 匹配的 PyTorch（有 GPU 时）
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# 2) 安装其余依赖
pip install -r requirements.txt
```

若无 GPU，跳过第 1 步，直接执行第 2 步（自动装 CPU 版 torch）。

## 6. 数据集准备

1. 从 Kaggle 或 Roboflow 下载公开安全帽检测数据集（参见 `data/README.md`）。
2. 按 7:2:1 划分训练集/验证集/测试集，转成 YOLO 格式标注。
3. 整理到 `data/helmet_dataset/` 目录下。不要上传未授权或含隐私的数据。

## 7. 运行方法

### 方式一：双击运行（推荐）

- 双击桌面快捷方式「安全帽佩戴检测系统」，或
- 双击项目目录下的 `启动安全帽检测.bat`

启动脚本会自动检查并安装缺失依赖、启动服务并打开浏览器
（http://localhost:8501）。关闭弹出的命令行窗口即可停止服务。

### 方式二：命令行

```bash
# 训练模型（GPU 约几十分钟）
python models/train.py
# 最佳权重自动保存到 models/weights/best.pt

# 启动 Web 应用
streamlit run app/app.py
# 浏览器打开 http://localhost:8501

# 命令行检测单张图片（任意目录均可运行）
python models/detect_image.py --image outputs/bus_test.jpg --conf 0.40

# 命令行批量检测整个目录
python models/detect_image.py --dir outputs/ --out outputs/results
```

## 8. 效果展示

系统已在正式模式下运行（使用预训练安全帽权重 `models/weights/best.pt`，类别 0=佩戴 / 1=未佩戴）。检测结果保存在 `outputs/`：

| 文件 | 说明 |
|---|---|
| `outputs/bus_helmet_detected.jpg` | 官方测试图标注结果：绿框"佩戴安全帽"、红框"未佩戴安全帽"，中文标签清晰 |
| `outputs/verify_annotated.jpg` | 端到端验证标注图（佩戴 1 / 未佩戴 2） |

> 说明：当前 `best.pt` 为第三方开源预训练权重（来源见第 10 节），用于功能演示与答辩展示。
> 如需写入自训实验指标，请按第 6 节准备数据集并在自己的 GPU 环境执行 `python models/train.py`，
> 训练出的新权重会覆盖 `best.pt`，系统自动切换使用。

## 9. 项目成员与分工

| 成员 | 负责内容 |
|---|---|
| 组长 | Overall 统筹、项目报告撰写 |
| 成员 A | 数据集获取、清洗与标注划分 |
| 成员 B | 模型训练与参数调优 |
| 成员 C | Streamlit 界面与应用集成 |
| 成员 D | 测试验证、Demo 视频与 PPT |

（请按小组实际情况修改）

## 10. 参考来源与致谢

- Ultralytics YOLOv8：https://github.com/ultralytics/ultralytics （AGPL-3.0 许可证）
- 公开数据集：Safety Helmet Detection（Kaggle / Roboflow）
- PyTorch：https://pytorch.org/
- 演示用安全帽预训练权重 `best.pt`：https://github.com/Aymen-Falleh/Helmet_detection_app （MIT 许可证）
