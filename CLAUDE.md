# CLAUDE.md — tf-3d-env

## Project Overview

3D/Unity 開発向けの Claude Code 標準環境パッケージ。
tf-standard-env（共通コア）の上に、Unity/3D 固有のエージェント・ルール・スキル・コマンドを追加する。

## Prerequisites

- tf-standard-env >= 2.0.0 がインストール済みであること

## Install

```bash
# 共通コアが未インストールの場合
cd ../10_tf-standard-env && npm run install:env

# 3D パッケージをインストール（agents / commands / skills を ~/.claude/ に配置）
npm run install:env

# プロジェクトに CLAUDE.md を初期化し、ルールを <project>/.claude/rules/ に配置
npm run install:env -- --project /path/to/unity-project
```

> **ルールはプロジェクト単位で配布します**（TFSE-009）。
> `npm run install:env` だけでは領域ルールは読み込まれません。対象プロジェクトごとに `--project` を実行してください。
> 旧方式で `~/.claude/rules/` に入った領域ルールは、`npm run install:env` 実行時に自動で削除されます。

インストーラは、配布したファイルを `~/.claude/.tfse/tf-3d-env.json` に記録します（TFSE-013）。

- このパッケージが配らなくなったファイルは、次のインストールで `~/.claude/` からも削除されます。自分で編集したファイルは削除されず、警告が表示されます。
- `npm run install:env -- --uninstall` は、記録に載っているファイルだけを削除します。共通コアやほかのパッケージのファイルは残ります。`--dry-run` を付けると、削除されるファイルの確認だけを行います。
- `scripts/lib/` の 2 ファイルは、tf-standard-env の同名ファイルのコピーです。直すときは tf-standard-env 側を直してからコピーし直します。
- インストーラのテストは `npm test` で実行します。一時フォルダを使うので、実際の `~/.claude/` は変更しません。

## Components

| カテゴリ | 数 | 内容 |
|---------|---|------|
| Agents | 5 | unity-architect, shader-reviewer, performance-profiler, asset-pipeline-advisor, 3d-tdd-guide |
| Rules | 9 | unity-architecture, performance-budget, shader-standards, asset-naming, memory-management, scene-management, unity-coding-style, git-lfs-rules, multiplayer-patterns |
| Skills | 15 | scene-setup, optimization-checklist, build-pipeline, shader-template, ecs-migration, addressables-setup, unity-architecture-patterns, unity-performance-budget, unity-shader-standards, unity-asset-naming, unity-memory-management, unity-scene-management, unity-csharp-style, unity-git-lfs, unity-multiplayer-patterns |
| Commands | 4 | /unity-review, /perf-check, /asset-audit, /unity-tdd |

ルールはプロジェクトの全セッションで常時読み込まれるため、原則・基準・チェックリストに絞っています（TFSE-014）。コード例は、対応するスキルの `examples.md` にあります。ルールの冒頭に、その場所が書かれています。

| ルール | コード例のあるスキル |
|--------|---------------------|
| unity-architecture | unity-architecture-patterns |
| performance-budget | unity-performance-budget |
| shader-standards | unity-shader-standards |
| asset-naming | unity-asset-naming |
| memory-management | unity-memory-management |
| scene-management | unity-scene-management |
| unity-coding-style | unity-csharp-style |
| git-lfs-rules | unity-git-lfs |
| multiplayer-patterns | unity-multiplayer-patterns |

ルールが指すコード例は `~/.claude/skills/` にあるため、`--project` だけでなく、`npm run install:env`（グローバル）も実行してください。

## Key Principles

1. **パフォーマンスバジェット**: プラットフォーム別 FPS / Draw Call / メモリ上限を厳守
2. **ECS vs MonoBehaviour**: 規模に応じた適切な選択
3. **アセット管理**: Addressables でのメモリ効率的なアセットロード
4. **GC 回避**: オブジェクトプーリング、構造体活用で GC Alloc 最小化

## Claude Code の支援範囲

| レベル | 対象 |
|--------|------|
| 最適 | C# スクリプト、シェーダーコード、設定ファイル |
| 可能 | テストコード、ビルドスクリプト、CI/CD |
| 限定的 | Scene/Prefab の YAML 直接編集 |
| 不可 | Unity Editor GUI 操作、3D モデリング |
