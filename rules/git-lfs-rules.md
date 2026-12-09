# Git LFS Rules

Unity プロジェクトにおける Git LFS 設定とバイナリアセット管理に関する必須ルール。

実装例（`.gitattributes` と Unity 用 `.gitignore` のテンプレート全文、LFS の設定コマンド、UnityYAMLMerge の設定、Scene ロックのコマンド）は `~/.claude/skills/unity-git-lfs/examples.md` にある。リポジトリをセットアップするとき、バイナリの拡張子を追加するとき、Scene / Prefab の競合に対処するときに読む。

---

## 1. .gitattributes

プロジェクトルートに `.gitattributes` を置き、次の拡張子を追跡する。

| 区分 | 拡張子 | 属性 |
|------|--------|------|
| 3D モデル | `fbx` `obj` `blend` `dae` `3ds` `max` `ma` `mb` | LFS |
| テクスチャ / 画像 | `png` `psd` `tga` `tif` `tiff` `exr` `hdr` `bmp` `jpg` `jpeg` `gif` `svg` | LFS |
| 音声 | `wav` `mp3` `ogg` `aiff` `flac` | LFS |
| 動画 | `mp4` `mov` `avi` `webm` | LFS |
| フォント | `ttf` `otf` `woff` `woff2` | LFS |
| Unity 固有 | `cubemap` `unitypackage` `asset` `lighting` | LFS |
| アーカイブ | `zip` `7z` `rar` `tar.gz` | LFS |
| コンパイル済み / ライブラリ | `dll` `so` `dylib` `a` | LFS |
| Scene / Prefab | `unity` `prefab` | `text eol=lf merge=unityyamlmerge`（LFS にしない） |
| Unity YAML | `mat` `meta` `anim` `controller` `overrideController` `physicMaterial` `physicsMaterial2D` `playable` `mask` `brush` `flare` `fontsettings` `guiskin` `giparams` `renderTexture` `spriteatlas` `terrainlayer` `mixer` `shadervariants` `preset` `signal` | `text eol=lf`（LFS にしない） |
| スクリプト | `cs`（`diff=csharp` を付ける） `shader` `hlsl` `cginc` `compute` | `text eol=lf` |

LFS の属性は `filter=lfs diff=lfs merge=lfs -text` とする。

## 2. LFS vs 通常 Git の判断基準

| 基準 | 通常 Git | LFS |
|------|---------|------|
| ファイルサイズ | < 1 MB | >= 1 MB |
| 種類 | テキストベース | バイナリ |
| 変更頻度 | 高い（テキスト diff が有用） | 低い〜中程度 |
| マージ可能性 | マージ可能 | マージ不可能 |
| 例 | `.cs`, `.shader`, `.meta`, `.unity` | `.fbx`, `.png`, `.wav` |

| 例外ケース | 判断 | 理由 |
|-----------|------|------|
| `.unity`（大きい場合あり） | 通常 Git | YAML テキスト、マージ可能 |
| `.prefab`（通常 < 1 MB） | 通常 Git | YAML テキスト、マージ可能 |
| `.asset`（通常 < 1 MB） | LFS | バイナリを含む可能性 |
| `.png`（64x64 のアイコン、< 10 KB） | LFS | 拡張子ベースで統一管理 |

**原則:** 拡張子ベースで統一する。個別ファイルのサイズで例外を作らない。

## 3. LFS 設定手順

| 場面 | 手順 |
|------|------|
| 初回 | `git lfs install` を実行し、`.gitattributes` をプロジェクトルートに置く |
| 既存リポジトリに LFS を追加 | `git lfs migrate import --include="..."` で既存のファイルを移す |
| 確認 | `git lfs ls-files`（追跡中のファイル）、`git lfs status`、`git lfs env` |
| 新規メンバー | `git lfs install` → `git clone` → `git lfs pull` で取得を確認する |

## 4. 大容量アセットの管理戦略

