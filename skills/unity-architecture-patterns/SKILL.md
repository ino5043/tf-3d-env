---
name: unity-architecture-patterns
description: Unity architecture code examples - layered MonoBehaviour design with pure C# domain models, DOTS/ECS components and systems, ScriptableObject data containers and event channels, VContainer registration, Assembly Definition layout and anti-patterns. Use when designing or reviewing Unity project structure.
---

# Unity アーキテクチャ パターン

MonoBehaviour ベースと DOTS/ECS のアーキテクチャを実装するときのコード例。

常時読み込まれるルール `.claude/rules/unity-architecture.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/unity-architecture.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. 既存スキルとの使い分け: MonoBehaviour から ECS への移行手順は `ecs-migration` スキルを使う。このスキルは、どちらを選ぶかの基準と、選んだ構成の書き方を扱う

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | MonoBehaviour ベースアーキテクチャ（レイヤー構造の図、View と Pure C# Model） |
| 2 | DOTS/ECS アーキテクチャ（Component と System） |
| 3 | MonoBehaviour vs ECS 選択基準 |
| 4 | ScriptableObject 活用パターン（データコンテナ、イベントシステム） |
| 5 | DI 比較（VContainer / Zenject）と VContainer の登録例 |
| 6 | Assembly Definition (.asmdef) 設計 |
| 7 | アンチパターン（Update 内 Find の BAD / GOOD） |
| 末尾 | チェックリスト（ルールと同じ内容） |
