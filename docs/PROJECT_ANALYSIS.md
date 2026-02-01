# Skill-Security-Scanner 项目深度技术分析

本文档对 Skill-Security-Scanner 项目进行深度的技术拆解，详细阐述其扫描机制、技术原理、实现方法、扫描对象、局限性，并提供可视化的技术架构图。

## 1. 扫描机制 (Scan Mechanism)

该项目采用**基于特征码的静态文本分析**机制，其核心流程如下：

1.  **规则加载**：系统启动时，通过 `ConfigLoader` 读取 `config/rules.yaml`，将预定义的安全规则加载到内存中。
2.  **文件遍历**：使用 `SkillParser` 遍历目标目录，根据预设的过滤条件（文件扩展名、排除目录）筛选出待扫描的文件列表。
3.  **逐行匹配**：
    - `SkillAnalyzer` 读取每个文件的内容。
    - 将内容按行分割。
    - 对每一行内容，遍历所有启用的 `SecurityRule`。
    - 使用 Python 的 `re` 模块进行正则表达式匹配（`pattern.search(line)`）。
4.  **结果聚合**：一旦匹配成功，生成 `Finding` 对象，记录文件路径、行号、规则ID、匹配内容和置信度，最终汇总为报告。

## 2. 技术原理 (Technical Principles)

### 2.1 静态分析 (Static Analysis)
项目不执行任何目标代码，仅对源代码文本进行扫描。这保证了扫描过程本身的安全性，避免了恶意代码在扫描阶段触发。

### 2.2 置信度计算 (Confidence Calculation)
系统引入了动态置信度算法，以减少误报：
- **基础分**：默认置信度为 0.7。
- **降分项**：如果匹配行包含注释符号（`#` 或 `//`），置信度减少 0.2（认为是注释代码）。
- **加分项**：如果行中包含高危关键词（如 `password`, `exec`, `token` 等），置信度增加 0.2。
- **范围限制**：最终结果被限制在 0.0 到 1.0 之间。

### 2.3 风险评分模型 (Risk Scoring Model)
风险评分并非简单的计数，而是基于权重的加权计算：
- **权重定义**：CRITICAL=10, HIGH=7, WARNING=4, INFO=1。
- **单项得分**：`Finding` 的权重 × 置信度。
- **总分归一化**：
  - 假设 20 个严重问题为满分基准（200分）。
  - `归一化分数 = (总得分 / 200) * 10`。
  - 最终分数上限为 10.0。

### 2.4 风险等级划分
根据归一化后的分数划分等级：
- **CRITICAL**: 8.0 - 10.0
- **HIGH**: 6.0 - 7.9
- **MEDIUM**: 4.0 - 5.9
- **LOW**: 2.0 - 3.9
- **SAFE**: 0.0 - 1.9

## 3. 方法 (Methods)

### 3.1 规则引擎与工厂模式
- **RulesFactory**：负责解析 YAML 配置并实例化具体的规则对象。
- **SecurityRule (Abstract Base Class)**：定义了统一的 `match` 接口，所有的规则类型（Network, FileOps, Command 等）都继承自此类或使用通用实现。

### 3.2 多路径智能扫描
- 支持用户指定多个路径。
- **默认行为**：始终自动扫描当前目录和 `.claude/skills/`。
- **去重处理**：自动转换绝对路径并去除重复扫描目标。

### 3.3 国际化 (i18n)
- 使用 Python 标准库 `gettext`。
- 资源文件位于 `src/i18n`，支持 `zh_CN` 和 `en_US`。
- 根据环境或参数动态切换语言包。

### 3.4 报告生成策略
采用策略模式生成不同格式的报告：
- **HTMLReporter**：生成包含 Tailwind CSS 的交互式网页报告。
- **ConsoleReporter**：生成带有 ASCII 颜色和图标的终端输出。
- **JSONReporter**：生成机器可读的 JSON 数据，便于集成。

## 4. 扫描对象 (Scan Targets)

### 4.1 目标目录
- 用户指定的任意文件系统路径。
- 默认扫描路径：`.` (当前工作目录) 和 `.claude/skills/`。

