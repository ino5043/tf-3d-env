---
name: unity-memory-management
description: Unity memory management examples - GC allocation removal, Span and stackalloc, ObjectPool and a generic pool, Addressables load and release with reference counting, texture memory checks, event subscription leak fixes and a runtime memory monitor. Use when fixing GC spikes, leaks or memory budget overruns.
---

# Unity メモリ管理

GC Alloc 削減、オブジェクトプーリング、Addressables の解放、リーク検出のコード例。

常時読み込まれるルール `.claude/rules/memory-management.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/memory-management.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. 既存スキルとの使い分け: Addressables のグループ設計や導入手順は `addressables-setup` スキルを使う。このスキルは、ロードしたアセットを確実に解放する書き方を扱う

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | プラットフォーム別メモリ上限 |
| 2 | GC Alloc 削減パターン（BAD / GOOD、Span と stackalloc） |
| 3 | オブジェクトプーリング（ObjectPool、Generic Pool） |
| 4 | Addressables によるメモリ管理（ロード / アンロード、参照カウント） |
| 5 | テクスチャメモリ管理（設定表、検査用 Editor メニュー） |
| 6 | メモリリーク検出パターン（イベント購読の BAD / GOOD） |
| 7 | プロファイリングツール（Memory Profiler、ランタイムメモリ監視） |
| 末尾 | チェックリスト（ルールと同じ内容） |
