+++
date = '2026-05-08T10:18:18+08:00'
draft = false
title = '【学习记录】XXX课程/主题 - DayX'
description = '简短描述今天的学习内容（建议50字以内）'
tags = ['学习记录', 'XXX领域', '每日复盘']
categories = ['学习成长']
+++

## 📅 基本信息

- **学习主题**： 
- **学习时长**： 1小时30分钟
- **学习日期**： 2026-05-08
- **学习资源**： 霍格沃兹学习系统-python测试开发进阶


## 📝 核心内容记录

### 1. openai chatgpt 大语言模型调用方式
（用 bullet 或 numbered list 整理） 
#### 1.1 命令行使用
```bash
pip install openai

openai api chat.completions.create -m gpt-4o-mini  -g user 一加一等于几

1+1=2
```
#### 1.2 通过 Python Library 使用（官方 SDK）
```bash 
from openai import OpenAI

client = OpenAI()   # 默认读取环境变量 OPENAI_API_KEY

chat_completion = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello world"}]
)
```
#### 1.3 通过langchain等框架使用
```bash 
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="gpt-4o",
    # api_key="...",
    # base_url="...",
)

messages = [
    ("system", "You are a helpful assistant that translates English to French."),
    ("human", "I love programming."),
]

ai_msg = llm.invoke(messages)
```
### 2. ChatGPT / OpenAI 模型微调（Fine-tuning）
#### 2.1 什么是微调？
  微调是通过训练超出提示范围的更多示例来改进小样本学习，让模型在大量任务上取得更好的结果。
一旦模型经过微调，后续使用时不需要再提供那么多示例，从而节省成本并降低延迟。

#### 2.2 微调之前的建议
微调 OpenAI 模型需要投入较多时间和精力，建议优先尝试以下方法：

- 提示工程（Prompt Engineering）
- 提示链（Prompt Chaining）
- 函数调用（Function / Tool Calling）


### 3. 微调数据示例
#### 3.1 简单文本生成微调案例
```bash
{"messages": [
  {"role": "system", "content": "Marv 是一个既真实又讽刺的聊天机器人。"},
  {"role": "user", "content": "大写的是什么法国？"},
  {"role": "assistant", "content": "巴黎，好像每个人都不知道这一点。"}
]}
```

#### 3.2 工具调用（Tool Calling）微调案例
```bash 
{
  "messages": [
    {
      "role": "user",
      "content": "What is the weather in San Francisco?"
    },
    {
      "role": "assistant",
      "tool_calls": [
        {
          "id": "call_id",
          "type": "function",
          "function": {
            "name": "get_current_weather",
            "arguments": "{\"location\": \"San Francisco, USA\", \"format\": \"celsius\"}"
          }
        }
      ]
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_current_weather",
        "description": "Get the current weather",
        "parameters": {
          "type": "object",
          "properties": {
            "location": { "type": "string", "description": "The city and country, eg. San Francisco, USA" },
            "format": { "type": "string", "enum": ["celsius", "fahrenheit"] }
          },
          "required": ["location", "format"]
        }
      }
    }
  ]
}
```




## 💡 今日心得与复盘

- **最有收获的一点**：
- **难点/困惑**：
- **与之前知识的关联**：
- **可以立刻应用的地方**：

## ✅ 行动计划（下次要做的事）

- [ ] 
- [ ] 
- [ ] 

## 📌 待跟进问题
（记录疑问，方便后续解决）

1. 
2. 

---

**完成度**： ██████████ 100%

---

### 使用方法：

1. 复制以上内容，保存为新文件，例如：
   - `学习记录-测试开发课程-Day1.md`

2. 修改 frontmatter 中的 `title`、`description`、`tags` 等。

3. 根据实际情况填写各部分内容。

---

**小建议**（帮助你养成习惯）：

- **每天固定时间**写学习记录（推荐晚上复盘时写）
- 前期可以只写「核心内容记录 + 今日心得」两部分，养成习惯后再逐步完善
- 每周做一次周总结（可以再做一个 `周学习复盘` 模板）

---

需要我帮你**调整模板**吗？比如：

- 简化版（适合每天快速记录）
- 加强版（增加费曼学习法、间隔重复等）
- 针对某个具体领域（如编程、英语、AI等）的专用模板

或者直接告诉我你今天要记录的**学习主题**，我立刻帮你生成一篇完整的示范文件。