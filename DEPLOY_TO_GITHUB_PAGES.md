# KIZUNA PWA GitHub Pages 公開手順

## 目的

このフォルダの中身をGitHubに置けば、KIZUNA PWAをiPhoneのホーム画面に追加できます。

## 手順

### 1. GitHubで新規リポジトリ作成

リポジトリ名：

```text
kizuna-pwa
```

公開設定は Public でOK。

---

### 2. このフォルダの中身をアップロード

アップロードするもの：

```text
index.html
manifest.webmanifest
service-worker.js
icon.svg
.nojekyll
README.md
```

GitHubのリポジトリ画面で

```text
Add file → Upload files
```

から全部アップロード。

---

### 3. GitHub PagesをON

リポジトリ画面で

```text
Settings
↓
Pages
↓
Build and deployment
↓
Source: Deploy from a branch
↓
Branch: main
↓
/root
↓
Save
```

---

### 4. URLが発行される

数分後にこういうURLが出ます。

```text
https://あなたのGitHub名.github.io/kizuna-pwa/
```

---

### 5. iPhoneに入れる

iPhoneのSafariでURLを開く。

```text
共有ボタン
↓
ホーム画面に追加
↓
追加
```

これでKIZUNAアイコンがホーム画面に出ます。

---

## 注意

PWAとして完全に動かすには、GitHub PagesなどのHTTPS環境で開く必要があります。

ローカルで `index.html` を直接開いても一部機能、特にService Workerは動かない場合があります。
