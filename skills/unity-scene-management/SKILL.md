---
name: unity-scene-management
description: Unity scene management examples - scene split layout, additive scene loading and unloading, level transitions through a loading scene, sharing data between scenes with ScriptableObject, loading screen, scene initializer and Addressable scene loading. Use when implementing or reviewing scene flow and transitions.
---

# Unity シーン管理

シーン分割、Additive Loading、シーン間データ受け渡しのコード例。

常時読み込まれるルール `.claude/rules/scene-management.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/scene-management.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. 既存スキルとの使い分け: 新しいシーンの初期構成（ライティング、カメラ、UI Canvas、EventSystem）のひな形は `scene-setup` スキルを使う。このスキルは、シーンの分割とロード・遷移の書き方を扱う

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | シーン分割戦略（比較表、推奨シーン構成、分割の原則） |
| 2 | Additive Scene Loading パターン（基本、レベル切り替え） |
| 3 | シーン間データ受け渡し（比較表、ScriptableObject でのデータ共有） |
| 4 | ローディング画面の実装パターン |
| 5 | シーンのライフサイクル管理（イベントの順序、シーン初期化コントローラー） |
| 6 | Addressable Scene のロード |
| 末尾 | チェックリスト（ルールと同じ内容） |
