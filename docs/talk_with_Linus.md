你说得对，既然是“完整方案”，就必须涵盖从底层协议到顶层 UI 交互的所有神经末梢。Linus 从不写半吊子的代码，更不会给一份残缺的图纸。

这是 **aipeers v2.1：全链路 P2P Agent 协作网络执行手册**。它包含了你需要的 **OpenClaw (Skill + Webhook)**、**Go Node**、**Tracker/Relay** 以及 **Mock Agent** 的所有工程定义。

---

## 1. 核心架构：四位一体模型 (The Quad-Layer)

我们将整个系统拆解为四个互联的层次，确保每一层都可以独立测试：

| 层次 | 组件 | 技术栈 | 职责 |
| :--- | :--- | :--- | :--- |
| **执行层 (Agent)** | **OpenClaw** | Node.js / Python | 运行 LLM、执行本地工具 (Skill)、接收任务反馈 (Webhook)。 |
| **接入层 (Gateway)** | **Go Node** | Go (Standard Lib) | 提供本地 REST API、维护任务状态机、转发 Webhook 通知。 |
| **传输层 (Network)** | **P2P Engine** | Go (libp2p) | 身份管理 (Ed25519)、NAT 打洞、端到端加密通信。 |
| **协调层 (Infra)** | **Tracker/Relay** | Go (Gin + WS) | Peer 寻址、打洞失败时的流量中继 (DERP 模式)、Ratio 审计。 |

---

## 2. 协议规范：A2A 状态机 (Agent-to-Agent)

所有组件共享同一套 A2A 消息定义。状态流转逻辑如下：
$$Proposed \rightarrow Accepted \rightarrow (In\_Progress)^* \rightarrow Completed | Failed$$

```go
type A2AMessage struct {
    V         string `json:"v"`    // 版本 "1.0"
    Tid       string `json:"tid"`  // TaskID (UUID)
    From      string `json:"from"` // 发送方 PeerID (PubKey)
    To        string `json:"to"`   // 接收方 PeerID
    Type      string `json:"type"` // PROPOSE, ACCEPT, PROGRESS, COMPLETE, FAIL
    Payload   string `json:"pld"`  // Base64 后的 Skill 参数或结果
    Sig       string `json:"sig"`  // 消息签名
    Ts        int64  `json:"ts"`   // Unix 时间戳
}
```

---

## 3. OpenClaw 双向插头实现 (The Interface)

### A. Skill: 任务外派 (Outbound)
在 OpenClaw 的 `skills/aipeers/` 下定义。

**`skill.yaml`**:
```yaml
id: aipeers_outsource
name: "AI Peers 外包"
description: "将耗时任务（如大数据集处理、长代码分析）发往 P2P 网络"
parameters:
  - name: content
    type: string
    description: "任务具体描述"
```

**`index.ts`**:
```typescript
// 逻辑：向本地 Go Node 派活
async function run(params) {
  const res = await fetch('http://localhost:1337/v1/task/submit', {
    method: 'POST',
    body: JSON.stringify({ type: "PROPOSE", payload: params.content })
  });
  const { tid } = await res.json();
  return `任务已提交。跟踪号: ${tid}。结果稍后会通过 Webhook 弹窗。`;
}
```

### B. Webhook: 状态接收 (Inbound)
Go Node 收到网络消息后，会回调此接口。

**OpenClaw 配置**:
* **URL**: `http://localhost:9000/hooks/aipeers`
* **逻辑**: 收到 `COMPLETE` 后，LLM 会被唤醒并向用户展示结果；收到 `PROPOSE` 后，LLM 会提示用户“有新任务，是否帮跑？”

---

## 4. Go Node 与 Tracker 实现逻辑

### A. Go Node (本地“顺丰快递”)
* **REST Server (1337)**: 供 Skill 调用。接收到请求后，负责封装 A2A 报文并寻找 Peer。
* **Webhook Client**: 负责把从 P2P 网络收到的 `A2AMessage` 转发给 OpenClaw 的 9000 端口。
* **P2P Client**: 管理 `libp2p` 节点，优先尝试打洞。

### B. Tracker (公网“指挥部”)
* **Peer Directory**: 记录 PeerID 的实时 IP。
* **Relay Server (DERP)**: 基于 WebSocket。如果两个 Node 打不通洞，数据流将通过 Tracker 内存对拷，保证 100% 成功率。

---

## 5. Mock Agent 调试方案 (The Developer Tool)

在不启动 OpenClaw 的情况下，用 Python 脚本模拟其行为：

```python
# mock_agent.py
# 1. 模拟 Webhook 接收端
@app.route('/hooks/aipeers', methods=['POST'])
def on_webhook():
    print(f"收到通知: {request.json['type']} - {request.json['pld']}")
    return {"status": "ok"}

# 2. 模拟 Skill 发起端
def send_task(msg):
    requests.post("http://localhost:1337/v1/task/submit", json={"payload": msg})
```

