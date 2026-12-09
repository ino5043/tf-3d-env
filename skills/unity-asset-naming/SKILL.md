---
name: unity-asset-naming
description: Unity asset naming and folder structure examples - prefix and texture suffix tables, good and bad names, a full Assets folder template, LOD and variant naming, .meta file handling and an AssetPostprocessor naming validator. Use when adding, renaming or auditing assets and folders.
---

# Unity アセット命名とフォルダ構成

アセット命名規約とフォルダ構成の具体例と、規約を検査する Editor スクリプト。

常時読み込まれるルール `.claude/rules/asset-naming.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/asset-naming.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. プロジェクト全体の監査は `/asset-audit` コマンドで行う。このスキルは、その判定の根拠になる命名例とフォルダのひな形を扱う

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | プレフィックス規約表 |
| 2 | テクスチャサフィックス規約 |
| 3 | 命名の一般ルール（基本形式、禁止事項、BAD / GOOD） |
| 4 | フォルダ構成テンプレート（Assets 以下の全体） |
| 5 | .meta ファイル管理ルール |
| 6 | バリアント・LOD の命名（LOD、カラー / サイズ、プラットフォーム別） |
| 7 | 命名規約の強制（AssetPostprocessor による検査） |
| 末尾 | チェックリスト（ルールと同じ内容） |
