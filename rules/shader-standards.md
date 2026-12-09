# Shader Standards

シェーダー記述に関する必須ルール。SRP Batcher 互換性、バリアント管理、プラットフォーム最適化を徹底する。

実装例（URP Lit シェーダーの基本構造、SRP Batcher 互換の CBUFFER、バリアント数の計算、half precision、分岐除去、チャンネルパッキング）は `~/.claude/skills/unity-shader-standards/examples.md` にある。シェーダーを書くとき、レビューするときに読む。

---

## 1. URP / HDRP / Built-in 対応ガイド

| 項目 | URP | HDRP | Built-in |
|------|-----|------|----------|
| シェーディング言語 | HLSL | HLSL | CG（HLSLPROGRAM も可） |
| インクルード | `Packages/com.unity.render-pipelines.universal/` | `Packages/com.unity.render-pipelines.high-definition/` | `UnityCG.cginc` |
| ライティングモデル | `UniversalFragmentPBR()` | `SurfaceData` + `BSDFData` | `surf` 関数（Surface Shader） |
| SRP Batcher | 対応必須 | 対応必須 | 非対応 |
| Shader Graph | 推奨 | 推奨 | 非対応 |
| 推奨用途 | モバイル〜PC | ハイエンド PC / コンソール | レガシープロジェクト |

URP の Lit シェーダーは、次の構造にする。

| 箇所 | 内容 |
|------|------|
| SubShader の Tags | `"RenderPipeline" = "UniversalPipeline"` を指定する |
| Pass | `"LightMode" = "UniversalForward"` |
| プログラム | `HLSLPROGRAM` 〜 `ENDHLSL`。`ShaderLibrary/Core.hlsl` と `Lighting.hlsl` をインクルードする |
| テクスチャ | `TEXTURE2D` / `SAMPLER` マクロで宣言し、`SAMPLE_TEXTURE2D` でサンプリングする |

## 2. SRP Batcher 互換性ルール

SRP Batcher はマテリアルプロパティを GPU 上に持続的に保持し、SetPass Calls を削減する。

1. すべてのマテリアルプロパティを `CBUFFER_START(UnityPerMaterial)` 〜 `CBUFFER_END` で囲む
2. テクスチャは CBUFFER の外に宣言する
3. テクスチャの `_ST` 変数は CBUFFER 内に含める

Inspector > Shader > "SRP Batcher" の表示が "compatible" であることを確認する。

## 3. シェーダーバリアント管理

| 項目 | multi_compile | shader_feature |
|------|--------------|----------------|
| ビルド時 | 全組み合わせをコンパイル | 使用中のものだけコンパイル |
| ランタイム切り替え | 可能 | 不可（ビルド時に確定） |
| バリアント数への影響 | 爆発しやすい | 最小限に抑えられる |
| 用途 | グローバルキーワード（フォグ、シャドウ） | マテリアル固有のオプション |
| 推奨 | Unity 内部キーワードのみ | カスタムキーワードはこちら |

- バリアント数は、各 `multi_compile` 行のキーワード数の掛け算になる（2 x 2 x 3 x 2 = 24。Pass ごと）。
- マテリアル単位のオプションは `#pragma shader_feature_local` を使う。`_local` はグローバルキーワードスロットの消費を防ぐ。

## 4. モバイル向け最適化

モバイルでは `half` を積極的に使う。不要な `float` はモバイル GPU で遅い。

| 避けるべきパターン | 問題 | 代替 |
|-------------------|------|------|
| `discard` / `clip()` 乱用 | Early-Z 無効化、Tile-Based GPU で非効率 | Alpha to Coverage、Alpha Test 閾値を限定 |
| 動的分岐（`if`） | GPU のウェーブ実行で全パス実行 | `step()` / `lerp()` で分岐除去 |
| `pow()` の過剰使用 | 高コスト数学関数 | 近似式、LUT テクスチャ |
| Fragment での normalize 多用 | 帯域消費 | Vertex で計算して補間 |
| 複雑な Post-Processing | Fillrate ボトルネック | モバイル向け軽量版を用意 |

## 5. ShaderLab プロパティ命名規約

| プロパティ名 | 用途 | 型 |
|-------------|------|-----|
| `_MainTex` / `_BaseMap` | メインテクスチャ | 2D |
| `_Color` / `_BaseColor` | メインカラー | Color |
| `_NormalMap` / `_BumpMap` | ノーマルマップ | 2D |
| `_MetallicGlossMap` | メタリック / スムースネス | 2D |
| `_Metallic` | メタリック値 | Range(0,1) |
| `_Smoothness` | スムースネス値 | Range(0,1) |
| `_EmissionMap` | エミッションマップ | 2D |
| `_EmissionColor` | エミッション色 | Color (HDR) |
| `_OcclusionMap` | アンビエントオクルージョン | 2D |
| `_Cutoff` | Alpha Cutoff 閾値 | Range(0,1) |

**命名規則:** アンダースコアプレフィックス `_` + PascalCase。URP / HDRP の標準名に合わせる。

## 6. Shader Graph vs コードシェーダー 判断基準

| 条件 | Shader Graph | コードシェーダー |
|------|-------------|----------------|
| アーティストが調整する | 推奨 | - |
| 複雑な数学 / アルゴリズム | - | 推奨 |
| Compute Shader 連携 | - | 必須 |
| バリアント制御が必要 | - | 推奨 |
| プロトタイプ・検証 | 推奨 | - |
| パフォーマンスがクリティカル | - | 推奨（出力コードを制御可能） |
| チーム内に TA がいる | 推奨 | - |

## 7. シェーダーアンチパターン

| アンチパターン | 問題 | 対策 |
|--------------|------|------|
| `discard` 乱用 | Early-Z 無効化、GPU パイプライン停止 | Alpha Test は必要最小限に |
| Fragment 内の `for` ループ | GPU 占有率低下 | ループ展開、テクスチャ LUT |
| 未使用バリアントの放置 | ビルド時間・メモリ増大 | `shader_feature_local` 使用 |
| テクスチャサンプリング過多 | 帯域飽和 | チャンネルパッキング |
| Vertex Shader での `sin` / `cos` 乱用 | 高コスト | テーブル参照 or 近似 |

チャンネルパッキングでは、1 チャンネルしか使わないテクスチャ（Metallic、Smoothness、Occlusion）を 1 枚のマスクマップにまとめる（R = Metallic、G = Occlusion、B = 未使用、A = Smoothness）。

---

## チェックリスト

### シェーダー作成時
- [ ] SRP Batcher 互換になっているか（CBUFFER_START/END）
- [ ] `multi_compile` と `shader_feature` を適切に使い分けているか
- [ ] バリアント数を計算し、爆発していないか
- [ ] モバイル向けなら half precision を使用しているか
- [ ] プロパティ名が Unity 標準命名に従っているか
- [ ] テクスチャのチャンネルパッキングを検討したか

### レビュー時
- [ ] `discard` / `clip()` の使用は必要最小限か
- [ ] Fragment シェーダーに不要な `for` ループがないか
- [ ] 動的分岐を `step()` / `lerp()` で置換できないか
- [ ] テクスチャサンプリング回数は適切か
- [ ] Shader Graph の場合、不要なノードが残っていないか
