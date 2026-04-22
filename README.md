<div align="center">

# SOFTBANK HACKATHON 2025 FINAL

> <h3>🎯 テーマ</h3>
> <h3>"Run Your Functions Instantly over HTTP"</h3>
> EC2 / Compute Engine 上で実現する次世代 Serverless プラットフォーム

<img src="https://github.com/user-attachments/assets/8e0aef75-7f7f-4a87-995f-57fb19f9719a" width="80%">

</div>

---

## このリポジトリについて

このリポジトリは、SoftBank Hackathon 2025 Final にて開発したチームプロジェクトを日本語で紹介するための README です。  
ソースコード本体および関連実装は、以下の GitHub Organization にて公開されています。

- 元のリポジトリ一覧: https://github.com/orgs/sh-final-blue/repositories

---

## チーム構成

<table align="center" style="table-layout: fixed; width: 100%;">
  <tr>
    <td><img width="150" alt="최우수상-정호원" src="https://avatars.githubusercontent.com/u/76539118?v=4" /></td>
    <td><img width="150" alt="최우수상-최성우" src="https://avatars.githubusercontent.com/u/159869978?v=4" /></td>
    <td><img width="150" alt="최우수상-조현민" src="https://avatars.githubusercontent.com/u/120346964?v=4" /></td>
    <td><img width="150" alt="최우수상-조영빈" src="https://avatars.githubusercontent.com/u/150050751?v=4" /></td>
    <td><img width="150" alt="최우수상-이재준" src="https://avatars.githubusercontent.com/u/67398119?v=4" /></td>
  </tr>
  <tr>
    <td><a href="https://github.com/ONE0x393"><b>Howon Jeong</b></a><br><sub>DevOps</sub></td>
    <td><a href="https://github.com/sungwoocse"><b>Sungwoo Choi</b></a><br><sub>Fullstack</sub></td>
    <td><a href="https://github.com/galaxyhm"><b>Hyeonmin Cho</b></a><br><sub>Infra</sub></td>
    <td><a href="https://github.com/Joyeongbinnn"><b>Yeongbin Jo</b></a><br><sub>Infra</sub></td>
    <td><a href="https://github.com/LeeJaeJun-A"><b>Jaejun Lee</b></a><br><sub>Monitoring</sub></td>
  </tr>
</table>

</br></br>

---

## 🛠️ 技術スタック

<table align="center" style="table-layout: fixed; width="100%">
  <tr>
    <td width="150" align="center"><b>Infrastructure</b></td>
    <td>
      <img src="https://img.shields.io/badge/AWS-%23232F3E.svg?style=flat-square&logo=amazon-aws&logoColor=white"/>
      <img src="https://img.shields.io/badge/Kubernetes-%23326ce5.svg?style=flat-square&logo=kubernetes&logoColor=white"/>
      <img src="https://img.shields.io/badge/kOps-%23326ce5.svg?style=flat-square&logo=kubernetes&logoColor=white"/>
      <img src="https://img.shields.io/badge/Terraform-%235835CC.svg?style=flat-square&logo=terraform&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>WASM Build</b></td>
    <td>
      <img src="https://img.shields.io/badge/SpinKube-654FF0?style=flat-square&logo=webassembly&logoColor=white"/>
      <img src="https://img.shields.io/badge/mypy-3670A0?style=flat-square&logo=python&logoColor=ffdd54"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Back-End</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54"/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Front-End</b></td>
    <td>
      <img src="https://img.shields.io/badge/React-%2320232a.svg?style=flat-square&logo=react&logoColor=%2361DAFB"/>
      <img src="https://img.shields.io/badge/node.js-6DA55F?style=flat-square&logo=node.js&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>CI/CD</b></td>
    <td>
      <img src="https://img.shields.io/badge/Github%20Actions-%232671E5.svg?style=flat-square&logo=githubactions&logoColor=white"/>
      <img src="https://img.shields.io/badge/ArgoCD-%23EF7B4D.svg?style=flat-square&logo=argo&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Monitoring</b></td>
    <td>
      <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/>
      <img src="https://img.shields.io/badge/Grafana-%23F46800.svg?style=flat-square&logo=grafana&logoColor=white"/>
      <img src="https://img.shields.io/badge/Loki-E6522C?style=flat-square&logo=grafana&logoColor=white"/>
      <img src="https://img.shields.io/badge/Promtail-E6522C?style=flat-square&logo=grafana&logoColor=white"/>
    </td>
  </tr>
</table>

</br></br>

---

## 🚀 プロジェクト概要
> **AWS Lambda のような即時実行性と、Container ベース実行方式に対する高い分離性を意識して設計した、次世代の WASM ベース Serverless プラットフォーム**  

- **プロジェクト期間:** 2025.11.28 - 2025.12.07
- **プロジェクト目標:** 従来の VM / Container ベース FaaS が抱える **Cold Start の遅延** と **セキュリティ上の課題（Container Escape）** を改善すること

<br>

## ✨ 主な特徴

<div align="center">
  <img src="https://github.com/user-attachments/assets/69205483-75cd-4f33-9458-10bc449c2c43" width="60%" alt="Infrastructure Architecture" />
</div>