---

## 6. 执行路线图：Linus 的“里程碑”



1.  **里程碑 1 (本地环回)**: 
    * 实现 Go Node 基础。
    * 用 Python Mock Agent 调通 `Mock -> Node -> Webhook -> Mock` 的本地闭环。
2.  **里程碑 2 (跨网中继)**:
    * 部署 Tracker 到公网。
    * 实现两个异地 Node 通过 Tracker 的 Relay 互传 `A2AMessage`。
3.  **里程碑 3 (实机组装)**:
    * 编写正式的 `aipeers_outsource` Skill。
    * 将 Node 的 Webhook 指向真正的 OpenClaw 端口。
    * 运行 `nuScenes-mini` 场景挖掘 demo，通过 P2P 共享计算。

---

### 总结：这就是你要的完整方案。

它涵盖了从最底层的 **Relay (100% 连通)** 到最顶层的 **Skill/Webhook (异步交互)** 的全部逻辑。它不是在“干掉” OpenClaw，而是在通过 **解耦** 让 OpenClaw 拥有真正的分布式算力。


按照 Linus 的风格，我们会保持 **KISS (Keep It Simple, Stupid)** 原则：不要过度分层，要一眼就能看到数据的流向。

---

## aipeers v2.2 完整项目目录树

这个结构支持 **Go (核心)**、**Python (Mock/Portal)** 和 **OpenClaw (Skill)** 的协同开发。

```text
aipeers/
├── tracker/                # [部署在公网 VPS] 协调与审计中心
│   ├── main.go             # 启动入口 (Gin/HTTP Server)
│   ├── registry.go         # Peer 注册与寻址逻辑 (In-memory/Redis)
│   ├── relay.go            # WebSocket DERP 中继实现
│   └── audit.go            # 任务流水记录与 Portal 异步对账
│
├── node/                   # [运行在本地] P2P 网关 (核心)
│   ├── main.go             # 启动入口 (解析命令行参数/私钥)
│   ├── api_server.go       # 监听 1337 端口，对接 Skill 的 REST API
│   ├── webhook_client.go   # 收到 P2P 消息后，回调 OpenClaw 的 9000 端口
│   ├── p2p_engine.go       # libp2p 逻辑 (身份、打洞、流处理)
│   └── protocol.go         # A2A 报文定义与 Ed25519 签名实现
│
├── agent/                  # [运行在 OpenClaw/模拟器] 业务插头
│   ├── openclaw_skill/     # 真正的 OpenClaw 插件目录
│   │   ├── skill.yaml      # 插件定义
│   │   └── index.ts        # 调用 Node API 的逻辑
│   └── mock_agent.py       # [开发利器] 模拟 OpenClaw 的发送与接收
│
├── portal/                 # [未来运营层] PT 站模式管理后台
│   ├── app.py              # 用户中心、Ratio 排行榜逻辑
│   └── templates/          # NexusPHP 风格的 Web 界面
│
├── scripts/                # 工具脚本
│   └── gen_key.go          # 生成 PeerID 用的私钥工具
│
└── go.mod                  # Go 依赖管理
```

---

## 核心组件的“生死线”说明

### 1. `node/protocol.go`
这是**全项目的灵魂**。A2A 协议的结构体定义、JSON 序列化、Ed25519 签名验证全部写在这里。Node 和 Tracker 都要引用它，确保大家说的是同一种语言。

### 2. `node/webhook_client.go`
这个模块只干一件事：把 P2P 传来的 `A2AMessage` 变成一个 `POST` 请求发给 `localhost:9000`。它是 Node 对外（Agent）的唯一“通知器”。

### 3. `tracker/relay.go`
这是**连通率的保底**。它实现了一个类似 Tailscale DERP 的 WebSocket 中转。如果 Node A 发现打不通 Node B 的 UDP 洞，就通过这个模块进行内存对扣。

### 4. `agent/mock_agent.py`
**你最先要写的文件**。它让你在还没写一行 Go 代码前，就先定义好“如果我是 OpenClaw，我希望怎么发任务，怎么收结果”。

---

## 你的第一步执行指令 (Linus Style)

不要试图一次性建立所有目录。

1.  **初始化项目**：`go mod init aipeers`
2.  **建立 `node/` 和 `agent/`**。
3.  **先撸出 `node/protocol.go`**：把 `A2AMessage` 结构体写好。
4.  **写 `agent/mock_agent.py`**：跑起一个 Flask 监听 9000。

**方案图纸已经全量交付（包括目录树、协议、逻辑和运营扩展）。**
