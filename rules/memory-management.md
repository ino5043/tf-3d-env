# Memory Management

Unity のメモリ管理に関する必須ルール。GC Alloc 削減、オブジェクトプーリング、Addressables 活用を徹底する。

実装例（GC Alloc 削減の BAD / GOOD、`ObjectPool<T>` と Generic Pool、Addressables のロードと Release、リーク対策、メモリ監視）は `~/.claude/skills/unity-memory-management/examples.md` にある。GC スパイク、メモリリーク、メモリ上限の超過に対処するときに読む。

---

## 1. プラットフォーム別メモリ上限

| プラットフォーム | アプリ上限目安 | Texture Memory | Mesh Memory | Audio Memory |
|----------------|---------------|----------------|-------------|-------------|
| PC High | ~8 GB | ~4 GB | ~1 GB | ~512 MB |
| PC Low | ~4 GB | ~1 GB | ~512 MB | ~256 MB |
| Mobile (iOS) | ~1.4 GB | ~400 MB | ~128 MB | ~64 MB |
| Mobile (Android Low) | ~800 MB | ~256 MB | ~64 MB | ~32 MB |
| VR (Quest 2/3) | ~2 GB | ~512 MB | ~256 MB | ~128 MB |

**注意:** iOS では OS がメモリ不足アプリを即座に KILL する。上限の 80% 以下を目標にする。

## 2. GC Alloc 削減

毎フレーム GC Alloc が発生する危険パターンと対策。

| パターン | Alloc 量 | 対策 |
|---------|---------|------|
| `string` 結合（`+`） | 結合ごとに新規 string | `StringBuilder` / `string.Format` / 補間式の限定使用 |
| `LINQ`（`.Where()`, `.Select()`） | Iterator + Delegate | `for` / `foreach` ループに置換 |
| `lambda` / クロージャ | Delegate 生成 | キャッシュまたは static lambda |
| `boxing`（struct → object） | 型変換ごとに | ジェネリック、`IEquatable<T>` 実装 |
| `GetComponent<T>()` 毎フレーム | 検索結果の object | `Awake()` でキャッシュ |
| `new List<T>()` 毎フレーム | List 生成 | フィールドに保持して `.Clear()` |
| `foreach` on `Dictionary` | Enumerator（Unity 旧版） | Unity 2020+ で修正済み |

| 追加の対策 | 内容 |
|-----------|------|
| バッファの再利用 | `StringBuilder`、`List<T>`、結果用の配列は `readonly` フィールドに持ち、毎フレーム `Clear()` して使い回す |
| NonAlloc API | `Physics.RaycastNonAlloc` など、結果を既存の配列に書く API を使う |
| TextMeshPro | `SetText(StringBuilder)` で string を作らずに表示を更新する |
| `Span<T>` + `stackalloc`（Unity 2021.2+） | 小さな一時配列は、配列を `new` して返す代わりにスタックに確保する |

## 3. オブジェクトプーリング

頻繁に生成 / 破棄するオブジェクトにはプーリングを適用する。

| 方式 | 対象 | 要点 |
|------|------|------|
| `UnityEngine.Pool.ObjectPool<T>` | Unity 2021+ | `defaultCapacity` と `maxSize` を指定する。取得時に `SetActive(true)`、返却時に `SetActive(false)` とする |
| Generic Pool（自作） | Unity 2020 以前 | 利用可能なインスタンスと使用中のインスタンスを分けて管理し、起動時にウォームアップする |

## 4. Addressables によるメモリ管理

- ロードしたハンドルは、必ず Release する（参照カウントで管理される）。Release しないと、アセットのメモリは解放されない。
- `Addressables.InstantiateAsync` で生成したものは `Addressables.ReleaseInstance` で、`LoadAssetAsync` で得たハンドルは `Addressables.Release` で解放する。
- MonoBehaviour が持つハンドルは、`OnDestroy` でも必ず Release する。Release の前に `handle.IsValid()` を確認する。
- ロードの成否は `handle.Status == AsyncOperationStatus.Succeeded` で確認する。失敗時・例外時は、ハンドルを Release してから例外を投げ直す。

