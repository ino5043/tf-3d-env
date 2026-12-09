---
name: unity-shader-standards
description: Unity shader standards examples - URP lit shader structure, SRP Batcher compatible CBUFFER layout, multi_compile vs shader_feature and variant counting, mobile half precision and branch removal, property naming and channel packing in ShaderLab/HLSL. Use when writing or reviewing shaders.
---

# Unity シェーダー規約

シェーダー規約（SRP Batcher 互換、バリアント管理、モバイル最適化）に沿った ShaderLab / HLSL のコード例。

常時読み込まれるルール `.claude/rules/shader-standards.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/shader-standards.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. 既存スキルとの使い分け: 用途別のシェーダーを新しく作るときのひな形（Unlit / Lit / Toon / Post Process）は `shader-template` スキルを使う。このスキルは、書いたシェーダーが規約に合っているかを確かめる BAD / GOOD の対比を扱う

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | URP / HDRP / Built-in 対応ガイドと URP Lit シェーダーの基本構造 |
| 2 | SRP Batcher 互換性ルール（CBUFFER の GOOD / BAD） |
| 3 | シェーダーバリアント管理（multi_compile vs shader_feature、バリアント数の計算） |
| 4 | モバイル向け最適化（half precision、分岐除去） |
| 5 | ShaderLab プロパティ命名規約 |
| 6 | Shader Graph vs コードシェーダー 判断基準 |
| 7 | シェーダーアンチパターンとチャンネルパッキング |
| 末尾 | チェックリスト（ルールと同じ内容） |
