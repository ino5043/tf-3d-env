---
name: unity-performance-budget
description: Unity performance budget examples - per-platform FPS, draw call, triangle and memory budgets, frame budget breakdown, CPU-bound vs GPU-bound triage, ProfilerMarker usage, an editor budget checker, staggered updates and quality presets. Use when profiling or optimizing frame rate, or setting up budgets for a platform.
---

# Unity パフォーマンスバジェット

プラットフォーム別バジェットを計測・監視・維持するためのコード例と手順。

常時読み込まれるルール `.claude/rules/performance-budget.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/performance-budget.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. 既存スキルとの使い分け: カテゴリ別の最適化項目を網羅的に確認するときは `optimization-checklist` スキルを使う。このスキルは、バジェットの数値と、超過を検出・対処するコードを扱う

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | プラットフォーム別バジェット表 |
| 2 | フレームバジェット配分（図と表） |
| 3 | CPU バウンド vs GPU バウンド 判別フロー |
| 4 | バジェット超過時の対処法（CPU / GPU、優先順位付き） |
| 5 | プロファイリング手順（ProfilerMarker、Frame Debugger） |
| 6 | 自動バジェットチェック Editor スクリプト |
| 7 | フレーム分散パターン |
| 8 | プラットフォーム別品質設定（Mobile / PC High / VR） |
| 末尾 | チェックリスト（ルールと同じ内容） |
