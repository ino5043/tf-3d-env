---
name: unity-csharp-style
description: Unity C# coding style examples - naming conventions, inspector attributes, MonoBehaviour lifecycle ordering, Coroutine vs async/await vs UniTask, Unity null checks, TryGetComponent, event systems, CompareTag and Update-loop best practices with bad and good pairs. Use when writing or reviewing Unity C# scripts.
---

# Unity C# コーディングスタイル

Unity C# コーディング規約（命名、MonoBehaviour の作法、パフォーマンスパターン）のコード例。

常時読み込まれるルール `.claude/rules/unity-coding-style.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/unity-coding-style.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. 共通コアの `coding-standards` スキルは TypeScript / JavaScript 向けである。Unity の C# スクリプトでは、このスキルの例を使う

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | 命名規則（表と統合例） |
| 2 | Unity 属性の使い方 |
| 3 | MonoBehaviour ライフサイクルメソッドの順序 |
| 4 | コルーチン vs async/await vs UniTask |
| 5 | null チェックパターン（Unity null、TryGetComponent） |
| 6 | イベントシステム比較（UnityEvent / C# event / SO Event） |
| 7 | string 比較（CompareTag） |
| 8 | Update() 内のベストプラクティス（避けるべき処理の表、BAD / GOOD） |
| 末尾 | チェックリスト（ルールと同じ内容） |
