# 情感识别对话系统 (ERC - Emotion Recognition in Conversation)

> 基于 MELD 数据集的多模型对话情感识别项目

---

## 📋 项目简介

本项目实现了四种主流的对话情感识别模型，用于在 MELD (Multimodal EmotionLines Dataset) 数据集上进行7类情感分类任务：

| 模型 | 描述 |
|------|------|
| **DialogueRNN** | 基于 RNN 的对话状态跟踪模型 (Majumder et al., 2019) |
| **DialogueGCN** | 基于图卷积网络的对话建模 |
| **COSMIC-Lite** | 轻量级常识增强情感识别模型 |
| **DAG-ERC** | 有向无环图情感识别模型 |

### 情感类别

- `neutral` (中性)
- `surprise` (惊讶)
- `fear` (恐惧)
- `sadness` (悲伤)
- `joy` (快乐)
- `disgust` (厌恶)
- `anger` (愤怒)

---

## 🔧 环境要求

### 系统要求

- **操作系统**: Windows 10/11 (支持 PowerShell)
- **Python**: 3.8+
- **CUDA**: 11.0+ (推荐使用 GPU 训练)

### Python 依赖

```
torch>=2.0.0
transformers>=4.20.0
pandas
numpy
scikit-learn
tqdm
```

### 推荐 Anaconda 环境配置

```powershell
# 创建新环境
conda create -n pytorch2.2.2 python=3.10

# 激活环境
conda activate pytorch2.2.2

# 安装 PyTorch (根据 CUDA 版本选择)
conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch -c nvidia

# 安装其他依赖
pip install transformers pandas scikit-learn tqdm openpyxl
```

---

## 📁 项目结构

```
qinggan/
├── MELD/                          # MELD 数据集目录
│   ├── train_sent_emo.csv         # 训练集
│   ├── dev_sent_emo.csv           # 验证集
│   ├── test_sent_emo.csv          # 测试集
│   └── datasets.yaml              # 数据集配置
│
├── models/                        # 模型定义 + RoBERTa 预训练权重
│   ├── dialogue_rnn.py            # DialogueRNN 模型
│   ├── dialogue_gcn.py            # DialogueGCN 模型
│   ├── cosmic_lite.py             # COSMIC-Lite 模型
│   ├── dag_erc.py                 # DAG-ERC 模型
│   ├── config.json                # RoBERTa 配置文件
│   ├── pytorch_model.bin          # RoBERTa 预训练权重
│   ├── vocab.json                 # RoBERTa 词表
│   └── merges.txt                 # BPE 合并规则
│
├── utils/                         # 工具函数
│   ├── data_loader_erc.py         # 数据加载器
│   └── visualize_erc.py           # 可视化工具
│
├── checkpoints_erc/               # 模型检查点保存目录
│   └── [model_name]_best.pt       # 最佳模型权重
│
├── train_erc.py                   # 主训练脚本
├── run_experiments.ps1            # 批量实验脚本 (PowerShell)
├── generate_excel_results.py      # 生成结果 Excel 表格
└── README.md                      # 本文档
```

---

## 🚀 快速开始

### 1. 准备数据

确保 MELD 数据集已放置在 `MELD/` 目录下，包含以下文件：
- `train_sent_emo.csv`
- `dev_sent_emo.csv`
- `test_sent_emo.csv`

数据格式要求：
| 列名 | 描述 |
|------|------|
| `Dialogue_ID` | 对话ID |
| `Utterance_ID` | 话语ID |
| `Utterance` | 话语文本 |
| `Emotion` | 情感标签 |
| `Speaker` | 说话人 |

### 2. 准备预训练模型

确保 `models/` 目录下包含 RoBERTa-base 预训练模型文件：
- `config.json`
- `pytorch_model.bin`
- `vocab.json`
- `merges.txt`

### 3. 训练单个模型

```powershell
# 激活环境
conda activate pytorch2.2.2

# 训练 DialogueRNN
python train_erc.py --model dialogue_rnn --epochs 10 --data_dir ./MELD

# 训练 DialogueGCN
python train_erc.py --model dialogue_gcn --epochs 10 --data_dir ./MELD

# 训练 COSMIC-Lite
python train_erc.py --model cosmic_lite --epochs 10 --data_dir ./MELD

# 训练 DAG-ERC
python train_erc.py --model dag_erc --epochs 10 --data_dir ./MELD
```

### 4. 批量训练所有模型

使用 PowerShell 脚本一键训练所有模型：

```powershell
# 在项目根目录执行
.\run_experiments.ps1
```

> ⚠️ **注意**: 运行前请修改 `run_experiments.ps1` 中的 `$pythonPath` 变量为你的 Python 解释器路径。

---

## ⚙️ 训练参数说明

| 参数 | 默认值 | 描述 |
|------|--------|------|
| `--model` | (必填) | 模型名称: `dialogue_rnn`, `dialogue_gcn`, `cosmic_lite`, `dag_erc` |
| `--data_dir` | `./data/MELD` | MELD 数据集路径 |
| `--roberta_path` | `./models` | RoBERTa 预训练模型路径 |
| `--epochs` | `5` | 训练轮数 |
| `--batch_size` | `4` | 批大小 (对话级别) |
| `--lr` | `1e-5` | 学习率 |
| `--save_dir` | `./checkpoints_erc` | 模型保存目录 |

---

## 📊 生成结果报告

训练完成后，可以使用以下脚本生成 Excel 格式的结果汇总表：

```powershell
python generate_excel_results.py
```

输出文件：`erc_results.xlsx`

---

## 💻 硬件建议

| 配置 | 最低要求 | 推荐配置 |
|------|----------|----------|
| GPU | GTX 1080 (8GB) | RTX 3090 (24GB) |
| RAM | 16GB | 32GB+ |
| 存储 | 10GB | 20GB+ |

> 💡 **提示**: 如果显存不足，可以尝试减小 `batch_size` 或使用梯度累积。

---

## 🔍 常见问题

### Q: 出现 CUDA out of memory 错误

A: 尝试减小 batch_size：
```powershell
python train_erc.py --model dialogue_rnn --batch_size 2
```

### Q: RoBERTa 模型加载失败

A: 确保 `models/` 目录下包含完整的预训练模型文件：
```
models/
├── config.json
├── pytorch_model.bin
├── vocab.json
└── merges.txt
```

### Q: 数据加载失败

A: 检查 CSV 文件编码是否为 UTF-8，以及列名是否正确。

---

## 📝 许可证

本项目仅供学术研究使用。

---

## 📧 联系方式

如有问题，请提交 Issue 或联系项目负责人。
