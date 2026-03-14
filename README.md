# アルパカPC 番号スキャナー

商品管理番号をスマホカメラで読み取り、テキスト化してSlack等に共有するPWAアプリ。

## ファイル構成
```
scanner/
├── index.html      ← メインアプリ（これ1つで動作）
├── manifest.json   ← PWA設定（ホーム画面追加用）
└── README.md       ← この説明
```

## デプロイ方法

### 方法1: Vercel（最も簡単・無料）
1. https://vercel.com にGitHubアカウントでログイン
2. 「Add New Project」→「Upload」でこのフォルダをドラッグ&ドロップ
3. デプロイ完了、URLが発行される

### 方法2: Railway（太郎さん既存アカウント）
1. GitHubにリポジトリを作成してpush
2. Railway → New Project → Deploy from GitHub repo
3. 静的サイトとしてデプロイ

### 方法3: GitHub Pages（無料）
1. GitHubリポジトリを作成
2. Settings → Pages → Source: main branch
3. `https://ユーザー名.github.io/リポジトリ名/` でアクセス

## 重要
- **HTTPS必須**: カメラAPIはHTTPS環境でのみ動作します
- ローカルのHTMLファイルを直接開いてもカメラは使えません
- 初回アクセス時にOCRエンジン（Tesseract.js）のダウンロードに数秒かかります

## 使い方
1. スマホでデプロイ先URLにアクセス
2. カメラの許可を求められたら「許可」
3. 管理番号ラベルに近づけてタップ（カメラ画面のどこをタップしてもOK）
4. 読み取り結果が下部リストに追加される
5. 「共有」ボタンでSlack/LINE/Teams等に転送

## 技術仕様
- OCRエンジン: Tesseract.js v5（ブラウザ内完結、サーバー不要）
- 文字種制限: 数字のみ（0-9）に限定して精度向上
- 画像保存: なし（カメラロールに一切残らない）
- 共有: Web Share API（OS標準の共有シート）