### 1. Zero Cold Start & Millisecond Execution
- **Problem:** 従来の VM / Container ベース FaaS では、ゲスト OS の起動やライブラリのロードが必要になるため、起動コストが大きく、Cold Start が発生しやすいという課題がありました。
- **Solution:** **WebAssembly（WASM）** を採用することで、コンテナレイヤーを省略しました。重い仮想マシンの起動プロセスを経ず、シンプルなメモリ割り当てのみでコードを実行できる構成とすることで、**Docker Container と比較して 10〜100 倍高速な起動時間**を目指しました。

### 2. Enhanced Security (Memory Sandboxing)
- **Problem:** コンテナ環境はホスト OS およびカーネルを共有するため、侵害時にはホスト側まで影響が及ぶ **Container Escape** のリスクがあります。
- **Solution:** WASM は **メモリサンドボックス（Memory Sandboxing）** 上で実行されます。システムコールへのアクセスを強く制限できるため、高い分離性を持つ実行環境を提供し、悪意あるコード実行や侵害リスクの低減を図りました。

### 3. Native-Grade Performance
- インタプリタ言語とは異なり、WASM は機械語に近いバイナリ形式で実行されるため、ネイティブコードに近い性能が期待できます。特に ARM アーキテクチャとの組み合わせにより、高効率な処理基盤として活用可能です。

<div align="center">
  <img src="https://github.com/user-attachments/assets/eb8a45cb-b44a-439b-b14e-e01aacfbbd04" width="60%" alt="Infrastructure Architecture" />
</div>

<br>

---

## 🏗️ システムアーキテクチャ

### Infrastructure Design
> AWS Cloud 上で Terraform を用いてインフラをプロビジョニングし、**kOps** によって Self-managed Kubernetes クラスタを構築しました。

<div align="center">
  <img src="https://github.com/user-attachments/assets/46457646-89cf-41f2-a084-71348ef53ecd" width="100%" alt="Infrastructure Architecture" />
</div>
<br>

- **High Availability (HA):** 複数の Availability Zone にまたがる Multi-AZ 構成により、システムの可用性を高めました。
- **Cost Optimization:**
    - **ARM Architecture:** コストパフォーマンスに優れた ARM ベースインスタンスを積極的に採用しました。
    - **Spot Instances:** ステートレスな WASM 実行ノードには **Spot Instance** を活用し、コストを大きく削減しました。一方で、管理系ノード（Control Plane）には On-Demand インスタンスを使用し、安定性を確保しました。
    - **CloudFront:** 静的リソースをキャッシュすることで、トラフィックコストの最適化を図りました。
- **Scalability:** WASM Build ノードと Function 実行ノードを分離し、API 側のボトルネックを回避するとともに、Function ノードのみを独立して Auto Scaling できる構成にしました。

</br>

---

## 🔄 サービスフロー

### 1. Function Creation & Deploy
ユーザーがコードを提出すると、以下のパイプラインを経てデプロイされます。

<div align="center">
  <img src="https://github.com/user-attachments/assets/72a4176e-3968-4b52-a0ae-a7186736d175" width="80%" alt="Function Creation Flow" />
</div>

1. **Code Validation:** `mypy` などを用いて、コード文法および型を検証します。
2. **WASM Build:** 検証済みコードを `spin build` プロセスによって WASM バイナリへビルドします。
3. **OCI Registry Push:** ビルド済みアーティファクトを OCI 互換レジストリへ Push し、実行待機状態にします。

<br>

### 2. Function Execution
WASM ランタイムを通じて Function が即時実行される流れです。

<div align="center">
  <img src="https://github.com/user-attachments/assets/77d02de9-c359-44f5-80fa-3633db9531b7" width="80%" alt="Function Execution Flow" />
</div>

1. **Request:** クライアントが HTTP リクエストを通じて Function を呼び出します。
2. **SpinKube Execution:** Kubernetes 上の **SpinKube** が OCI Registry から WASM モジュールを Fetch します。
3. **Instant Run:** コンテナの起動を挟まず、サンドボックス環境上で Function が即時実行され、結果が返却されます。

</br>

---

## 📊 監視・可観測性

- **Tools:** Prometheus, Grafana, Loki, Promtail
- **Implementation:** 各実行 Function ごとのリソース使用量とログをリアルタイムに収集・可視化できるダッシュボードを構築しました。コード作成から実行、監視までを一貫して確認できる、エンドツーエンドの Serverless パイプラインを可視化しています。

<br>

---

## 🔮 今後の改善案

現在実装されている機能に加え、より高度な Serverless プラットフォームへ発展させるため、以下の改善を検討しています。

- **Event-Driven Scaling (KEDA):** 現在の CPU 使用率ベース HPA から発展させ、**KEDA（Kubernetes Event-driven Autoscaling）** を導入することで、実際のリクエスト量に応じて 0 から N まできめ細かくスケールする構成を目指します。
- **Advanced Observability:** **OpenTelemetry** および **Grafana Tempo** を導入し、分散トレーシング環境を構築することで、各 Function の呼び出しフローやボトルネック箇所をより詳細に追跡できる分析基盤を整備する予定です。

---

## 関連リポジトリ

ソースコードおよび各実装リポジトリは、以下の GitHub Organization にて公開されています。

- https://github.com/orgs/sh-final-blue/repositories
