# Asset Naming & Folder Structure

アセット命名規約とフォルダ構成に関する必須ルール。チーム全体で一貫性を保ち、検索性と管理性を最大化する。

実装例（命名の BAD / GOOD、フォルダ構成テンプレートの全体、LOD・バリアントの命名例、命名規約を検査する Editor スクリプト）は `~/.claude/skills/unity-asset-naming/examples.md` にある。アセットやフォルダを追加・整理・監査するときに読む。

---

## 1. プレフィックス規約

| Type | Prefix | Example |
|------|--------|---------|
| Texture | `T_` | `T_Character_Diffuse`（用途サフィックス必須） |
| Material | `M_` | `M_Stone_Wet` |
| Mesh / Model（Static Mesh） | `SM_` | `SM_Rock_01` |
| Skeletal Mesh（ボーン付き） | `SK_` | `SK_Character_Male` |
| Animation Clip | `A_` | `A_Character_Walk` |
| Animator Controller | `AC_` | `AC_Character_Main` |
| Prefab | `PF_` | `PF_Enemy_Goblin` |
| ScriptableObject | `SO_` | `SO_WeaponData_Sword` |
| Shader | `SH_` | `SH_ToonLit` |
| Shader Graph | `SHG_` | `SHG_Water_Surface` |
| UI Sprite | `UI_` | `UI_Button_Primary` |
| SFX（効果音） | `SFX_` | `SFX_Explosion_01` |
| BGM（音楽） | `BGM_` | `BGM_Battle_Theme` |
| Scene | `SCN_` | `SCN_Level_01` |
| Timeline | `TL_` | `TL_Cutscene_Intro` |
| Render Texture | `RT_` | `RT_MiniMap` |
| Physical Material | `PM_` | `PM_Ice` |
| Particle System | `PS_` | `PS_Fire_Torch` |
| Font | `FNT_` | `FNT_MainUI` |
| Video Clip | `VID_` | `VID_Intro_Cinematic` |
| Terrain Layer | `TL_` | `TL_Grass_01` |

## 2. テクスチャサフィックス規約

| サフィックス | 用途 |
|-------------|------|
| `_Diffuse` / `_D` | ディフューズ / ベースカラー |
| `_Normal` / `_N` | ノーマルマップ |
| `_Metallic` / `_M` | メタリックマップ |
| `_Roughness` / `_R` | ラフネスマップ |
| `_AO` | アンビエントオクルージョン |
| `_Emission` / `_E` | エミッションマップ |
| `_Height` / `_H` | ハイトマップ |
| `_Mask` | マスクマップ（パッキング済み） |
| `_Alpha` / `_A` | アルファマップ |

## 3. 命名の一般ルール

基本形式は `[Prefix]_[Category]_[Descriptor]_[Variant]` とする。

| 要素 | ルール | 例 |
|------|--------|-----|
| Prefix | アセット種別（上記の表） | `T_`, `SM_`, `PF_` |
| Category | 所属カテゴリ | `Character`, `Environment`, `UI` |
| Descriptor | 具体的な説明 | `Goblin`, `Stone_Wall`, `Health_Bar` |
| Variant | バリエーション番号 | `_01`, `_02`, `_Red`, `_Large` |

| 禁止 | 理由 |
|------|------|
| スペース | Unity の一部 API で問題 |
| 日本語 | パス長問題、ビルドエラー |
| 特殊文字（`!@#$%`） | OS 互換性 |
| 連続アンダースコア | 可読性低下 |
| 大文字始まりでないワード | PascalCase 統一（`T_wall_brick` は不可） |

## 4. フォルダ構成

`Assets/` の直下は、`_Project/`（プロジェクト固有アセット）、`Plugins/`（ネイティブプラグイン）、`ThirdParty/`（サードパーティアセット）に分ける。`_Project/` の下には `Art/`、`Scripts/Runtime/`、`Scripts/Editor/`、`Prefabs/`、`Scenes/`、`ScriptableObjects/`、`Settings/`、`Addressables/` を置く。

| 原則 | 説明 |
|------|------|
| 機能別 > 型別 | `Characters/Player/Textures/` > `Textures/Characters/Player/` |
| `_Project` プレフィックス | プロジェクト固有アセットを最上部に置く |
| `ThirdParty` 分離 | サードパーティは変更しない前提で隔離する |
| `Editor` 分離 | Editor スクリプトはビルドに含めない |
| 階層は最大 5 段 | 深すぎるとパスが長くなる |

## 5. .meta ファイル管理

| ルール | 理由 |
|--------|------|
| `.meta` ファイルは必ず Git にコミットする | GUID 管理。欠落するとアセット参照が壊れる |
| アセット移動は Unity Editor 内で行う | Explorer / Finder で移動すると `.meta` が追従しない |
| `.meta` ファイルのみの削除は禁止 | アセットの GUID が失われ、全参照が壊れる |
| フォルダ削除時は、フォルダの `.meta` も削除する | フォルダにも `.meta` が存在する |
| Version Control Mode は `Visible Meta Files` にする | Project Settings > Editor |
| `.gitattributes` で `*.meta text eol=lf` とする | `.meta` をテキストとして扱う |

## 6. バリアント・LOD の命名

| 種類 | 形式 | 例 |
|------|------|-----|
| LOD | 末尾に `_LOD0`（最高品質・近距離）〜 `_LOD3`（最低品質 / Billboard） | `SM_Rock_01_LOD0.fbx` |
| カラーバリアント | 色名を付ける | `M_Fabric_Red.mat` |
| サイズバリアント | `_Small` / `_Medium` / `_Large` | `SM_Crate_Small.fbx` |
| テクスチャのバリアント | 用途サフィックスの前に置く | `T_Wood_Dark_Diffuse.png` |
| プラットフォーム別テクスチャ | 接尾辞なしがデフォルト（PC）。モバイル用（低解像度）は末尾に `_Mobile` | `T_Character_Diffuse_Mobile.png` |

## 7. 命名規約の強制

命名規約は Editor スクリプト（`AssetPostprocessor`）で検査する。

| 項目 | 内容 |
|------|------|
| 拡張子とプレフィックス | `.png` / `.tga` / `.psd` → `T_`、`.mat` → `M_`、`.fbx` → `SM_`（`SK_` も許容）、`.prefab` → `PF_`、`.asset` → `SO_`、`.shader` → `SH_`、`.unity` → `SCN_`、`.wav` → `SFX_`（`BGM_` も許容）、`.mp3` → `BGM_` |
| 重大度 | プレフィックス違反は警告、ファイル名のスペースはエラー |
| 対象外 | `ThirdParty/` と `Packages/` |

---

## チェックリスト

### アセット追加時
- [ ] プレフィックス規約に従っているか
- [ ] テクスチャにサフィックス（`_Diffuse`, `_Normal` 等）が付いているか
- [ ] ファイル名にスペースや日本語が含まれていないか
- [ ] 適切なフォルダに配置したか（機能別構成）
- [ ] `.meta` ファイルが Git に含まれているか

### LOD / バリアント追加時
- [ ] LOD 命名 (`_LOD0`, `_LOD1`) に従っているか
- [ ] バリアント命名が一貫しているか（`_Red`, `_01` 等）
- [ ] LOD Group コンポーネントの設定が正しいか

### レビュー時
- [ ] フォルダ階層が 5 段以下か
- [ ] ThirdParty アセットが隔離されているか
- [ ] Editor スクリプトが `Editor/` フォルダ内にあるか
- [ ] Version Control Mode が `Visible Meta Files` に設定されているか
