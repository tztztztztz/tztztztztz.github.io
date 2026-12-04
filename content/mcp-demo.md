---
title: "理解MCP协议"
date: 2026-12-4
description: ""
tags: [Agent]
---

有时候，我会希望让自己写的一个已经被verified的工具，来给现有agent调用。那么agent要怎么知道该工具有什么功能，参数是什么，要如何使用等信息呢？MCP(Model Context Protocol)就是定义好了这个通信的规则

> 所有用到的代码已经放到 [github](https://github.com/tztztztztz/code_examples/tree/main/mcp-demo-python)

## 信息的格式

信息是用JSON的方式来传递的, 或者是能够被成功解析为JSON的字符串, 例如

```json
{
    "jsonrpc": "2.0",
    "id": 3, 
    "method": "tools/call", 
    "params": {
        "name": "add", 
        "arguments": {"a": 17, "b": 25}
        }
}
```

当然, 具体这个json里面的字段还是内容，又要进一步查看MCP协议规范了。不过，首先知道传的body text一定是一个json就行

## 传输的方式

前面说的是信息的内容，当然还需要一种方式把信息传过去, MCP允许两种方式

- stdin and stdout
- http

先说最简单的http模式, 你可以搭建一个http服务器，然后让agent客户端通过http协议来传输该json字符串

stdio的方式则是需要客户端用子进程的方式开启一个"server"实例，然后通过管道的方式来进行通信

具体信息可以看官网 [Transport](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)

## 传输的阶段

在MCP中，客户端和服务器的通信并不是一次性，而是多轮的。比如第一次可能先问一下服务器支持的版本啊，有没有tool包含等，后面才是正常调用tool

这个多轮调用的顺序和规则，就会叫做[lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)


## 具体的例子

假设我自己定义了一个加法服务`a + b`放到`server.py`中, 我希望能够让我的codex用tool的方式来使用, 在这个例子中，我假设是通过stdio来使用的


### 服务端

首先当然是实现一个加法函数

```python
def add(a, b):
    return a + b
```

然后我需要给这个服务器写很多繁杂的代码来让他成为一个mcp服务器

```python
def main():
    waiting_for_notification = False
    ready = False
    for line in sys.stdin.buffer:
        def respond(**payload):
            reply = json.dumps({"jsonrpc": "2.0", "id": request_id, **payload})
            sys.stdout.buffer.write(reply.encode("utf-8") + b"\n")
            sys.stdout.buffer.flush()

        def error(code, message):
            respond(error={"code": code, "message": message})

        request_id = None
        try:
            request = json.loads(line.decode("utf-8"))
        except (UnicodeError, json.JSONDecodeError):
            error(-32700, "Parse error")
            continue
    # ...
```
可以看到有很多解析输入的部分，因为客户端后续会发送json字符串过来，你需要判断来是否服务mcp lifecycle的标准


### 客户端

在写完服务端之后, 还需要写一个客户端`client.py`来进行测试。

主要部分是开启子进程来进行通信

```python
SERVER = Path(__file__).with_name("server.py")

with subprocess.Popen(
        [sys.executable, str(SERVER)], stdin=subprocess.PIPE,
        stdout=subprocess.PIPE, text=True, encoding="utf-8",
    ) as process:
    # ...
```

### 通信过程

下面一个符合MCP通信的具体过程, 使用stdio来作为例子

### 1 启动服务进程

在终端运行 `python3 client.py`。注意这里不需要你自己运行`server.py`。因为客户端通过 `subprocess.Popen` 启动 `server.py`

下面的 `C → S` 和 `S → C` 是客户端加的方向标签。

### 2 协商版本和能力

客户端用 `id: 1` 发出 `initialize`，告知自己支持的协议版本、自身能力和身份。服务端用同一个 ID 回复，接受 `2025-11-25`，并通过 `capabilities.tools` 宣告支持工具。此时客户端知道可以发现工具。

```text
C → S {"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {"protocolVersion": "2025-11-25", "capabilities": {}, "clientInfo": {"name": "python-demo-client", "version": "0.1.0"}}}
S → C {"jsonrpc": "2.0", "id": 1, "result": {"protocolVersion": "2025-11-25", "capabilities": {"tools": {}}, "serverInfo": {"name": "python-demo", "version": "0.1.0"}}}
```

### 3.3 确认初始化完成

客户端接受协商结果后，发送 `notifications/initialized`。服务端读到后把会话标为就绪。这条消息没有 `id`，客户端发送后直接进入下一步，服务端也不会回复。

```text
C → S {"jsonrpc": "2.0", "method": "notifications/initialized"}
```

### 3.4 发现工具和参数

客户端用 `id: 2` 请求工具列表。服务端在 `result.tools` 中交回 `add` 的名称、描述和输入 Schema。客户端从这里得知调用时应传入 `a` 和 `b`，两者都是整数，且不接受额外字段。

```text
C → S {"jsonrpc": "2.0", "id": 2, "method": "tools/list"}
S → C {"jsonrpc": "2.0", "id": 2, "result": {"tools": [{"name": "add", "description": "Add two integers and return their sum.", "inputSchema": {"type": "object", "properties": {"a": {"type": "integer"}, "b": {"type": "integer"}}, "required": ["a", "b"], "additionalProperties": false}}]}}
```

### 3.5 调用工具并读取结果

客户端用 `id: 3` 发出 `tools/call`，把工具名放在 `params.name`，把实参放在 `params.arguments`。服务端校验参数、执行 `add(17, 25)`，再把结果包装为一个文本内容项。客户端检查响应 ID，读取 `result.content[0].text`，得到字符串 `42`。

```text
C → S {"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "add", "arguments": {"a": 17, "b": 25}}}
S → C {"jsonrpc": "2.0", "id": 3, "result": {"content": [{"type": "text", "text": "42"}], "isError": false}}
```


### 如果是HTTP呢

首先肯定server和client都是编写代码以支持http协议。

同时应该server要单独启动，作为一个稳定的服务

然后client通过http协议来传输符合mcp协议的json字符串


## 如何让codex使用


### Codex注册

可以在server所在的目录，使用命令行，通过如下代码注册

```python
codex mcp add python_demo -- "$(python3 -c 'import sys; print(sys.executable)')" "$PWD/server.py"
```

说明增加一个叫做`python_demo`的远程服务, 他的开启进程的方式是
```python
python server.py
```

### Codex 调用

你可以直接对codex说

> 请调用 MCP 服务 python_demo 的 add 工具，传入 a=17、b=25，并报告工具返回的结果。 

### 删除

```
codex mcp remove python_demo
```
