# 概要

授業で制作した、ソートアルゴリズムを解説と可視化で学ぶWebサイトのフロントエンドです。CMSから取得した説明・Pythonコードを表示し、ソートAPIが返す配列の途中経過を棒グラフで確認できます。

- Markdownによるアルゴリズムの解説
- ソート過程をステップ単位で確認するスライダー
- 配列の長さ・最小値・最大値を指定したランダムな入力生成
- Pythonコードのシンタックスハイライトと目次

主な使用技術はNext.js 16（App Router）、React 19、TypeScript、Tailwind CSS 4、HeroUI、TanStack Query、Framer Motion、Shikiです。

## 関連リポジトリと全体構成

| リポジトリ | 役割 | ローカルURL |
| --- | --- | --- |
| [explain-sort-nextjs](https://github.com/negisosu/explain-sort-nextjs) | 解説・コード・ソート過程を表示するフロントエンド | http://localhost:3000 |
| [explain-sort-strapi](https://github.com/negisosu/explain-sort-strapi) | 解説や表示用データを管理するCMS | http://localhost:1337/admin |
| [explain-sort-api](https://github.com/negisosu/explain-sort-api) | ソート結果と途中経過を返すAPI | http://localhost:8787 |

```mermaid
flowchart LR
    Browser[ブラウザ] --> Next[Next.js]
    Next -->|解説・コードを取得| CMS[Strapi]
    CMS --> DB[(PostgreSQL)]
    Next -->|配列を送信・途中経過を取得| API[FastAPI / Python Workers]
```

全体をローカルで動かす場合は、PostgreSQL → Strapi → ソートAPI → Next.jsの順に準備します。各サーバーは別のターミナルで起動してください。

# 環境構築

## 1. 必要なもの・依存関係

- Node.js 22系とnpm（Next.js自体の要件は20.9以上）
- 起動済みのStrapiとソートAPI（準備手順は関連リポジトリを参照）

```bash
ghq get github.com/negisosu/explain-sort-nextjs
cd "$(ghq root)/github.com/negisosu/explain-sort-nextjs"
npm ci
```

## 2. CMSの準備

Strapi側で`Page-contents`のデータを1件以上登録し、`page-content`の`find`を許可したAPIトークンを発行します。空のデータベースでは解説や可視化のコンテンツは表示されません。

可視化には`api_endpoint`（例：`/bubble`）と、`initialArray`・`sortedArray`・`steps`を持つ`postman_response`が必要です。入力例は[CMSのREADME](https://github.com/negisosu/explain-sort-strapi#環境構築)に記載しています。

## 3. 環境変数

ルートディレクトリに`.env.local`を作成します。

```dotenv
API_URL=http://localhost:8787
STRAPI_URL=http://localhost:1337
STRAPI_TOKEN=Strapiで発行したAPIトークン
```

| 変数 | 用途 |
| --- | --- |
| `API_URL` | ソートAPIのベースURL。末尾の`/`は付けません。 |
| `STRAPI_URL` | StrapiのベースURL。`/api`や末尾の`/`は付けません。 |
| `STRAPI_TOKEN` | CMSの読み取りに使うAPIトークン。 |

APIアクセスは`lib/fetcher.ts`のサーバー側関数で行います。トークンに`NEXT_PUBLIC_`を付けたり、Gitにコミットしたりしないでください。

## 4. 起動・確認

```bash
npm run dev
```

http://localhost:3000 を開きます。解説とコードが表示され、配列を変更するとソート過程が更新されることを確認します。

## 開発コマンド

| コマンド | 用途 |
| --- | --- |
| `npm run dev` | 開発サーバーを起動。 |
| `npm run lint` | ESLintでチェック。 |
| `npm run build` | 本番用にビルド。 |
| `npm start` | 本番ビルドを起動。事前にビルドが必要です。 |
| `npm run gen-types` | `specification.json`からStrapi APIの型を生成。 |

`gen-types`は`npx openapi-typescript`を呼び出します。ツールが未導入の場合は取得が必要です。`specification.json`はソートAPIではなくStrapiの仕様です。

## ディレクトリ構成

| パス | 内容 |
| --- | --- |
| `app/` | ページ、レイアウト、共通スタイル。 |
| `components/PageContents.tsx` | CMSのデータ取得と解説・可視化・コードの組み立て。 |
| `components/SortBarsContainer.tsx` | 入力配列の生成、API呼び出し、ステップ選択。 |
| `components/SortBars.tsx` | 棒グラフの表示。 |
| `lib/fetcher.ts` | ソートAPIとStrapiへのサーバー側アクセス。 |
| `types/` | Strapi APIとフロントエンド用の型。 |

## 表示できない場合

- CMSへの接続に失敗する場合は`STRAPI_URL`と起動状況を確認します。401・403の場合はトークンの有効期限と`page-content`の`find`権限を確認してください。
- タイトルしか表示されない場合は、Strapiにコンテンツを登録してください。可視化が出ない場合は`api_endpoint`と`postman_response`を確認します。
- CMSの取得結果は現在60秒間キャッシュされます。編集内容の反映には時間がかかる場合があります。
- ソートに失敗する場合は、`API_URL`とCMSに登録したエンドポイントを確認します。CMSの`api_endpoint`にはホスト名を含めず`/bubble`のようなパスを指定します。