### 4.2 目标文件
通过扩展名白名单进行筛选，主要关注代码和配置文件：
- `.py` (Python 脚本)
- `.md` (文档，常包含示例代码)
- `.sh` (Shell 脚本)
- `.yaml`, `.yml` (配置文件)
- `.json` (配置文件)

### 4.3 排除对象
为了提高性能并减少噪音，系统自动排除：
- **目录**: `.git`, `node_modules`, `__pycache__`, `.idea`, `.vscode`, `venv`, `env`。
- **文件**: 大小超过 50MB 的文件。

## 5. 局限性 (Limitations)

1.  **缺乏动态行为分析**：
    - 无法检测运行时生成的恶意行为（例如从网络下载代码并执行，且代码本身未明文包含 URL）。
    - 无法检测逻辑漏洞（例如正常的代码逻辑被巧妙组合用于恶意目的）。

2.  **抗混淆能力有限**：
    - 虽然有 `OBF001` 等规则检测 Base64 等基础混淆，但高级的代码混淆（如复杂的变量重命名、控制流平坦化）极易绕过正则匹配。

3.  **上下文理解缺失**：
    - 无法区分"管理员工具"和"恶意脚本"。例如 `rm -rf /` 在系统维护脚本中可能是合法的，但在第三方 Skill 中则是恶意的。工具只能提示风险，无法判断意图。

4.  **正则表达式的局限**：
    - 可能会产生误报（False Positives），例如字符串常量中包含看似命令的文本。
    - 可能会产生漏报（False Negatives），如果攻击者使用了正则未覆盖的写法变体。

5.  **跨文件分析缺失**：
    - 目前的分析是基于单文件的，无法检测跨文件的调用链或数据流追踪。

## 6. 技术架构图 (Technical Architecture)

```mermaid
graph TD
    subgraph User_Layer [用户交互层]
        CLI[命令行接口 (CLI)]
        Input[参数输入: path, format, lang]
    end

    subgraph Core_Layer [核心业务层]
        ConfigLoader[配置加载器]
        RulesFactory[规则工厂]
        SecurityDetector[安全检测控制器]
        i18n[国际化模块]
    end

    subgraph Engine_Layer [扫描引擎层]
        SkillParser[Skill 解析器]
        SkillAnalyzer[代码分析器]

        subgraph Rules [安全规则库]
            NetworkRule[网络规则]
            FileRule[文件规则]
            CmdRule[命令规则]
            InjRule[注入规则]
            DepRule[依赖规则]
        end
    end

    subgraph Output_Layer [报告生成层]
        ReporterFactory[报告工厂]
        ConsoleRep[终端报告器]
        HTMLRep[HTML报告器]
        JSONRep[JSON报告器]
    end

    %% Data Flow
    CLI -->|初始化| i18n
    CLI -->|加载| ConfigLoader
    ConfigLoader -->|规则配置| RulesFactory
    CLI -->|启动| SecurityDetector
    RulesFactory -->|实例化规则| SecurityDetector

    SecurityDetector -->|调用| SkillParser
    SkillParser -->|遍历文件| FileSystem[(文件系统)]
    SkillParser -->|文件列表| SecurityDetector

    SecurityDetector -->|调用| SkillAnalyzer
    SkillAnalyzer -->|加载| Rules
    SkillAnalyzer -->|逐行分析| FileContent[文件内容]
    Rules -->|正则匹配| FileContent

    SkillAnalyzer -->|Findings| SecurityDetector
    SecurityDetector -->|风险数据| ReporterFactory

    ReporterFactory -->|生成| ConsoleRep
    ReporterFactory -->|生成| HTMLRep
    ReporterFactory -->|生成| JSONRep

    %% Styling
    classDef core fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef engine fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef output fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;

    class ConfigLoader,RulesFactory,SecurityDetector,i18n core;
    class SkillParser,SkillAnalyzer,Rules engine;
    class ReporterFactory,ConsoleRep,HTMLRep,JSONRep output;
```
