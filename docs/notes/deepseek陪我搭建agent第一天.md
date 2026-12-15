# Day 1｜在笔记本上跑通第一个私有化 Agent：从环境到工具调用

> 硬件：i7-13650HX + RTX 4060 8GB + 32GB DDR5 + Windows 11  
> 模型：Qwen 3.5 4B（本地 Ollama）  
> 目标：不依赖云端 API，跑通“模型决策 → 框架执行 → 结果回传”的最小闭环。

## 一、先搞清楚：私有化 Agent 到底是什么

普通聊天机器人只回答；Agent 会**观察、调用工具、根据结果继续决策**。最小闭环需要三样东西：

1. **大脑**：本地模型（Ollama 跑 Qwen 3.5 4B）
2. **手脚**：用 Python 写的工具函数
3. **循环**：模型决定调工具 → 框架执行 → 结果回传 → 模型再输出

关键认知：**模型本身不算数，它只决定“该调用哪个工具”；真正执行计算的是你的 Python 代码。**

## 二、环境踩坑记录

- Python 选 **64-bit**，可以装到非系统盘，安装时务必勾选 **Add python.exe to PATH**。
- 我最终装的是 **Python 3.14.11**。`langchain-ollama` 的 PyPI Classifiers 目前明确标注支持到 3.14。
- 验证环境：

```powershell
python --version
pip --version
pip install langchain langchain-ollama
pip show langchain langchain-ollama
```

看到 `Location` 指向自己的安装目录、版本号正常，就说明依赖就位。

## 三、最小 Agent 代码

```python
from langchain.agents import create_agent
from langchain_ollama import ChatOllama
from langchain_core.tools import tool

@tool
def add(a: int, b: int) -> int:
    """计算两个整数之和。"""
    return a + b

model = ChatOllama(model="qwen3.5:4b")

agent = create_agent(
    model=model,
    tools=[add],
    system_prompt="你是一个数学助手，需要计算时请调用 add 工具。"
)

result = agent.invoke({"messages": [("user", "帮我算一下 37 加 58 等于多少")]})
print(result["messages"][-1].content)
```

跑通后把最后两行换成 `while True` 循环，用 `messages` 列表保存历史，就能连续对话。

## 四、拆开黑箱：一次工具调用到底发生了什么

把 `result["messages"]` 逐条打印，会看到四类消息：

1. `HumanMessage`：你的提问
2. `AIMessage`：内容为空，但带 `tool_calls`，写着要调 `add(37, 58)`
3. `ToolMessage`：内容是 `95`
4. `AIMessage`：最终回复“37 加 58 等于 95”

这就是 Agent 的本质：**模型决策，LangChain 执行，结果回传，模型组织语言。**

## 五、加工具时最容易漏的事

每个工具函数必须有三件套：

```python
@tool
def multiply(a: int, b: int) -> int:
    """计算两个整数的乘积。"""
    return a * b
```

- `@tool` 装饰器必须有，否则 LangChain 不会把它包装成工具对象。
- 文档字符串 `"""..."""` 必须有，模型主要靠这句话判断该不该用这个工具。
- 参数类型标清楚，模型才能正确抽取参数。


## 六、今天踩到的两个真实问题


**1. 只输入 `3 0`，它默认调了加法**  
因为没说明运算意图，系统提示词又写“需要计算时调用工具”，4B 模型拿不准时偏向选第一个工具。解决：在 `system_prompt` 里明确“未说明运算方式时必须反问，禁止猜测”。

**2. 输入 `3 chuyi 0` 不识别**  
模型把拼音当成了英文/无意义字母，没映射到“除以”。对小模型来说，靠提示词教拼音不稳定；更稳的是在 `input()` 后做一层字典替换，把拼音预处理成中文再送给模型。

## 七、一个安全提醒

`divide` 里如果直接 `raise ValueError`，可能导致 Agent 循环中断。Agent 场景更稳的做法是返回一句友好文本，让模型拿到结果后自己组织回答；普通函数调用才建议保留异常。

## 八、明天的计划

- 把对话历史落盘到 `memory.json`，实现重启后还能接着聊。
- 测试多工具选择与缺参数反问。
- 再往后：接入本地文档，做 RAG。
