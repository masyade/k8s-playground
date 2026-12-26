# k8s / oc Playground

![k8s / oc Playground スクリーンショット / Screenshot](screenshot.png)

ブラウザだけで動く、Kubernetes / OpenShift（OKD）の学習用シミュレータです。[`k8s-oc-playground.html`](k8s-oc-playground.html) をブラウザで開くだけで使えます。サーバーやインストールは不要です。

A browser-based simulator for learning Kubernetes and OpenShift (OKD). Open [`k8s-oc-playground.html`](k8s-oc-playground.html) in a browser. No server or installation is needed.

### 目的 (Purpose)

AI プログラミング学習および OKD / Kubernetes の学習を目的とした、個人の教育用プロジェクトです。

A personal educational project for learning AI-assisted programming and OKD / Kubernetes.

### はじめかた (Getting started)

1. [`k8s-oc-playground.html`](k8s-oc-playground.html) をブラウザで開きます。

   Open [`k8s-oc-playground.html`](k8s-oc-playground.html) in your browser.

2. 画面のターミナルに `oc get pods`、`oc describe svc web`、`kubectl apply -f web.yaml` などを入力します。

   Type commands such as `oc get pods`, `oc describe svc web`, or `kubectl apply -f web.yaml` in the terminal.

3. 「マニュアル」と「障害ドリル」で練習できます。

   Practice with the **Manual** and **Fault drills** buttons.

左側の画面にはクラスタの様子（Node、Pod、Service、Route、ボリューム）が表示されます。`curl` を実行すると、リクエストを受けた Pod が光ります。`help` でコマンドの一覧を表示できます。

The left panel shows the cluster: nodes, Pods, Services, Routes, and volumes. Running `curl` lights up the Pod that handled the request. `help` lists the available commands.

### 言語 (Language)

画面の言語はブラウザの言語に従います。ブラウザの言語が日本語以外のときは英語、日本語のときは日本語で表示します。**🌐 EN / JA** ボタンでいつでも切り替えられ、選択はこのブラウザに保存されます。ターミナルの出力、エラー、ボタンの表示文言、学習マニュアル、レッスン、課題、チートシート、About、障害ドリルが翻訳対象です。

The interface follows your browser language. It is shown in English unless the browser language is Japanese, in which case it is shown in Japanese. Use the **🌐 EN / JA** button to switch at any time; the choice is saved in this browser. Terminal output, errors, button labels, the learning manual, lessons, challenges, the cheat sheet, the About dialog, and fault drills are translated.

### 注意 (Notes)

- **通信図の削除表示:** Pod を削除すると通信図に `Deleted` として 30 秒間表示し、その後自動的に図から除去します。これは履歴表示であり、削除済み Pod が Service の Endpoint として通信を継続する意味ではありません。

   **Traffic map:** When a Pod is deleted, the traffic map keeps it as `Deleted` for 30 seconds and then removes it. This is a history display only. A deleted Pod does not keep receiving traffic as a Service endpoint.

- **スクロール位置:** 通信図は再描画されてもスクロール位置を保持します。

   **Scroll position:** The traffic map keeps its scroll position while it refreshes.

- **擬似環境です。** 実際の OKD / Kubernetes と出力や挙動が異なる場合があります。本番環境の操作や判断には使用しないでください。

   **Simulation only.** Output and behavior can differ from a real OKD / Kubernetes cluster. Do not use it for production operations or decisions.

- **AI を利用しています。** コードの生成と設計に AI アシスタントを利用しています。

   **AI assistance.** An AI assistant helped produce the code and design.

- **表示文言について。** エラーメッセージやコマンドの説明文は、Kubernetes / oc の出力を模倣した短い文言です。ヘルプ文は独自に書き直しています。

   **Messages.** Error messages and command descriptions imitate the style of Kubernetes / oc output, but the wording is written independently.

- **第三者コードについて。** ライセンススキャン（ScanCode Toolkit）と、いくつかの npm パッケージとの類似度検査を実施しましたが、第三者コードが含まれていないことを保証するものではありません。

   **Third-party code.** A license scan (ScanCode Toolkit) and similarity checks against some npm packages were run. This does not guarantee that the code contains no third-party material.

### ライセンス (License)

Apache License 2.0（Copyright 2026 Masaki Hatada (GitHub: masyade)）。詳細は `LICENSE` を参照してください。

Apache License 2.0 (Copyright 2026 Masaki Hatada, GitHub: masyade). See `LICENSE`.

### 免責事項 (Disclaimer)

本ソフトウェアは "AS IS"（無保証）で提供されます。利用によって生じたいかなる損害についても、作者は責任を負いません。

This software is provided "AS IS", without warranty of any kind. The author is not liable for any damages arising from its use.

### 商標 (Trademarks)

非公式ツールです。Kubernetes は The Linux Foundation、OpenShift / OKD は Red Hat, Inc. の商標であり、本ツールはこれらとは無関係です。

This is an unofficial tool. Kubernetes is a trademark of The Linux Foundation. OpenShift and OKD are trademarks of Red Hat, Inc. This project is not affiliated with either of them.
