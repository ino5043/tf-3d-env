# Multiplayer Patterns

Unity Netcode for GameObjects を用いたマルチプレイヤー設計に関する必須ルール。同期パターン、権限モデル、遅延補償を定義する。

実装例（NetworkManager のセットアップ、NetworkVariable、Server Authoritative な移動、Client-Side Prediction、ロビー、Relay、RPC）は `~/.claude/skills/unity-multiplayer-patterns/examples.md` にある。マルチプレイヤー機能を設計・実装・レビューするときに読む。

---

## 1. 基本設計

- Server が Game State の Single Source of Truth を持ち、Authority Logic（検証、アンチチート）を担う。Client は Transport Layer（UTP）経由で Server につながる。
- 起動形態は `StartHost()` / `StartClient()` / `StartServer()`（Dedicated Server）から選ぶ。
- `NetworkManager` の `OnClientConnectedCallback` / `OnClientDisconnectCallback` に登録したコールバックは、`OnDestroy` で解除する。

## 2. 同期パターン

| 項目 | State Sync（NetworkVariable） | RPC（ServerRpc / ClientRpc） |
|------|-----------------------------|-----------------------------|
| 用途 | 継続的な状態同期 | 一時的なアクション・イベント |
| 帯域消費 | 変更時のみ送信（差分） | 呼び出しごとに送信 |
| 新規接続 | 自動的に最新状態を取得 | 受信できない（過去のイベント） |
| 例 | HP, 位置, 装備 | 攻撃, スキル発動, チャット |
| データ方向 | Server → All Clients | Client → Server / Server → Clients |

| 同期するデータ | 使うもの | 例 |
|---------------|---------|-----|
| 常に最新値が必要（状態） | NetworkVariable | HP, 弾数, チーム, 位置 |
| 一度だけ発生するイベント | RPC | 攻撃, ジャンプ, エモート |
| 大量のデータ更新 | Custom Message / NetworkList | インベントリ, リーダーボード |

## 3. NetworkVariable

| 項目 | ルール |
|------|--------|
| 権限 | Read / Write Permission を明示する。書き込みは Server のみが既定。Owner に書き込みを許すのは、プレイヤー入力のように Owner が持つべきデータだけにする |
| 値の変更 | Server だけが書き込める値を変えるメソッドは、先頭で `if (!IsServer) return;` として Server 上でのみ実行する |
| コールバック | `OnValueChanged` は `OnNetworkSpawn` で登録し、`OnNetworkDespawn` で解除する。UI 更新などのクライアント側処理はここで行う |
| カスタム構造体 | `INetworkSerializable` を実装し、`NetworkSerialize` ですべてのフィールドをシリアライズする |

## 4. 権限モデル

| 項目 | Server Authoritative | Client Authoritative |
|------|---------------------|---------------------|
| チート耐性 | 高い（Server が検証） | 低い（Client を信頼） |
| レスポンシブ性 | 低い（RTT 分の遅延） | 高い（即座に反映） |
| 帯域消費 | 中 | 低い |
| サーバー負荷 | 高い | 低い |
| 実装複雑度 | 高い | 低い |
| 推奨用途 | 競技性の高いゲーム | 協力プレイ、カジュアルゲーム |

Server Authoritative の実装は、次の流れにする。

| 役割 | 処理 |
|------|------|
| Owner の Client | 入力だけを ServerRpc で Server に送る（位置は送らない） |
| Server | 入力を検証してから移動を適用し、NetworkVariable（位置・回転）を更新する。不正な入力（正規化した方向ベクトルの大きさが 1.1 を超える等）は警告を記録して破棄する |
| ほかの Client | NetworkVariable の値へ補間（`Lerp` / `Slerp`）して表示する |

## 5. 遅延補償（Client-Side Prediction）

| 手順 | 内容 |
|------|------|
| 1. 入力の取得 | 入力に連番（Sequence）と `DeltaTime` を付ける |
| 2. 予測 | Client 側で即座に適用して表示する |
| 3. 送信 | 入力を未確認キューに保存し、ServerRpc で送る |
| 4. Server | 入力を適用して権威的な位置を更新し、確認した連番と位置を ClientRpc で返す |
| 5. Reconciliation | Owner は確認済みの入力をキューから破棄し、Server の位置から未確認の入力を再適用する |

## 6. ロビーシステム

- Host は、ロビーのハートビート（`SendHeartbeatPingAsync`）を 15 秒間隔で送る。
- ロビー操作の `LobbyServiceException` は捕捉して記録する。
- 検索は、空きスロットのあるロビー（`AvailableSlots > 0`）に絞る。

## 7. Relay / Transport Layer 選択

| Transport | 用途 | NAT 越え | 推奨 |
|-----------|------|---------|------|
| Unity Transport (UTP) | 標準 Transport | 不可（直接接続） | LAN ゲーム |
| Unity Relay | NAT 越え | 可能（リレーサーバー経由） | オンラインゲーム推奨 |
| Steam Networking | Steam プラットフォーム | 可能 | Steam リリース |
| Custom WebSocket | ブラウザ対応 | 可能 | WebGL |

Relay では、Host が Allocation を作って Join Code を発行し、Client はその Join Code で参加する。どちらも Relay の接続情報を `UnityTransport` に設定してから `StartHost()` / `StartClient()` する。

## 8. RPC パターン

| 方向 | 使い方 |
|------|--------|
| Client → Server（`[ServerRpc]`） | アクションの要求。送信者は `ServerRpcParams` の `Receive.SenderClientId` で特定し、Server で検証（攻撃者が生存しているか、攻撃距離が妥当か、クールダウン中でないか）してから適用する。不正な要求は警告を記録して破棄する |
| Server → 全 Client（`[ClientRpc]`） | エフェクト再生など、全員に見せる演出の通知 |
| Server → 特定の Client（`[ClientRpc]` + `ClientRpcParams`） | ダメージ数値など、本人だけに見せる通知 |

メソッド名は `ServerRpc` / `ClientRpc` で終える。ダメージ適用などの状態変更は Server 上でのみ行う。

---

## チェックリスト

### 設計時
- [ ] Server Authoritative か Client Authoritative かを決定したか
- [ ] 各データの同期方式（NetworkVariable vs RPC）を選定したか
- [ ] 競技性の高いゲームなら Server Authoritative を選択しているか
- [ ] ロビーシステムの要件（最大人数、マッチメイキング）を定義したか

### 実装時
- [ ] NetworkVariable に適切な Read/Write Permission を設定したか
- [ ] `OnNetworkSpawn` / `OnNetworkDespawn` でイベント登録/解除をしているか
- [ ] ServerRpc で入力を検証（バリデーション）しているか
- [ ] Client-Side Prediction が必要な箇所に実装したか
- [ ] Relay を設定し、NAT 越えをテストしたか

### テスト時
- [ ] ホスト + 複数クライアントでの動作を確認したか
- [ ] 遅延シミュレーション（Network Simulator）でテストしたか
- [ ] 切断/再接続のハンドリングが実装されているか
- [ ] ロビーのハートビートが正常に送信されているか

### セキュリティ
- [ ] Server 側で全ての重要なゲームロジックを検証しているか
- [ ] 不正な入力（異常な速度、範囲外値）をサーバーで拒否しているか
- [ ] NetworkVariable の Write Permission が適切か（Owner or Server）
