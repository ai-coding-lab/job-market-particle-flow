# job-market-particle-flow アーキテクチャ

## ディレクトリ構成

```text
job-market-particle-flow/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── doc/
│   └── architecture.md
└── src/
    ├── index.html
    ├── summary.html
    └── narration-script.json
```

## 使用ライブラリ一覧

| 名称 | 種別 | 用途 |
|------|------|------|
| Vanilla JavaScript | フロントエンド | 状態管理、時系列制御、パーティクル更新、インタラクション |
| Canvas 2D API | ブラウザ標準 API | フロー曲線、粒子、爆発、背景地図、グロー描画 |
| HTML/CSS | ブラウザ標準 | HUD、ランキング、凡例、9:16 レイアウト |
| Nginx | Web サーバ | 静的ファイル配信 |
| Docker Compose | 開発環境 | ローカル起動の統一 |

## コンテナレベルのデータフロー

```mermaid
flowchart LR
    User[User Browser]
    Nginx[Nginx Container]
    Static[src/index.html]
    Summary[src/summary.html]
    Narration[src/narration-script.json]

    User -->|HTTP :8887| Nginx
    Nginx --> Static
    Nginx --> Summary
    Nginx --> Narration
```

## モジュールレベルのデータフロー

```mermaid
flowchart TD
    Dataset[Quarter Dataset]
    State[App State]
    Filters[Industry Filter]
    Timeline[Timeline Controller]
    Metrics[Aggregation Engine]
    Canvas[Canvas Renderer]
    Panels[HUD Panels]
    Pointer[Pointer Hit Test]

    Dataset --> Metrics
    Dataset --> Canvas
    Filters --> State
    Timeline --> State
    State --> Metrics
    State --> Canvas
    State --> Panels
    Pointer --> State
    Metrics --> Panels
    Metrics --> Canvas
```

## 実装メモ

- フローは二次ベジェ曲線で描画し、同じ経路上を粒子が移動する。
- 粒子終着時にスパークとショックウェーブを生成し、集中度の高い四半期では画面フラッシュを加える。
- ハブの詳細パネルは選択中四半期の流入・流出・年収・代表企業を表示する。
