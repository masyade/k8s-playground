# k8s / oc Playground

ブラウザだけで動く、Kubernetes / OpenShift（OKD）の学習用シミュレータです。
`k8s-oc-playground.html` を開くだけで使えます。サーバーやインストールは不要です。

A browser-based simulator for learning Kubernetes and OpenShift/OKD. Open the HTML file; no server or installation is needed.

## 目的 / Purpose

AI プログラミング学習および OKD / Kubernetes (k8s) の学習を目的とした、個人の教育用プロジェクトです。

## 使い方 / Usage

1. HTML ファイルをブラウザで開きます。
2. 画面のターミナルに `oc get pods` や `kubectl apply -f web.yaml` などを入力します。
3. 「学習マニュアル」と「障害ドリル」で練習できます。

## 注意 / Important notes

- **擬似環境です。** 実際の OKD / Kubernetes と出力や挙動が異なる場合があります。本番環境の操作や判断には使用しないでください。
- **AI を利用しています。** コードの生成と設計に AI アシスタントを利用しています。
- **表示文言について。** エラーメッセージやコマンドの説明文は、Kubernetes / oc の出力を模倣した短い文言です。ヘルプ文は独自に書き直しています。
- **第三者コードについて。** ライセンススキャン（ScanCode Toolkit）と、いくつかの npm パッケージとの類似度検査を実施しましたが、第三者コードが含まれていないことを保証するものではありません。

## ライセンス / License

Apache License 2.0（Copyright 2026 Masaki Hatada (GitHub: masyade)）。詳細は `LICENSE` を参照してください。

## 免責事項 / Disclaimer

本ソフトウェアは "AS IS"（無保証）で提供されます。利用によって生じたいかなる損害についても、作者は責任を負いません。

This software is provided "AS IS", without warranty of any kind. The author is not liable for any damages arising from its use.

## 商標 / Trademarks

非公式ツールです。Kubernetes は The Linux Foundation、OpenShift / OKD は Red Hat, Inc. の商標であり、本ツールはこれらとは無関係です。

This is an unofficial tool. Kubernetes is a trademark of The Linux Foundation. OpenShift and OKD are trademarks of Red Hat, Inc. This project is not affiliated with either of them.
