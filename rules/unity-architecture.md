# Unity Architecture Patterns

Unity プロジェクトのアーキテクチャ設計に関する必須ルール。プロジェクト規模と要件に応じて適切なパターンを選択する。

実装例（View と Pure C# Model、DOTS/ECS の Component と System、ScriptableObject のデータコンテナとイベント、VContainer の登録、Assembly Definition の構成、アンチパターンの BAD / GOOD）は `~/.claude/skills/unity-architecture-patterns/examples.md` にある。プロジェクト構成を設計するとき、レビューするときに読む。

---

## 1. MonoBehaviour ベースアーキテクチャ（小〜中規模）

小〜中規模プロジェクト（エンティティ数 1,000 以下）では MonoBehaviour ベースで構成する。レイヤーは上から下へ依存する。

| レイヤー | 置くもの |
|---------|---------|
| Presentation | MonoBehaviour, UI, Input Handler |
| Application | GameManager, State Machine |
| Domain | Pure C# Classes, ScriptableObject |
| Infrastructure | SaveSystem, Network, AssetLoading |

- MonoBehaviour はビューに徹する。ビジネスロジックは Domain Layer の Pure C# クラスに書く。
- ビューはモデルのイベントを購読して表示を更新し、`OnDestroy` で購読を解除する。
- モデルは不正な引数（負のダメージ等）を例外で拒否する。

## 2. DOTS/ECS アーキテクチャ（大規模）

大規模プロジェクト（エンティティ数 10,000 以上、高パフォーマンス要件）では DOTS/ECS を採用する。

| 要素 | ルール |
|------|--------|
| Component（`IComponentData`） | データのみ、ロジックなし |
| System（`ISystem`） | ロジックのみ、データなし。`[BurstCompile]` を付ける |

## 3. MonoBehaviour vs ECS 選択基準

| 観点 | MonoBehaviour | DOTS/ECS |
|------|--------------|----------|
| エンティティ数 | ~1,000 | 10,000+ |
| フレーム内処理量 | 軽量〜中程度 | 大量データ並列処理 |
| 開発速度 | 速い | 遅い（学習コスト高） |
| 学習コスト | 低い | 高い（Burst, Jobs, ECS） |
| デバッグ容易性 | Inspector で確認可能 | Entity Debugger 必要 |
| アセット互換性 | ほぼ全て対応 | 一部非対応 |
| ネットワーク連携 | Netcode 対応済み | Netcode for Entities 別途 |
| 推奨プロジェクト | インディー、モバイル、UI 重視 | RTS, シミュレーション, オープンワールド |

| 同時処理エンティティ数 | 選択 |
|-----------------------|------|
| 1,000 以下 | MonoBehaviour ベース |
| 1,000 〜 10,000 | ハイブリッド（重い処理のみ Jobs / Burst） |
| 10,000 以上 | DOTS/ECS |

## 4. ScriptableObject 活用パターン

| パターン | ルール |
|---------|--------|
| データコンテナ | フィールドは `[SerializeField] private` にし、読み取り専用プロパティでイミュータブルに公開する。`[CreateAssetMenu]` を付ける |
| イベントシステム | イベントを ScriptableObject として定義する。リスナーは `OnEnable` で登録し、`OnDisable` で解除する。`Raise` はリスナーを逆順でイテレートする（リスナーが自身を解除しても安全にするため） |

## 5. DI（Dependency Injection）比較

| 観点 | VContainer | Zenject |
|------|-----------|---------|
| パフォーマンス | 高速（コード生成ベース） | 中程度（リフレクション） |
| GC Alloc | 少ない | 多い |
| 学習コスト | 低い | 中程度 |
| 機能の豊富さ | 必要十分 | 非常に豊富 |
| メンテナンス状況 | アクティブ | メンテナンス低下 |
| Unity バージョン対応 | 最新対応が早い | 遅延あり |
| 推奨度 | 新規プロジェクト推奨 | 既存プロジェクトで使用中なら継続 |

## 6. Assembly Definition（.asmdef）設計

コンパイル時間最適化のため、機能ごとに Assembly Definition を分割する。

| Assembly | 内容 |
|----------|------|
| `Game.Core` | ドメインロジック（Pure C#） |
| `Game.Infrastructure` | 外部システム連携 |
| `Game.Presentation` | MonoBehaviour, UI |
| `Game.Tests` | テストコード |
| `ThirdParty/` | サードパーティ（各自 asmdef 持ち） |

**依存方向:** `Presentation → Core ← Infrastructure`（Core は何にも依存しない）

## 7. アンチパターン

| アンチパターン | 問題 | 対策 |
|--------------|------|------|
| God MonoBehaviour | 1 クラスが全機能を担当、テスト不可能 | 責任分離、Pure C# でロジック抽出 |
| Singleton 乱用 | 暗黙の依存、テスト困難、初期化順序問題 | DI コンテナ、ScriptableObject |
| `Update()` 内 `Find()` | 毎フレーム検索で深刻なパフォーマンス劣化 | `Awake()` でキャッシュ |
| `GetComponent<T>()` 毎フレーム | 不要な検索コスト | フィールドにキャッシュ |
| `string` でのメソッド呼び出し | `SendMessage("Method")` はタイプセーフでない | インターフェース、イベント |
| Resources フォルダ乱用 | 起動時全インデックス化、メモリ増大 | Addressables に移行 |

---

## チェックリスト

### プロジェクト開始時
- [ ] プロジェクト規模に応じたアーキテクチャ（MonoBehaviour / ECS / ハイブリッド）を選択したか
- [ ] Assembly Definition でコンパイル単位を分割したか
- [ ] DI コンテナの要否を判断したか（VContainer 推奨）
- [ ] ScriptableObject のデータ管理方針を決めたか

### コードレビュー時
- [ ] MonoBehaviour にビジネスロジックが入り込んでいないか
- [ ] `Update()` 内で `Find()` / `GetComponent()` を呼んでいないか
- [ ] Singleton を新たに追加していないか（DI で代替可能か検討）
- [ ] ScriptableObject のデータが実行時に変更されていないか（共有データの汚染防止）
- [ ] Assembly Definition の依存方向が正しいか（循環依存がないか）