## 5. テクスチャメモリ管理

| 設定 | PC | Mobile | VR |
|------|-----|--------|-----|
| Max Size | 4096 | 1024〜2048 | 2048 |
| Compression | BC7 / DXT5 | ASTC 6x6 | ASTC 6x6 |
| Mipmap | ON | ON（UI 以外） | ON |
| Streaming | ON | ON | ON |
| sRGB | ON（カラー）/ OFF（データ） | 同左 | 同左 |

ランタイムのメモリが 4 MB 以上のテクスチャは巨大テクスチャとして検出し、必要性を確認する。

## 6. メモリリーク検出パターン

| リークパターン | 原因 | 検出方法 | 対策 |
|--------------|------|---------|------|
| Addressables 未 Release | `Addressables.Release()` 忘れ | Event Viewer でカウント確認 | `OnDestroy` で必ず Release |
| イベント購読解除忘れ | `+=` したが `-=` しない | Memory Profiler で参照追跡 | `OnDisable` / `OnDestroy` で解除 |
| Coroutine の無限ループ | `while(true)` が止まらない | Profiler で Coroutine 数監視 | `StopCoroutine` / Token パターン |
| Texture の未解放 | `new Texture2D()` して Destroy しない | Memory Profiler | `Destroy(texture)` 明示呼び出し |
| Static 参照 | static フィールドに MonoBehaviour 保持 | Memory Profiler | WeakReference / イベント方式 |

イベントの購読と解除は対称にする（`OnEnable` で `+=`、`OnDisable` で `-=`）。

## 7. プロファイリングツール

Memory Profiler パッケージ（Package Manager > Unity Registry > Memory Profiler、Window > Analysis > Memory Profiler）を使う。

| 機能 | 用途 |
|------|------|
| Tree Map | メモリ消費の全体像を視覚化 |
| Table View | オブジェクトタイプ別のメモリ使用量 |
| Snapshot Comparison | 2 時点のスナップショット差分（リーク検出） |
| Reference Graph | 特定オブジェクトの参照チェーン |

ランタイムでは、`Profiler.GetTotalAllocatedMemoryLong()`、`Profiler.GetTotalReservedMemoryLong()`、`GC.GetTotalMemory(false)` を一定間隔で確認し、閾値を超えたら警告を出す。

---

## チェックリスト

### コーディング時
- [ ] `Update()` 内で GC Alloc が発生していないか（Profiler で確認）
- [ ] `new List<T>()` / `new Dictionary<,>()` を毎フレーム生成していないか
- [ ] LINQ を Update ループ内で使用していないか
- [ ] string 結合に `StringBuilder` を使用しているか
- [ ] `Physics.RaycastNonAlloc` 等の NonAlloc API を使用しているか

### オブジェクト管理
- [ ] 頻繁に生成/破棄するオブジェクトにプーリングを適用したか
- [ ] Addressables の `Release()` を `OnDestroy()` で呼んでいるか
- [ ] イベント購読 (`+=`) に対応する解除 (`-=`) があるか
- [ ] `new Texture2D()` / `new Mesh()` に対応する `Destroy()` があるか

### テクスチャ管理
- [ ] テクスチャ圧縮形式がプラットフォームに適切か
- [ ] 不要な Mipmap が OFF になっているか（UI テクスチャ等）
- [ ] テクスチャ Streaming が有効か
- [ ] 4 MB 以上のテクスチャが存在しないか（必要性を確認）

### リリース前
- [ ] Memory Profiler でスナップショットを取り、リーク調査をしたか
- [ ] メモリ使用量がプラットフォーム上限の 80% 以下か
- [ ] GC スパイクが許容範囲内か（フレーム落ちしないか）
