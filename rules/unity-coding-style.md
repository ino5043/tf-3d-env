# Unity C# Coding Style

Unity C# コーディング規約に関する必須ルール。命名規則、MonoBehaviour 作法、パフォーマンスパターンを定義する。

実装例（命名規則の統合例、Unity 属性、ライフサイクル順の記述、Coroutine と UniTask の対比、null チェック、Update 内の BAD / GOOD）は `~/.claude/skills/unity-csharp-style/examples.md` にある。C# スクリプトを書くとき、レビューするときに読む。

---

## 1. 命名規則

| 対象 | スタイル | 例 |
|------|---------|-----|
| Public メソッド | PascalCase | `TakeDamage()`, `GetHealth()` |
| Public プロパティ | PascalCase | `MaxHealth`, `IsAlive` |
| Private フィールド | `_camelCase` | `_currentHealth`, `_moveSpeed` |
| SerializeField | `_camelCase` | `[SerializeField] private float _speed` |
| ローカル変数 | camelCase | `var enemyCount = 0;` |
| 定数 | PascalCase | `const int MaxPlayers = 4;` |
| Static フィールド | `s_camelCase` | `private static int s_instanceCount;` |
| インターフェース | `I` + PascalCase | `IDamageable`, `IInteractable` |
| Enum | PascalCase（型・値とも） | `DamageType.Fire` |
| イベント | `On` + PascalCase | `OnDeath`, `OnHealthChanged` |

## 2. Unity 属性の使い方

| 属性 | 用途 |
|------|------|
| `[SerializeField]` | Private フィールドを Inspector に表示（public フィールドは使わない） |
| `[RequireComponent]` | 必須コンポーネントを自動追加。`Awake` の `GetComponent` が null にならないことを保証する |
| `[Header]` | Inspector のセクション区切り |
| `[Tooltip]` | Inspector のホバー説明 |
| `[Range]` | 数値スライダー |
| `[Min]` | 最小値制限 |
| `[Space]` | Inspector のスペース |
| `[TextArea]` | 複数行テキスト入力 |
| `[HideInInspector]` | Public を非表示 |
| `[DisallowMultipleComponent]` | 同一 GameObject への複数追加を禁止（クラスに付与） |

## 3. MonoBehaviour ライフサイクルメソッドの順序

クラス内の記述順は、フィールド宣言 → ライフサイクルメソッド → Public メソッド → Private メソッド → コールバック / イベントハンドラとする。ライフサイクルメソッドは Unity の呼び出し順に並べる。

| 順 | メソッド | 書く処理 |
|----|---------|---------|
| 1 | `Awake()` | コンポーネント参照の取得 |
| 2 | `OnEnable()` | イベント購読 |
| 3 | `Start()` | 初期化（他 GameObject の `Awake` 後） |
| 4 | `FixedUpdate()` | 物理演算（固定タイムステップ） |
| 5 | `Update()` | 毎フレーム処理 |
| 6 | `LateUpdate()` | カメラ追従等（`Update` 後） |
| 7 | `OnDisable()` | イベント購読解除 |
| 8 | `OnDestroy()` | リソース解放 |

## 4. コルーチン vs async/await vs UniTask

