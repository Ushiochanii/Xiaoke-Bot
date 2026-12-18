# 消息处理流程

```mermaid
flowchart LR
    A[QQ 消息] --> B[AstrBot / 消息接入]
    B --> C[VPS 推理中转]
    C --> D[Colab Runtime]
    D --> E[Qwen 模型]
    E --> C --> B --> A
```

VPS 负责接收消息和转发推理请求。模型权重与执行环境计划由 Google Drive 持久保存，Colab 按需启动。空闲 30 分钟后释放 Runtime 是后续目标。

目前已验证辅助私聊往返和 Runtime 释放。图中的常驻 OneBot 接入、群聊和空闲计时属于待完成设计。
