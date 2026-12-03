# 「iStanding」

<p align="center">
  <img src="https://github.com/user-attachments/assets/81be41f9-31b3-46e7-8f55-32b0193c19cd" alt="iStanding OGP" width="600">
</p>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=ruby,rails,js,supabase,tailwind,githubactions,docker" />
  </a>
</p>

## サービス概要

iStanding（アイ・スタンディング）は、デスクワーカーの「座りすぎ」を防ぎ、健康習慣をゲーム感覚で無理なく継続できるリマインダータイマーアプリです。
医学的根拠に基づいた通知タイミングと、理学療法士の知見を詰め込んだ効果的な運動提案によって、ユーザーの健康を強力にサポートします。

* **サービスURL:** https://istanding.jp
* **ゲストログイン機能搭載:** アカウント作成なしで即座に体験可能です。

---

## 👨‍⚕️ 開発背景と解決したい課題

### 背景（原体験）
理学療法士として整形外科の臨床で働く中で、腰痛や首の激しい痛みを訴える多くの患者様から「デスクワークで一日中座りっぱなしです」という声を何度も耳にしてきました。実は日本人の座位時間は世界トップレベルであり、WHOや厚生労働省も座りすぎによる肥満、心筋梗塞、脳梗塞、ヘルニア、糖尿病などの重大なリスクを警告しています。

### 課題
0次医療（予防医療）の推進が叫ばれる今、最も必要なのは**「リスクはわかっているけれど行動できない」を「自然とできる」に変えること**です。多くの方が座りすぎの害を知りながらも、「仕事に集中すると忘れる」「何をしたらいいかわからない」「面倒くさい」という理由で行動に移せていません。

### 解決アプローチ
本アプリは、受動的に届くプッシュ通知で強制的に「忘れる」を防止し、その場で1分あれば実践できる理学療法士監修の運動をランダムに提案します。さらに、座りすぎると体力が減る「HPシステム」を導入することで、「つい休憩したくなる」ゲーミフィケーション要素を持たせ、行動変容のハードルを極限まで下げました。

