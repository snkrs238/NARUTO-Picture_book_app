# NARUTO キャラクター図鑑 🍥

NARUTO のキャラクター情報を API から取得して WEB 上に表示する React アプリケーションです。

## 📖 プロジェクト概要

このプロジェクトは、NARUTO のキャラクター情報を提供する REST API と、その情報を表示する React フロントエンドで構成されています。ページネーション機能を実装し、効率的にキャラクター情報を閲覧できます。

## 🚀 機能

- ✅ キャラクター一覧表示
- ✅ ページネーション機能（前へ/次へ）
- ✅ キャラクター詳細情報の表示
  - キャラクター名
  - 画像
  - 初登場情報（appearsIn）
  - 所属（affiliation）
- ✅ ローディング状態の表示
- ✅ レスポンシブデザイン

## 🛠️ 技術スタック

### フロントエンド

- **React** 19.2.0
- **Axios** - HTTP 通信
- **CSS** - スタイリング

### バックエンド（API）

- **Node.js**
- **Express** 4.21.2
- **CORS** - クロスオリジン対応

## 📁 プロジェクト構成

```
naruto-app/
├── src/
│   ├── App.js          # メインコンポーネント
│   ├── App.css         # スタイル
│   ├── index.js        # エントリーポイント
│   └── index.css       # グローバルスタイル
├── public/
│   ├── logo.png        # NARUTOロゴ
│   ├── dummy.png       # デフォルト画像
│   └── index.html      # HTMLテンプレート
├── naruto-api/
│   ├── api.js          # APIサーバー
│   ├── characters.json # キャラクターデータ
│   └── package.json    # API依存関係
├── package.json        # フロントエンド依存関係
└── README.md           # このファイル
```

## 🔧 セットアップ手順

### 0. React プロジェクトの作成（新規作成の場合）

既存のプロジェクトをクローンする場合は、この手順をスキップしてください。

新規にプロジェクトを作成する場合は、以下のいずれかの方法でセットアップできます：

#### Create React App を使用する場合

```bash
npx create-react-app naruto-app
cd naruto-app
```

#### Vite を使用する場合（推奨：より高速）

```bash
npm create vite@latest naruto-app
cd naruto-app
```

### 1. リポジトリのクローン

```bash
git clone <repository-url>
cd naruto-app
```

### 2. 依存関係のインストール

#### フロントエンド

```bash
npm install
# または
yarn install
```

#### ライブラリのインストール

HTTP 通信に必要な axios をインストールします：

```bash
yarn add axios
# または
npm install axios
```

#### バックエンド（API）

```bash
https://github.com/kurushiba/naruto-api
cd naruto-api
npm install
cd ..
```

### 3. アプリケーションの起動

#### ターミナル 1: API サーバーの起動

```bash
cd naruto-api
npm run dev
```

→ API サーバーが `http://localhost:80` で起動します

#### ターミナル 2: React アプリの起動

```bash
npm start
# または
yarn start
```

→ ブラウザが自動的に開き、`http://localhost:3000` でアプリが表示されます

## 🌐 API 仕様

### エンドポイント

#### `GET /character`

キャラクター情報を取得します。

**クエリパラメータ:**

- `page` (number, optional): ページ番号（デフォルト: 1）
- `limit` (number, optional): 1 ページあたりの件数（デフォルト: 10）

**レスポンス例:**

```json
{
  "characters": [
    {
      "id": 1,
      "name": "うずまきナルト",
      "images": ["https://example.com/naruto.jpg"],
      "debut": {
        "appearsIn": "NARUTO"
      },
      "personal": {
        "affiliation": "木ノ葉隠れの里"
      }
    }
  ]
}
```

## 💡 使い方

1. アプリを起動すると、最初のページ（20 件）のキャラクターが表示されます
2. **Next**ボタンをクリックして次のページへ移動
3. **Previous**ボタンをクリックして前のページへ移動
4. 各キャラクターカードには以下の情報が表示されます：
   - キャラクター画像
   - キャラクター名
   - 初登場作品
   - 所属

## 🐛 トラブルシューティング

### "Network Error"が表示される場合

1. API サーバーが起動しているか確認

```bash
cd naruto-api
npm run dev
```

2. ポート 80 が使用可能か確認（Mac の場合、管理者権限が必要な場合があります）

### 画像が表示されない場合

- `public/dummy.png`が存在することを確認してください
- 画像がない場合は自動的にダミー画像が表示されます

### ESLint エラーが出る場合

```bash
npm install emoji-regex
```

## 📝 開発メモ

- **ページネーション**: 1 ページあたり 20 件表示（`limit = 20`）
- **エラーハンドリング**: try-catch で API エラーを適切に処理
- **データの安全性**: オプショナルチェーニング（`?.`）で不完全なデータにも対応
- **ローディング状態**: データ取得中は"Now Loading..."を表示

## 🚧 今後の改善点

- [ ] キャラクター検索機能の追加
- [ ] キャラクター詳細ページの実装
- [ ] お気に入り機能の追加
- [ ] フィルター機能（所属別、作品別など）
- [ ] インフィニットスクロールの実装

## 📄 ライセンス

ISC

## 👥 作者

Created with ❤️ for NARUTO fans

---

**Note:** このプロジェクトは教育目的で作成されています。NARUTO の著作権は岸本斉史/集英社に帰属します。
