# AI-PoisonGuard

面向大语言模型微调供应链的投毒检测与防御平台

## 快速开始

### 本地运行
```batch
install.bat   # 首次运行
start.bat     # 启动平台
```

访问 http://localhost:8000

### Docker 运行
```bash
docker build -t aipoison-guard .
docker run -p 8000:8000 aipoison-guard
```

### GitHub Codespaces
在仓库页面点击 Code -> Codespaces -> Create codespace

## 目录结构

```
├── backend/           # FastAPI 后端 (M1-M8 模块)
├── frontend/          # Vue 3 前端
├── tests/             # 全部评估脚本
├── results/           # 测试结果 (JSON)
├── data/              # 测试数据 + LoRA benchmark
│   ├── lora_benchmark/  # 30 clean + 30 poisoned LoRA
│   ├── datasets/        # 标注测试数据集
│   └── sst2_*.parquet   # SST-2 真实数据
├── images/            # 报告插图 (11 张)
├── AI-PoisonGuard作品设计报告.md
├── Dockerfile
├── install.bat
└── start.bat
```

## 运行测试

```bash
cd tests
python comprehensive_eval.py    # 完整评估 (M1+M2+清洗+去毒)
python sst2_eval.py             # SST-2 情感分类评估
python measure_asr.py           # ASR 精确测量
```

## 核心指标

| 实验 | 结果 |
|------|------|
| M1 权重检测 (60 适配器) | F1=98.3% |
| M2 BAIT 行为检测 | BadNet 检出 (0.706) |
| SST-2 触发效应 | 准确率 61.5% -> 50.0% |
| 数据清洗 (200 样本) | F1=71.3% |
