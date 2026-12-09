# Scene Management

Unity のシーン管理に関する必須ルール。シーン分割戦略、Additive Loading、データ受け渡しパターンを定義する。

実装例（Additive Loading、レベル切り替え、ScriptableObject でのデータ共有、ローディング画面、シーン初期化コントローラー、Addressable Scene のロード）は `~/.claude/skills/unity-scene-management/examples.md` にある。シーン構成を設計するとき、シーン遷移を実装・レビューするときに読む。

---

## 1. シーン分割戦略

| 戦略 | 説明 | 適用場面 |
|------|------|---------|
| 機能別 | ゲームプレイ、UI、オーディオ等で分割 | 中〜大規模プロジェクト |
| レベル別 | ステージ / マップごとに 1 シーン | リニアなゲーム進行 |
| レイヤー別 | 地形、建物、エフェクト等レイヤーで分割 | オープンワールド |

推奨シーン構成（`Scenes/` 以下）。

| シーン | 役割 |
|--------|------|
| `SCN_Boot` | 初期化専用（DontDestroyOnLoad 生成） |
| `SCN_Title` / `SCN_Loading` | タイトル画面 / ローディング画面 |
| `Gameplay/SCN_Gameplay_Base` | ゲームプレイ共通（カメラ、UI、マネージャー） |
| `Gameplay/SCN_Level_XX` | レベルデータのみ |
| `UI/SCN_HUD` / `SCN_Pause` / `SCN_Inventory` | ゲーム中 UI / ポーズメニュー / インベントリ画面 |
| `Test/SCN_Test_*` | テスト用（ビルドに含めない） |

| 原則 | 説明 |
|------|------|
| Boot シーンは最小限 | DontDestroyOnLoad マネージャー生成のみ |
| レベルデータとロジックを分離 | Gameplay_Base + Level_XX の Additive Loading |
| UI は独立シーン | 単体テスト可能にする |
| Test シーンはビルド除外 | Build Settings に含めない |

## 2. Additive Scene Loading

| 項目 | ルール |
|------|--------|
| ロード | `SceneManager.LoadSceneAsync(name, LoadSceneMode.Additive)` を使う |
| 進捗 | `operation.progress` は 0〜0.9 がロード、0.9〜1.0 がアクティベーションである。進捗表示は `progress / 0.9` を 0〜1 に丸めて使う |
| アクティブシーン | ロード完了後、追加したシーンを `SceneManager.SetActiveScene` でアクティブにする |
| アンロード | `isLoaded` を確認してから `UnloadSceneAsync` し、完了後に `Resources.UnloadUnusedAssets()` でメモリを解放する |
| 表示タイミング | `allowSceneActivation = false` にして `progress` が 0.9 に達するまで待ち、`true` にしてアクティベーションする |

レベル切り替えは、次の順で行う。

1. ローディング画面を Additive でロードして表示する
2. 現在のレベルをアンロードする
3. Gameplay Base が未ロードならロードする
4. 新レベルを Additive でロードする（`allowSceneActivation = false`）
5. ロード完了後にアクティベーションし、新レベルをアクティブシーンにする
6. ローディング画面をアンロードする

## 3. シーン間データ受け渡し

| パターン | 永続性 | テスト容易性 | 推奨度 | 用途 |
|---------|--------|-------------|--------|------|
| ScriptableObject | シーン間で共有 | 高 | 推奨 | ゲーム設定、プレイヤーステータス |
| DI Container | Scope 制御可能 | 高 | 推奨 | サービス、マネージャー |
| Static クラス | アプリ終了まで | 低 | 限定的 | 簡易なフラグ |
| DontDestroyOnLoad | シーン跨ぎ | 中 | 限定的 | オーディオマネージャー等 |
| PlayerPrefs | ディスク永続 | 低 | 非推奨 | セーブデータ以外には使わない |

ScriptableObject でデータを共有するときは、次を守る。

- ランタイムで変化するデータは `[NonSerialized]` のフィールドに持ち、`OnEnable` で初期値に戻す（Play Mode 終了時のクリーンアップ）。
- 値は private フィールドと読み取り専用プロパティで公開し、変更はメソッド経由で行って、変更イベントを発行する。
- 各シーンのコンポーネントは同じ ScriptableObject を参照し、`OnEnable` でイベントを購読、`OnDisable` で解除する。

## 4. ローディング画面

- フェードイン / フェードアウトを実装する。フェードには `Time.unscaledDeltaTime` を使う。
- 最低表示時間を確保する（ちらつき防止。例では 1 秒）。
- 進捗バーと進捗率（%）を更新する。

## 5. シーンのライフサイクル管理

Additive でロードしたシーンのイベントは、次の順で呼ばれる。

| 段階 | 呼ばれるもの |
|------|-------------|
| `LoadSceneAsync`（Additive） | `Awake()`（全 GameObject）→ `OnEnable()`（有効な GameObject）→ `Start()`（次フレーム） |
| ゲームプレイ中 | `Update()` / `FixedUpdate()` / `LateUpdate()` |
| `UnloadSceneAsync` | `OnDisable()` → `OnDestroy()`（全 GameObject） |
| アンロード後 | `Resources.UnloadUnusedAssets()` でメモリ解放 |

シーン初期化コントローラーを各シーンに 1 つ配置し、初期化（`Start`）と終了処理（`OnDestroy`）を管理する。

## 6. Addressable Scene のロード

- `Addressables.LoadSceneAsync` のハンドル（`AsyncOperationHandle<SceneInstance>`）を保持し、`Status` で成否を確認する。失敗はエラーとして記録する。
- アンロードは、保持したハンドルを `Addressables.UnloadSceneAsync` に渡して行う。事前に `IsValid()` を確認する。
- ローダーの `OnDestroy` でも、有効なハンドルをアンロードする。

---

## チェックリスト

### シーン設計時
- [ ] シーン分割戦略（機能別/レベル別/レイヤー別）を決定したか
- [ ] Boot シーンで DontDestroyOnLoad マネージャーを生成しているか
- [ ] レベルデータとゲームプレイロジックが分離されているか
- [ ] Test シーンが Build Settings から除外されているか

### シーン遷移実装時
- [ ] Additive Loading を使用しているか（Single Loading は極力避ける）
- [ ] ローディング画面でフェードイン/アウトを実装したか
- [ ] シーンアンロード後に `Resources.UnloadUnusedAssets()` を呼んでいるか
- [ ] `allowSceneActivation` で表示タイミングを制御しているか

### データ受け渡し
- [ ] ScriptableObject または DI でシーン間データを共有しているか
- [ ] static 変数の乱用をしていないか
- [ ] PlayerPrefs をセーブデータ以外で使用していないか
- [ ] イベント購読/解除が OnEnable/OnDisable で対称的か

### リリース前
- [ ] シーン遷移時にメモリリークが発生していないか（Memory Profiler）
- [ ] ロード時間がプラットフォーム要件を満たしているか
- [ ] 全シーン遷移パスをテストしたか（往復含む）
