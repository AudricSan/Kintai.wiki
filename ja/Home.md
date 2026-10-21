# Kintai Wiki

🌐 [English](../Home) · [Français](../fr/Home) · **日本語**

Kintaiは、複数店舗を展開する企業向けのシフト管理アプリケーションです（シフト計画、打刻、休暇、シフト交換、日報、給与概算）。カスタムのPHP 8.3 MVCフレームワーク上で動作し — Laravelでも、Symfonyでもありません — ORMとしては `illuminate/database`（Eloquent）のみを使用し、フロントエンドはビルド不要のモジュール化されたバニラCSS/JSによるサーバーサイドレンダリングです。

このwikiは、本プロジェクトの運用・機能面での完全なリファレンスです：デプロイ方法、ドメインの概念、オーナー／マネージャー／従業員としての各機能の使い方、そして完全なREST APIを網羅します。

## はじめに
- [インストール](Installation) — Webインストーラー、CLIプロビジョナー、マイグレーション
- [デプロイ](Deployment) — 設定ファイル、環境変数

## コンセプトとアーキテクチャ
- [プロダクトビジョン](Product-Vision)
- [ビジネスモデル](Business-Model)
- [アーキテクチャ](Architecture)
- [データベース戦略](Database-Strategy)
- [マルチテナンシー](Multi-Tenancy)
- [セキュリティ概要](Security-Overview)
- [リリース手順](Releasing-a-Version)

## ユーザーガイド
- [店舗の管理](Managing-Stores)
- [従業員の管理](Managing-Employees)
- [シフト計画](Shift-Scheduling)
- [オープンシフトとシフト交換](Open-Shifts-and-Swaps)
- [勤務可能時間と休暇](Availability-and-Time-Off)
- [打刻と給与](Time-Clock-and-Payroll)
- [日報と人事書類](Daily-Reports-and-HR-Documents)
- [メッセージング](Messaging)
- [通知とフィードバック](Notifications-and-Feedback)
- [iCal連携と店舗写真](iCal-and-Store-Photos)
- [活動ログと設定](Activity-Log-and-Settings)
- [バックアップとアップデート](Backups-and-Updates)

## リファレンス
- [APIリファレンス](API-Reference)
- [コントリビュート](Contributing)

## プロジェクトリンク
- [ソースコード](https://github.com/AudricSan/Kintai)
- [変更履歴](https://github.com/AudricSan/Kintai/blob/main/CHANGELOG.md)
- [問題を報告](https://github.com/AudricSan/Kintai/issues)
