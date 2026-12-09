---
name: unity-git-lfs
description: Unity Git LFS examples - a full .gitattributes template, LFS setup and migration commands, large asset strategies, UnityYAMLMerge configuration, scene file locking and a Unity .gitignore template. Use when setting up a Unity repository, adding binary asset types or resolving scene and prefab merge conflicts.
---

# Unity Git LFS

Unity プロジェクトの Git LFS 設定とバイナリアセット管理のテンプレートとコマンド例。

常時読み込まれるルール `.claude/rules/git-lfs-rules.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/git-lfs-rules.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. `.gitattributes` と `.gitignore` を新しく置くときは、節 1 と節 7 のテンプレートをそのまま使い、プロジェクトに必要な拡張子を足す

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | .gitattributes テンプレート（全文） |
| 2 | LFS vs 通常 Git の判断基準 |
| 3 | LFS 設定手順（初回、既存リポジトリ、新規メンバー） |
| 4 | 大容量アセットの管理戦略（比較表、Addressables Remote のフォルダ分離） |
| 5 | Unity Smart Merge Tool 設定（UnityYAMLMerge、OS 別のパス） |
| 6 | Scene / Prefab のマージ戦略（回避ルール、ファイルロックのコマンド） |
| 7 | .gitignore テンプレート（Unity 用、全文） |
| 8 | ブランチ運用とバイナリアセット |
| 末尾 | チェックリスト（ルールと同じ内容） |
