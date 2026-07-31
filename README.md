# StreamNote 配布リポジトリ

[StreamNote](https://streamnote-licensing.kani-ra.workers.dev/) の配布物（Windows 向けインストーラと
自動更新用マニフェスト）を公開するためのリポジトリです。**ソースコードは含まれていません。**

## ダウンロード

インストール手順・動作環境は、公式サイトの
**[ダウンロードページ](https://streamnote-licensing.kani-ra.workers.dev/download)** をご覧ください。

最新版のインストーラは [Releases](../../releases/latest) からも直接取得できます。

## 各リリースの内容

| ファイル | 用途 |
| --- | --- |
| `StreamNote_<version>_x64-setup.exe` | Windows 向けインストーラ（64bit） |
| `StreamNote_<version>_x64-setup.exe.sig` | インストーラの更新署名（アプリが検証に使用） |
| `latest.json` | 自動更新用マニフェスト |

アプリは起動時に `latest.json` を確認し、「設定 → アプリ更新」から更新できます。
更新ファイルは公開鍵（アプリに埋め込み済み）で署名検証されるため、
第三者が差し替えた配布物は適用されません。

## お問い合わせ

不具合の報告・ご質問は、公式サイトの
[お問い合わせフォーム](https://streamnote-licensing.kani-ra.workers.dev/legal/contact) までお願いします。
このリポジトリの Issue は受け付けていません。

---

© 2026 StreamNote