**💡 医学的参考文献**：
- [Sitting Time and All-Cause Mortality Risk in 222,497 Australian Adults](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/1108810)
- [Sedentary time and its association with risk for disease incidence, mortality, and hospitalization in adults](https://pubmed.ncbi.nlm.nih.gov/21767731/)

---
## 👤 ユーザー層について

**メインターゲット**：デスクワークが多い 20〜40 代の会社員・フリーランス

* 1日8時間以上座って仕事をする人が多く、座りすぎによる健康リスクが高い。
* 仕事に集中すると立ち上がることを忘れがちで、客観的なアラートが必要。
* スマートフォンやPCを常時使用しているため、アプリの導入・利用ハードルが低い。
* 健康意識が高まる年代で、予防的な健康管理に関心がある。
* X（旧 Twitter）などのSNSを日常的に使用しており、達成実績のシェアによるモチベーション維持が期待できる。

---

## 🔥 サービスの推しポイント（他アプリとの差別化）

* **「ストレッチ」ではなく「座位時間の削減」にフォーカス**
  特定の運動を強制せず、立ち作業や家事、散歩などユーザーのライフスタイルに合わせた柔軟な休憩方法（自由運動）も分単位で正確に記録・管理できます。
* **行動変容を可視化する「草（ヒートマップ）」とストリーク**
  日々の運動継続をエンジニアに馴染み深い「草（ヒートマップ）」や連続継続日数としてダッシュボードに反映。小さな成功体験を積み重ねられます。
* **一目でヤバさが伝わる「HPゲージ」**
  座り続けた時間に応じてユーザーのHPがリアルタイムで減少する「ダメージシステム」を搭載。「今すぐ運動して回復しなきゃ！」という自発的な動機付けを促します。

---

## ✨ ユーザーの利用イメージ

1. **作業開始**
   * 作業前にタイマー（30分 / 45分 / 60分 / 90分など）を選択してスタート。
2. **通知（受動的なリマインド）**
   * バックグラウンド状態やブラウザを閉じている状態でも、時間になるとプッシュ通知が届きます。
3. **休憩・運動の実践**
   * 通知をクリックすると、理学療法士が監修した最適な運動メニューが3つランダムに提案されます。
4. **記録・回復**
   * 運動を完了するとHPが回復し、今日の総座位時間や運動回数の統計グラフ、およびカレンダーへ即座に反映されます。

---

## 📝 機能一覧

* **マルチチャネルユーザー認証基盤:** メールアドレスによる通常の登録・ログイン（Devise）に加え、**Google OAuth 2.0（OmniAuth）を用いたSNSサインイン**、およびデータの残らないゲストログインに対応。
* **座位時間アラート機能（Web Push）:** Web Push API ＋ Service Worker を活用し、ブラウザのバックグラウンド環境やタブを閉じている状態でもOSレイヤーで確実に届くプッシュ通知基盤。
* **PWA（Progressive Web Apps）対応:** スマートフォンやPCのホーム画面へのアプリ追加（インストール）に対応し、ネイティブアプリに近いUXを提供。
* **運動提案モーダル:** 理学療法士監修の運動（ストレッチ・トレーニング等）を3つランダム提案する動的UI（Hotwire/Stimulus）。自由運動（散歩や立ち作業など）を分単位で記録するカスタムログ機能。
* **データビジュアライゼーション:** 週次・月次の総座位時間および運動回数の統計グラフ表示（Chartkick + Chart.js）による行動変容の可視化。
* **ロールベースの権限管理と管理者機能（admin専用CRUD）:** Punditを用いた認可コントロールを実装。管理者権限（adminフラグ）を持つユーザー専用の管理画面を構築し、アプリに表示する運動メニューの追加・編集・表示切り替え（activeフラグ制御）をブラウザ上から操作可能。

---

## 🛠️ 機能紹介

| タイマーセット |
| :---: | 
| <img width=100% alt="タイマーセット画面" src="https://github.com/user-attachments/assets/760fc3cd-f30c-4b16-961d-d3c55115a312" /> |
| <p align="left">任意の時間を選択してタイマーをスタートします。Push通知だけでなく終了時の通知音の有無も選択可能です。</p> |
<br>

| モーダル表示 |
| :---: | 
| <img width=100% alt="運動提案モーダル画面" src="https://github.com/user-attachments/assets/e2420974-5a6d-4a01-89fe-e8f07e0dcefa" /> |
| <p align="left">時間になるとモーダルが表示され、ランダムに運動を提案します。自分で自由に内容を決めて記録することも可能です。</p> |
<br>

| Push通知イメージ |
| :---: | 
| <img width=100% alt="Push通知イメージ" src="https://github.com/user-attachments/assets/891eb417-ba24-452c-8a16-1cfaf0e1c901" /> |
| <p align="left">アプリ画面が非アクティブやブラウザを閉じている状態でも、プッシュ通知が休憩時間を教えてくれます。</p> |
<br>

| 運動画面 |
| :---: | 
| <img width=100% alt="運動詳細画面" src="https://github.com/user-attachments/assets/a97cbace-dd8a-4ffb-bb18-5d14995a4a84" /> |
| <p align="left">専門的な知見に基づいた効果的な運動をイラスト付きで解説しています。完了することで座りすぎのダメージ（HP）が回復します。</p> |
<br>

| 履歴画面 |
| :---: | 
| <img width=100% alt="ダッシュボード・履歴画面" src="https://github.com/user-attachments/assets/4707841d-0f4d-4a46-a72e-2bbfac29da97" /> |
| <p align="left">運動履歴はGitHubの草（ヒートマップ）を模しており、視覚的に継続を促します。日別・週別・月別での活動グラフも確認できます。</p> |
<br>

---

## 🛠️ 技術スタック

| カテゴリ　　　  　 | 技術 | 採用理由・選定理由 |
| :--- | :--- | :--- |
| バックエンド | **Ruby on Rails 8.1 / Ruby 4.0** | PWA対応など、Rails 8系の最新機能を積極的に取り入れ、インフラ構成をシンプルに保つため。 |
| フロントエンド | **Hotwire (Turbo + Stimulus)** | リアルタイムなタイマーカウントダウンや、画面遷移を伴わないシームレスな運動提案モーダル表示を、SPA的な高いUXでシンプルに実装するため。 |
| フロントエンド | **Tailwind CSS v4.0** | 高速なスタイリングとモダンで直感的なUI（アニメーション等）を効率的に実現するため。 |
| データベース | **Supabase (PostgreSQL)** | 無料枠のコンピュート時間の上限リスクを考慮し、本番環境でも高いパフォーマンス、可用性、および容量の安定性を維持できる外部PostgreSQL基盤として選定。 |
| 認証 | **Devise / Devise-i18n** | 標準的なメールアドレス認証、およびOmniAuthを用いたGoogle OAuth 2.0認証を安全かつ迅速に統合するため。 |
| インフラ | **Render** | 個人開発におけるホスティングサービスとして設定がシンプルであり、無料枠の範囲内でWebプロセスに非同期ジョブを同居させたスマートな運用が可能であるため。 |
| 画像管理 | **Cloudinary** | 理学療法士が監修した運動メニューの解説画像を、配信最適化（CDN）および軽量な容量でセキュアに管理・サーブするため。 |
| 通知基盤 | **Web Push API / web-push** | ブラウザやタブを閉じている状態のデスクワーカーに対しても、非同期で確実に「休憩のサイン」を届けるためのプッシュ通知基盤を構築するため。 |
| 非同期ジョブ管理 | **GoodJob** | 💡**インフラの最適化:** データベース負荷とRenderのメモリ512MB制限を考慮し、PostgreSQLベースのバックグラウンドジョブミドルウェアであるGoodJobを採用。Webプロセス内にスレッドとして内包（インプロセス常駐）させることで、メモリ消費量を劇的に節約しつつ、PostgreSQLの `LISTEN/NOTIFY` 機能による無駄のない超軽量なリアルタイム遅延配信（プッシュ型監視）を実現。 |
| グラフ可視化 | **Chartkick / Chart.js** | 週次・月次の総座位時間や運動回数の推移を、ユーザーが直感的に「行動変容」として実感できるよう美しいグラフで描画するため。 |
| テスト | **RSpec / FactoryBot** | モデル、ポリシークラス（Punditによる権限管理）、およびシステムの統合的な振る舞い（System Spec）の品質を担保するため。 |

---

## **画面遷移図**

画面遷移図[Figma](https://www.figma.com/design/JKk9gF7VlIXwZ6NmctJhtm/iStandiing?node-id=3-9&t=kKzcKVxdmVC17r2o-1)

## **ER 図**

```mermaid
erDiagram
    users {
        bigint id PK
        string username
        string email
        string encrypted_password
        string endpoint
        string p256dh
        string auth
        string reset_password_token
        string provider
        string uid
        boolean admin
        integer hp
        datetime reset_password_sent_at
        datetime remember_created_at
        datetime created_at
        datetime updated_at
    }

    sitting_sessions {
        bigint id PK
        bigint user_id FK
        integer duration
        integer status
        datetime start_at
        datetime notify_at
        boolean notified
        datetime created_at
        datetime updated_at
    }

    exercises {
        bigint id PK
        string name
        text benefits
        text instructions
        integer category
        string cloudinary_public_id
        datetime created_at
        datetime updated_at
    }

    activity_logs {
        bigint id PK
        bigint user_id FK
        bigint exercise_id FK
        bigint sitting_session_id FK
        datetime created_at
        datetime updated_at
    }

    users ||--o{ sitting_sessions : "has many"
    users ||--o{ activity_logs : "has many"
    sitting_sessions ||--o{ activity_logs : "has many"
    exercises ||--o{ activity_logs : "has many"
```