| 項目 | Coroutine | async/await (C#) | UniTask |
|------|-----------|------------------|---------|
| GC Alloc | `yield return` ごとに発生 | Task ごとに発生 | ゼロ Alloc（struct ベース） |
| キャンセル | `StopCoroutine` | `CancellationToken` | `CancellationToken` |
| 戻り値 | なし | `Task<T>` | `UniTask<T>` |
| エラーハンドリング | 困難 | `try-catch` | `try-catch` |
| PlayerLoop 連携 | `WaitForEndOfFrame` 等 | 不可 | `await UniTask.Yield(PlayerLoopTiming.Update)` |
| 推奨度 | レガシー | 小規模 OK | 推奨 |

- UniTask の非同期メソッドは `CancellationToken` を受け取り、待機（`UniTask.Delay` 等）にも渡す。`OperationCanceledException` を捕捉する。
- Coroutine のループ内で `new WaitForSeconds(...)` を生成すると、そのたびに GC Alloc が発生する。

## 5. null チェックパターン

Unity の `Object` は `==` 演算子をオーバーロードしており、Destroy 済みオブジェクトは `== null` で true を返す。`is null` パターンマッチングや `?.` 演算子は C# ネイティブの null チェックのため、Destroy 済みオブジェクトを検出できない。

| 場面 | 使うもの | 使わないもの |
|------|---------|-------------|
| Unity オブジェクトの null 判定 | `if (target != null)` / `if (target)` | `is null` / `is not null` / `?.` |
| コンポーネントの取得と存在確認 | `TryGetComponent<T>(out var c)`（1 回の検索で完了） | `GetComponent<T>()` + null チェック |

## 6. イベントシステム比較

| 項目 | UnityEvent | C# event | SO Event |
|------|-----------|----------|----------|
| Inspector 設定 | 可能 | 不可 | 可能 |
| パフォーマンス | 低い（リフレクション） | 高い | 中 |
| 型安全性 | 弱い | 強い | 強い |
| シーン跨ぎ | 不可 | Singleton 経由 | 可能 |
| テスト容易性 | 低い | 高い | 高い |
| 推奨用途 | UI ボタン | コード内部通信 | シーン跨ぎ通信 |

C# event は `event Action<...>` で宣言し、`OnXxx?.Invoke(...)` で発行する。

## 7. string 比較

タグの比較には `CompareTag("Player")` を使う（GC Alloc なし）。`gameObject.tag == "Player"` は string の Alloc が発生するため使わない。

## 8. Update() 内のベストプラクティス

| 避けるべき処理 | 理由 | 代替 |
|---------------|------|------|
| `Find()` / `FindWithTag()` | 毎フレーム検索 | `Awake()` でキャッシュ |
| `GetComponent<T>()` | 毎フレーム検索 | フィールドにキャッシュ |
| `Camera.main` | 内部で `FindWithTag` | `Awake()` でキャッシュ |
| `new`（ヒープ確保） | GC Alloc | プーリング / `stackalloc` |
| `Vector3.Distance()` | 内部で `sqrt` | `sqrMagnitude` で比較（閾値も 2 乗する） |
| `string` 結合 | GC Alloc | `StringBuilder` |
| `Animator.SetFloat("name")` | 文字列ハッシュ計算 | `Animator.StringToHash` の結果を `static readonly int` にキャッシュ |
| `Debug.Log()` | 文字列生成 + IO | `#if UNITY_EDITOR` で囲む |

`transform` も毎回プロパティアクセスになるため、`Awake()` でキャッシュして使い回す。

---

## チェックリスト

### コーディング時
- [ ] 命名規則（PascalCase / _camelCase）に従っているか
- [ ] `[SerializeField]` で Private フィールドを公開しているか（public フィールド禁止）
- [ ] `[Header]`, `[Tooltip]`, `[Range]` で Inspector を整理しているか
- [ ] MonoBehaviour ライフサイクル順にメソッドを配置しているか
- [ ] `Update()` 内に `Find` / `GetComponent` / `Camera.main` がないか

### null チェック
- [ ] Unity オブジェクトに `is null` / `?.` を使用していないか
- [ ] `TryGetComponent` を活用しているか
- [ ] `CompareTag` を使用しているか（`tag ==` ではなく）

### イベント・非同期
- [ ] イベント購読 (`OnEnable`) と解除 (`OnDisable`) が対称的か
- [ ] 新規実装で Coroutine より UniTask を選択しているか
- [ ] `CancellationToken` でキャンセル対応しているか

### パフォーマンス
- [ ] Animator パラメータ名を `StringToHash` でキャッシュしているか
- [ ] 距離比較に `sqrMagnitude` を使用しているか
- [ ] `Debug.Log` が `#if UNITY_EDITOR` で囲まれているか（リリースビルド除外）
