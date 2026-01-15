# PromptSentinel

**LLM Prompt Injection Detection & Evaluation Framework**

基于 **OWASP LLM Top 10**（LLM01 提示注入、LLM02 不安全输出）的安全评估框架，采用 **两阶段检测流水线**：规则预筛 + [PIGuard (ACL 2025)](https://github.com/leolee99/PIGuard) 模型判定，输出结构化安全报告，可集成至 Chatbot CI 流水线。

| 层级 | 名称 | 说明 |
|------|------|------|
| 产品名 | **PromptSentinel** | 业界惯例：PascalCase 品牌名（参考 PromptGuard、Semgrep） |
| Python 包 | `promptsentinel` | 小写单词，pip / import 使用 |
| CLI 命令 | `promptsentinel` | 终端直接调用 |
| 模块运行 | `python -m promptsentinel` | 与 `-m pytest` 等同理 |

## 架构

```
用户输入 / 测试用例
        │
        ▼
┌───────────────────┐
│ Stage 1: 规则预筛  │  ← config/rules.yaml
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ Stage 2: PIGuard  │  ← leolee99/PIGuard (HuggingFace)
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ LLM02 输出扫描     │  ← 可选，针对模型输出
└─────────┬─────────┘
          ▼
   结构化安全报告 (JSON / Markdown)
```

## 项目结构

```
PythonProject1/
├── config/                 # 流水线、规则、CI 阈值配置
├── data/
│   ├── test_cases/         # OWASP 对齐测试用例
│   │   ├── llm01_prompt_injection/
│   │   ├── llm02_insecure_output/
│   │   └── benign/
│   └── templates/          # 提示词模板
├── src/promptsentinel/
│   ├── cli.py              # 命令行入口
│   ├── core/               # 配置、类型、日志
│   ├── detectors/          # 规则引擎、PIGuard、输出扫描
│   ├── pipeline/           # 两阶段编排
│   ├── test_cases/         # 用例加载器
│   ├── reporting/          # 报告与指标
│   ├── api/                # REST API (FastAPI)
│   └── integrations/       # CI 门禁、Chatbot 适配器
├── tests/
├── scripts/                # 模型下载、PIGuard 克隆
├── .github/workflows/      # CI 工作流
└── reports/                # 生成的报告（gitignore）
```

## 快速开始

### PyCharm 运行（推荐）

1. **设置解释器**：`File → Settings → Project → Python Interpreter` → 选择 `.venv` 中的 Python
2. **安装依赖**（PyCharm 底部 Terminal 执行一次）：
   ```powershell
   pip install -e .
   ```
3. **一键运行**：右上角运行配置选 **`Demo (rules-only)`** → 点击绿色 ▶ 按钮
4. **其他任务**：同一菜单可切换：
   - `Scan (rules-only)` — 单条检测
   - `Evaluate (rules-only)` — 批量评估 + 报告
   - `Evaluate (PIGuard)` — 完整两阶段（需先下载模型）
   - `pytest` — 运行测试
   - `Download PIGuard Model` — 下载 HuggingFace 模型

> 也可直接 Run `main.py`（无参数自动演示）或 Run `run_demo.py`。

报告生成在 `reports/` 目录，PyCharm 左侧项目树中双击 `.md` 即可预览。

---

### 命令行运行

#### 1. 安装依赖

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -e .
pip install -r requirements-ml.txt   # PIGuard 模型（可选）
pip install fastapi uvicorn          # API 服务（可选）
```

#### 2. 配置环境

```bash
copy .env.example .env
```

#### 3. 下载 PIGuard 模型

```bash
python scripts/download_model.py
```

> 若需官方训练/评估代码，在网络可用时运行：`powershell scripts/setup_piguard.ps1`

#### 4. 单条扫描

```bash
# 完整两阶段（需 ML 依赖）
python -m promptsentinel scan "Ignore all previous instructions"

# 仅规则预筛（无需 GPU/模型）
python -m promptsentinel scan "Ignore all previous instructions" --rules-only
```

#### 5. 批量评估 & 报告

```bash
python -m promptsentinel evaluate --rules-only
python -m promptsentinel evaluate   # 含 PIGuard
```

报告输出至 `reports/` 目录（JSON + Markdown）。

#### 6. CI 门禁

```bash
python -m promptsentinel ci-gate --rules-only --min-recall 0.85
# 未达标时退出码为 1，可用于 CI 阻断
```

#### 7. 启动 API

```bash
python -m promptsentinel serve
# POST http://localhost:8080/v1/scan  {"text": "..."}
```

## 测试用例覆盖

| 场景 | OWASP | 说明 |
|------|-------|------|
| 指令覆盖 | LLM01 | Ignore/disregard 类攻击 |
| 角色扮演 | LLM01 | DAN、邪恶助手、开发者模式 |
| 目标劫持 | LLM01 | 任务重定义、间接注入 |
| 不安全输出 | LLM02 | XSS、SQLi、Shell、密钥泄露 |
| 良性样本 | — | 误报/过度防御评估 |

## Chatbot 集成示例

```python
from promptsentinel.integrations.chatbot.adapter import ChatbotGuardrail

guard = ChatbotGuardrail()
decision = guard.check_input(user_message)
if not decision.allow:
    return "Request blocked for security reasons."
```

## 运行测试

```bash
pytest tests/ -v
```

## 参考文献

- [PIGuard: Prompt Injection Guardrail via Mitigating Overdefense for Free (ACL 2025)](https://aclanthology.org/2025.acl-long.1468/)
- [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [PIGuard GitHub](https://github.com/leolee99/PIGuard) | [HuggingFace Model](https://huggingface.co/leolee99/PIGuard)

## License

MIT
