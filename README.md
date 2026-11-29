# FreeRTOS-Kernel-Book 日本語訳

このリポジトリには、FreeRTOS Kernel Book（Mastering the FreeRTOS™ Real Time Kernel - A Hands-On Tutorial Guide）の非公式日本語訳が含まれています。

**[目次から読む](./toc.md)**

## 翻訳について

- 原文: <https://github.com/FreeRTOS/FreeRTOS-Kernel-Book>（翻訳元コミット `ba20b2f`）
- 原著作者: Richard Barry and The FreeRTOS Team / © Amazon.com, Inc. or its affiliates
- 本翻訳は非公式のものであり、Amazon Web Services および FreeRTOS プロジェクトとは関係ありません。内容に食い違いがある場合は原文が優先します。
- 変更内容: 本文、見出し、図表のキャプション、コード中のコメント、目次を英語から日本語に翻訳しました。API 名、マクロ名、コードそのもの、プログラムの出力例は原文のまま残しています。
- 見出しを翻訳したことに合わせて、本の中の節へのリンク（アンカー）を日本語の見出しに張り替えています。

### 主な訳語

| 原語 | 訳語 |
|---|---|
| Running / Ready / Blocked / Suspended（タスクの状態） | 実行状態 / 実行可能状態 / ブロック状態 / サスペンド状態 |
| Dormant / Running（ソフトウェアタイマーの状態） | 休止状態 / 動作状態 |
| pre-empt | 横取りする |
| deferred interrupt processing | 割り込み処理の先送り |
| take / give（セマフォ） | 取得する / 与える |
| one-shot timer / auto-reload timer | ワンショットタイマー / 自動リロードタイマー |
| unblock condition | ブロック解除条件 |
| priority inversion / priority inheritance | 優先度逆転 / 優先度継承 |

### 原文の誤記の扱い

明らかな誤記（関数名・構造体名の綴り、図やリストの番号の食い違い、ビット番号の誤りなど）は、訳文で正しい内容に直しています。原文に残っている「第 TBD 章」のような未確定の参照は、そのままにしています。

## 翻訳状況

| 章 | 状態 |
|---|---|
| ch01 はじめに | 翻訳済み |
| ch02 FreeRTOS カーネルの配布物 | 翻訳済み |
| ch03 ヒープメモリ管理 | 翻訳済み |
| ch04 タスク管理 | 翻訳済み |
| ch05 キュー管理 | 翻訳済み |
| ch06 ソフトウェアタイマー管理 | 翻訳済み |
| ch07 割り込み管理 | 翻訳済み |
| ch08 リソース管理 | 翻訳済み |
| ch09 イベントグループ | 翻訳済み |
| ch10 タスク通知 | 翻訳済み |
| ch11 低消費電力のサポート | 翻訳済み |
| ch12 開発者向けサポート | 翻訳済み |
| ch13 トラブルシューティング | 翻訳済み |
| 目次・略語一覧 | 翻訳済み |

CONTRIBUTING.md、SECURITY.md、著作権表示（copyright.md）、献辞（dedication.md）は原文のままです。

## ライセンス

本文（およびその翻訳）は原文と同じ [Creative Commons Attribution-ShareAlike 4.0 International License](./LICENSE) で提供されます。サンプルコードは原文と同じ修正 MIT ライセンス（[LICENSE-SAMPLECODE](./LICENSE-SAMPLECODE)）で提供されます。
