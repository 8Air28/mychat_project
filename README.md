# Django Channels リアルタイムチャットアプリ

## 📌 概要

Django + Channels + WebSocket を用いて作成した、**リアルタイム双方向通信が可能なチャットアプリケーション**です。

ブラウザを複数開くことで、同一ルーム内のユーザー同士が**即時にメッセージを共有**できます。

---

## 🎯 制作目的

- Django の基本構造（URL / View / Template）の理解
- HTTP 通信と WebSocket 通信の違いを実装レベルで理解する
- Channels・ASGI・Daphne を用いたリアルタイム処理の習得
- 採用担当者に「バックエンドの理解力」を伝えるポートフォリオ作成

---

## 🛠 使用技術

| 分類             | 技術              |
| ---------------- | ----------------- |
| 言語             | Python 3.12       |
| フレームワーク   | Django 6.0        |
| リアルタイム通信 | Django Channels   |
| ASGI サーバ      | Daphne            |
| フロント         | HTML / JavaScript |
| DB               | SQLite3           |

---

## ✨ 主な機能

- チャットルーム機能（URL ごとに部屋を分離）
- WebSocket を用いたリアルタイムメッセージ送受信
- ユーザー名入力（未入力時は Anonymous）
- 複数ブラウザ間での即時同期

---

## 📂 ディレクトリ構成（抜粋）

```
mychat_project/
├─ mychat/
│  ├─ asgi.py
│  ├─ settings.py
│  ├─ urls.py
│  └─ wsgi.py
├─ chat/
│  ├─ consumers.py
│  ├─ routing.py
│  ├─ urls.py
│  └─ templates/
│     └─ chat/
│        └─ room.html
├─ manage.py
└─ venv/
```

---

## 🚀 起動方法

### 1️⃣ 仮想環境を有効化

```bash
venv\Scripts\activate
```

### 2️⃣ 依存パッケージをインストール

```bash
pip install django channels daphne
```

### 3️⃣ マイグレーション

```bash
python manage.py migrate
```

### 4️⃣ ASGI サーバを起動（重要）

```bash
daphne mychat.asgi:application
```

※ `runserver` では WebSocket が動作しないため、Daphne を使用しています。

---

## 🌐 アクセス方法

ブラウザで以下にアクセス：

```
http://127.0.0.1:8000/chat/testroom/
```

- Edge / Chrome など複数ブラウザで同時に開くと挙動を確認できます

---

## 💡 工夫した点・学んだこと

- HTTP(WSGI) と WebSocket(ASGI) の役割の違いを理解
- Channels の routing / consumer 構造の理解
- `runserver` と `daphne` の使い分け
- WebSocket 404 エラーの原因切り分け
- リアルタイム処理におけるイベント駆動設計

---

## 🔮 今後の改善案

- 入室・退室メッセージの表示
- メッセージ送信時刻の追加
- ユーザー認証（ログイン機能）
- Redis を用いた本番向け Channel Layer
- AWS へのデプロイ

---

## 👤 作者

- 独学で Python / Django / AWS を学習
- バックエンドエンジニア志望

---

## 📎 補足

このアプリは学習目的で作成したものであり、
**リアルタイム通信の理解と設計力を重視**しています。
