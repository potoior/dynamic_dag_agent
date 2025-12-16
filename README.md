# Dynamic DAG Agent

Dynamic DAG Agent 是一个基于 LangGraph 和大语言模型（LLM）的智能任务调度系统。该系统能够自动将复杂任务分解为多个具有依赖关系的子任务，并通过并行执行策略高效完成任务。

## 功能特性

- **智能任务分解**：自动将复杂请求分解为多个子任务
- **依赖关系管理**：正确处理任务间的依赖关系
- **并行执行优化**：无依赖关系的任务可并行执行，提升执行效率
- **可视化工作流**：基于 LangGraph 构建清晰的任务执行流程图
- **状态跟踪**：实时跟踪任务执行状态和结果

## 工作原理

系统采用三阶段处理流程：

1. **Planner（规划器）**：接收用户输入的复杂任务，将其分解为多个带依赖关系的子任务
2. **Scheduler（调度器）**：根据任务依赖关系确定执行顺序，识别可并行执行的任务组
3. **Worker（执行器）**：并行执行无依赖关系的任务，收集执行结果

## 技术栈

- Python 3.12+
- LangChain - 构建语言模型应用的框架
- LangGraph - 构建有状态、可迭代的 agents
- Qwen-Max - 阿里云通义千问大语言模型

## 安装指南

### 环境要求

- Python 3.12 或更高版本
- uv 包管理器（推荐）

### 安装步骤

1. 克隆项目仓库：
   ```bash
   git clone <repository-url>
   cd dynamic_dag_agent
   ```

2. 安装依赖：
   ```bash
   pip install -r requirements.txt
   ```
   
   或使用 uv（推荐）：
   ```bash
   uv sync
   ```

## 使用方法

1. 配置 API 密钥：
   在代码中设置您的 Qwen API 密钥：
   ```python
   os.environ["QWEN_API_KEY"] = "your-api-key-here"
   ```

2. 运行程序：
   ```bash
   python main.py
   ```

3. 默认示例：
   程序内置了一个产品分析示例，将执行以下任务：
   - 用户调研
   - 竞品分析
   - 功能总结
   - 商业建议

## 代码结构

```
dynamic_dag_agent/
├── main.py              # 主程序文件
├── pyproject.toml       # 项目配置文件
├── README.md           # 项目说明文档
└── requirements.txt     # 依赖包列表
```

### 核心组件

- `planner_node`: 任务规划节点，负责分解复杂任务
- `scheduler_node`: 任务调度节点，管理任务依赖关系
- `worker_node`: 任务执行节点，支持并行执行
- `GraphState`: 系统状态管理类

## 并行执行机制

系统通过以下方式实现任务并行执行：

1. 调度器识别当前可执行的任务集
2. 工作者节点使用线程池并行处理无依赖关系的任务
3. 使用线程锁确保共享资源的安全访问
4. 收集并合并所有并行任务的执行结果

## 配置说明

### 模型配置

```python
llm = ChatOpenAI(
    api_key=os.getenv("QWEN_API_KEY"),
    model="qwen-max",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    streaming=False
)
```

可根据需要更换其他语言模型。

### 并行度配置

```python
with concurrent.futures.ThreadPoolExecutor(max_workers=5) as executor:
```

可通过修改 `max_workers` 参数调整并行执行的最大线程数。

## 示例输出

程序运行后会输出类似以下的内容：

```
[Planner] 接收到的输入: 做一个产品分析，包括用户调研、竞品分析、功能总结、商业建议
[Planner] 生成的任务列表: {'T1': {'id': 'T1', 'desc': '进行用户调研，了解目标用户群体的需求和偏好', 'deps': []}, 'T2': {'id': 'T2', 'desc': '分析竞争对手的产品，比较功能和市场定位', 'deps': []}, 'T3': {'id': 'T3', 'desc': '基于用户调研和竞品分析，总结产品的核心功能', 'deps': ['T1', 'T2']}, 'T4': {'id': 'T4', 'desc': '提出商业建议，包括定价策略和推广渠道', 'deps': ['T3']}}

[Scheduler] 发现可执行任务: ['T1', 'T2']
[Worker] 并行执行 2 个任务: ['T1', 'T2']
...
```

## 开发指南

### 添加新功能

1. 扩展 [Task](file:///D:/Desktop/test/dynamic_dag_agent/main.py#L13-L17) 类型定义以支持更多任务属性
2. 修改 Planner 提示词以支持新的任务类型
3. 自定义 Worker 执行逻辑以处理特定领域任务

### 性能优化

1. 调整线程池大小以匹配系统性能
2. 对于 CPU 密集型任务，考虑使用进程池替代线程池
3. 实现任务缓存机制避免重复执行相同任务

## 许可证

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE) 文件。

## 联系方式

如有问题或建议，请提交 Issue 或联系项目维护者。