| 戦略 | 適用場面 | メリット | デメリット |
|------|---------|---------|-----------|
| Git LFS | チーム全員が必要 | シンプル | ストレージコスト |
| Addressables Remote | ランタイムロード | リポジトリ軽量化 | CDN 設定が必要 |
| 外部ストレージ（S3 等） | 超大容量（> 10 GB） | コスト効率 | 手動管理 |
| Git Submodule | アセットパック分離 | リポジトリ分割 | 運用複雑 |

Addressables Remote で配るアセット（`BundledAssets/`: カットシーン、ボイス、高解像度テクスチャ。LFS 不要）と、ビルドに含めるアセット（`LocalAssets/`: LFS 管理）は、フォルダを分ける。

## 5. Unity Smart Merge Tool

Scene / Prefab のマージには、Unity 公式の UnityYAMLMerge を使う。`.gitconfig` または `.git/config` に `[merge "unityyamlmerge"]` を定義し、driver に Unity Editor 付属の `UnityYAMLMerge`（`merge -p %O %A %B %A`）を指定する。`recursive = binary` とする。

## 6. Scene / Prefab のマージ戦略

Scene / Prefab は YAML テキストだが、実質的にマージが困難な場合が多い。

| ルール | 理由 |
|--------|------|
| 1 Scene を同時に 2 人が編集しない | コンフリクト頻発 |
| Scene を小さく分割する（Additive Loading） | 競合範囲を最小化 |
| Prefab の Nested Prefab を活用する | 独立した変更単位 |
| Scene の変更は短いブランチで行う | 長期ブランチは競合リスク増大 |
| コンフリクト時は片方を採用する | 手動マージは危険 |

Scene の編集は、Git LFS File Locking でロックしてから始める。編集開始前に `git lfs lock <path>`、編集完了後に `git lfs unlock <path>` を実行する。ロックの確認は `git lfs locks`。他者のロックの強制解除（`git lfs unlock --force`）は管理者のみが行う。

## 7. .gitignore（Unity 用）

| 区分 | 除外するもの |
|------|-------------|
| Unity の生成物 | `/Library/` `/Temp/` `/Obj/` `/Build/` `/Builds/` `/Logs/` `/UserSettings/` `/MemoryCaptures/` |
| IDE の生成物 | `*.csproj` `*.sln` `*.suo` `*.user` `*.pdb` `*.mdb` など、`.idea/` `.vs/` `.vscode/` `*.DotSettings.user` |
| OS | `.DS_Store` `Thumbs.db` `desktop.ini` |
| ビルド成果物 | `*.apk` `*.aab` `*.ipa` `*.exe` `*.app` `*.unitypackage` |
| Addressables のビルド出力 | `Assets/AddressableAssetsData/*/*.bin*`、`Assets/StreamingAssets/aa/` |
| その他 | `crashlytics-build.properties`、`test-results/` |

## 8. ブランチ運用とバイナリアセット

| ブランチ | バイナリの扱い |
|---------|---------------|
| `main` | 安定版のアセットのみ |
| `develop` | 開発中アセットを含む |
| `feature/art-*` | アート系変更は専用ブランチ |
| `feature/code-*` | コードのみ（アセット変更なし） |

**コードとアートの変更を同じブランチに混ぜない。** LFS の差分管理が効率化される。

---

## チェックリスト

### プロジェクトセットアップ時
- [ ] `.gitattributes` を配置し、LFS 追跡ルールを設定したか
- [ ] `.gitignore` が Unity 用テンプレートに準拠しているか
- [ ] チーム全員が `git lfs install` を実行したか
- [ ] UnityYAMLMerge が設定されているか
- [ ] Editor Settings で Version Control Mode が `Visible Meta Files` か
- [ ] Editor Settings で Asset Serialization Mode が `Force Text` か

### 日常運用
- [ ] Scene 編集前に `git lfs lock` でロックしたか
- [ ] 編集完了後に `git lfs unlock` で解除したか
- [ ] コードとアートの変更を別ブランチで管理しているか
- [ ] 大容量アセット（> 100 MB）は外部ストレージを検討したか

### レビュー時
- [ ] 新しいバイナリ拡張子が `.gitattributes` に追加されているか
- [ ] LFS ストレージ使用量が上限に近づいていないか
- [ ] `.meta` ファイルがコミットに含まれているか
