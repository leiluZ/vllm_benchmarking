# vLLM Benchmarking

> LLM 推理引擎性能基准测试工具 — vLLM vs Ollama 对比压测

---

## 概述

一个独立的、可复用的 LLM 推理引擎 Benchmark 工具，支持：

- **多引擎适配**: vLLM (OpenAI-compatible API) 和 Ollama 双引擎，通过 `BaseAdapter` 抽象统一接口
- **异步并发压测**: asyncio + aiohttp 实现高并发流式请求，精确采集 TTFT/TPOT/E2E 延迟指标
- **多维度指标**: TTFT、TPOT、E2E Latency、Throughput、GPU VRAM 峰值
- **可视化报告**: P50/P95/P99 延迟百分位图、CDF 累积分布曲线、吞吐趋势图、Prompt 长度影响分析
- **引擎对比**: vLLM vs Ollama 一键对比模式，自动生成对比表格与柱状图
- **配置文件驱动**: 支持 YAML config 管理引擎 URL、模型名、并发数等参数

---

## 快速开始

### 安装

```bash
pip install -r requirements.txt
```

依赖：`aiohttp` `numpy` `pandas` `matplotlib` `pyyaml`

### 单引擎压测

```bash
# vLLM
python -m benchmark.main --engine vllm --url http://localhost:8000 \
    --total-requests 100 --concurrency 10

# Ollama
python -m benchmark.main --engine ollama --url http://localhost:11434 \
    --total-requests 100 --concurrency 10

# 指定模型
python -m benchmark.main --engine vllm --url http://localhost:8000 \
    --model Qwen2.5-7B-Instruct

# 指定 Prompt 长度
python -m benchmark.main --engine vllm --prompt-length medium
```

### vLLM vs Ollama 对比模式

```bash
python -m benchmark.main --compare \
    --vllm-url http://localhost:8000 \
    --ollama-url http://localhost:11434 \
    --total-requests 100 --concurrency 10
```

### 可视化

```bash
# 单引擎
python -m benchmark.visualization \
    --csv benchmark_results/vllm_results.csv \
    --names vllm

# 多引擎对比
python -m benchmark.visualization \
    --csv benchmark_results/vllm_results.csv benchmark_results/ollama_results.csv \
    --names vllm ollama
```

### 使用配置文件

```bash
# config.yaml
engine: vllm
base_url: http://localhost:8000
total_requests: 200
concurrency: 20
prompt_length: all

python -m benchmark.main --config config.yaml
```

---

## 核心指标

| 指标 | 全称 | 说明 |
|------|------|------|
| **TTFT** | Time To First Token | 从发送请求到收到第一个 token 的时间 |
| **TPOT** | Time Per Output Token | 每个输出 token 的平均生成时间（不含首 token） |
| **E2E Latency** | End-to-End Latency | 完整请求总延迟 = TTFT + 生成阶段 |
| **Throughput** | tokens/s | 每秒生成 token 数 |
| **VRAM Peak** | GPU 显存峰值 | 压测期间的 GPU 显存最大占用 |

---

## 架构

```
benchmark/
├── __init__.py
├── main.py          # CLI 入口 + 编排逻辑
├── adapters.py      # vLLM / Ollama 适配器（BaseAdapter 抽象）
├── metrics.py       # 指标计算引擎（BenchmarkMetrics / MetricsCalculator）
├── prompts.py       # Prompt 数据集（短/中/长三种长度）
└── visualization.py # 可视化图（百分位/CDF/吞吐/对比）

tests/
├── __init__.py
├── conftest.py          # 共享 fixtures
├── test_adapters.py     # 适配器测试
├── test_main.py         # 编排逻辑测试
├── test_metrics.py      # 指标计算测试
├── test_prompts.py      # Prompt 数据集测试
└── test_visualization.py # 可视化测试
```

---

## 运行测试

```bash
pip install pytest pytest-asyncio
python -m pytest tests/ -v
```

---

## API 适配器

通过 `get_adapter()` 工厂函数统一创建引擎适配器：

```python
from benchmark.adapters import get_adapter

# vLLM 适配器
adapter = get_adapter("vllm", base_url="http://localhost:8000", model="Qwen2.5-7B-Instruct")

# Ollama 适配器
adapter = get_adapter("ollama", base_url="http://localhost:11434", model="qwen2.5:7b")
```

### 扩展新引擎

继承 `BaseAdapter` 并实现 `generate()` 和 `get_gpu_memory()` 方法：

```python
from benchmark.adapters import BaseAdapter, InferenceResult

class MyEngineAdapter(BaseAdapter):
    async def generate(self, prompt, request_id, max_tokens=512) -> InferenceResult:
        ...

    async def get_gpu_memory(self) -> Optional[float]:
        ...
```

---

## CLI 参数

### benchmark.main

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--config` | - | YAML 配置文件路径 |
| `--engine` | - | 推理引擎（vllm/ollama） |
| `--url` | - | 引擎 API 地址 |
| `--model` | - | 模型名称 |
| `--prompt-length` | all | Prompt 长度（short/medium/long/all） |
| `--total-requests` | 100 | 总请求数 |
| `--concurrency` | 10 | 并发数 |
| `--max-tokens` | 512 | 最大生成 token 数 |
| `--timeout` | 300 | 请求超时（秒） |
| `--max-retries` | 3 | 最大重试次数 |
| `--output` | ./benchmark_results | 结果输出目录 |
| `--compare` | - | 开启对比模式 |
| `--vllm-url` | http://localhost:8000 | vLLM 地址 |
| `--ollama-url` | http://localhost:11434 | Ollama 地址 |

### benchmark.visualization

| 参数 | 说明 |
|------|------|
| `--csv` | CSV 结果文件路径（支持多个） |
| `--names` | 各 CSV 对应的引擎名称 |
| `--output` | 输出目录 |
| `--show` | 交互式显示图表 |

---

## 输出示例

```
============================================================
BENCHMARK RESULTS - VLLM
============================================================

Request Statistics:
  Total:     100
  Success:   100 (100.0%)
  Failed:    0

TTFT (Time To First Token) [seconds]:
  Mean:  0.1234
  P50:   0.1100
  P95:   0.1890
  P99:   0.2450
  Min:   0.0820
  Max:   0.3100

TPOT (Time Per Output Token) [seconds]:
  Mean:  0.0152
  P50:   0.0148
  P95:   0.0190
  P99:   0.0210

End-to-End Latency [seconds]:
  Mean:  7.9012
  P50:   7.6800
  P95:   9.7200
  P99:   10.5400

Throughput [tokens/second]:
  Mean:  64.80
  P50:   67.57
  P95:   52.63
  P99:   48.54

Token Statistics:
  Total Tokens:           51200
  Avg Tokens/Request:     512.0

Peak GPU VRAM: 8192.00 MB
```

---

## 许可证

MIT
