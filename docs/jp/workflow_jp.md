# 概念ワークフロー（日本語版）

このワークフローは概念的モデルであり、  
機能的な意味は持ちません。

```mermaid
flowchart TD
    INPUT([入力])
    DEEP([概念処理])
    MID([解釈／整合性])
    SURF([表現出力])
    REVIEW([省察])

    INPUT --> DEEP --> MID --> SURF --> REVIEW
```

---

## 状態モデル（概念版）

```mermaid
stateDiagram-v2
    [*] --> INPUT
    INPUT --> PROCESS: 概念処理
    PROCESS --> INTERPRET: 解釈
    INTERPRET --> EXPRESS: 表現
    EXPRESS --> REVIEW: 省察
    REVIEW --> [*]
```
