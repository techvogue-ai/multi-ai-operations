# AI Agent Operations ― 複数AIの運用設計

![Multiple AI. One Context.](assets/announce-banner.jpg)

複数のAIサービス・エージェントを併用する環境で、コンテキストの分断を防ぎ、運用を標準化するための設計集です。
個別のツール依存ではなく、サービスを横断して適用できる原則と形式を扱います。

> **PCが苦手でも大丈夫です。**
> この文書を、あなたのAI（ChatGPTやClaudeなど）に貼って「この通りに設定して」と言うだけで使えます。専門用語が分からなくても、AIが進めてくれます。

## 収録内容

| # | ドキュメント | 状態 |
|---|-------------|------|
| 1 | [複数のAIサービスを、1つの共通プロンプトで連携させる方法](01-common-prompt.md) | 公開 |
| 2 | [分散したデバイスとメモを横断する運用設計](02-distributed-devices.md) | 公開 |
| 3 | 制約環境下でのAI活用アーキテクチャ | 未着手 |
| 4 | AI別対応表 ― Gemini／Claude／ChatGPT の機能対応と代替手段 | 素材あり・編集中 |

## 設計方針

- 正本は、人間が読める形式のファイルに置く
- 仕組みの追加自体を成果としない。効果はコスト込みで評価する
- サービス固有の機能に依存する場合は、その旨と代替手段を明記する

## 出典とライセンス

- 1〜3 は著者のオリジナルです
- 4 の一部は Chisiki1 氏の muse-agent-operations-kit（MIT License）を土台としています
  - 元リポジトリ: https://github.com/Chisiki1/muse-agent-operations-kit
  - 派生箇所には出典とライセンス表記を明記しています
- 本リポジトリのライセンスは [LICENSE](LICENSE) を参照してください

## 関連リポジトリ

- [muse-skills](https://github.com/techvogue-ai/muse-skills) ― Museで実際に使っているスキル集（索引＋オリジナルスキル）

## 著者

携帯トリセツアカデミー
- サイト: https://keitai.netlify.app/
- X: @keitaiAca2026
