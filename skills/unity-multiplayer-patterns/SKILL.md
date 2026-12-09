---
name: unity-multiplayer-patterns
description: Unity Netcode for GameObjects examples - NetworkManager setup, NetworkVariable permissions, server-authoritative movement, client-side prediction and reconciliation, Lobby heartbeat, Relay setup and ServerRpc/ClientRpc patterns. Use when designing, implementing or reviewing multiplayer features.
---

# Unity マルチプレイヤー パターン

Netcode for GameObjects によるマルチプレイヤー実装（同期、権限モデル、遅延補償）のコード例。

常時読み込まれるルール `.claude/rules/multiplayer-patterns.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/multiplayer-patterns.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. マルチプレイヤーを扱わないプロジェクトでは、このスキルを読む必要はない

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | Netcode for GameObjects 基本設計（構成図、NetworkManager セットアップ） |
| 2 | 同期パターン比較（State Sync vs RPC、使い分けフロー） |
| 3 | NetworkVariable の使い方（権限、コールバック、INetworkSerializable） |
| 4 | 権限モデル（比較表、Server Authoritative の実装） |
| 5 | 遅延補償パターン（Client-Side Prediction と Reconciliation） |
| 6 | ロビーシステム設計（作成、参加、検索、ハートビート） |
| 7 | Relay / Transport Layer 選択（比較表、Relay セットアップ） |
| 8 | RPC パターン（ServerRpc での検証、ClientRpc） |
| 末尾 | チェックリスト（ルールと同じ内容） |
