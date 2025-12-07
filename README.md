# Mirador Highlight

Mirador 4で任意の領域をハイライト表示するためのツールとドキュメント。

IIIF Search APIに非対応のマニフェストでも、外部データソースからのアノテーション情報を基にハイライト表示を実現できます。

## Demo

GitHub Pagesで公開されています：

- [Highlight Generator Form](https://nakamura196.github.io/mirador-highlight/) - フォームからハイライトを生成

## Features

- 任意のIIIFマニフェストに対してハイライトを追加
- 座標（xywh形式）とテキストを指定可能
- IIIF Search APIに非対応のマニフェストでも動作
- Miradorの検索パネルUIを活用

## Usage

### オンラインデモ

1. [Highlight Generator Form](https://nakamura196.github.io/mirador-highlight/)にアクセス
2. Manifest URL、Canvas URI、座標、テキストを入力
3. 「Open Viewer」をクリック

### ローカルで実行

```bash
# リポジトリをクローン
git clone https://github.com/nakamura196/mirador-highlight.git
cd mirador-highlight

# docsフォルダをローカルサーバーで配信
npx serve docs
```

## How it works

Miradorの`receiveSearch`アクションを使用して、IIIF Search API形式のレスポンスを直接登録することで、任意の領域にハイライトを表示します。

詳細は[技術解説](./mirador-custom-highlight.md)を参照してください。

## Files

```
mirador-highlight/
├── README.md                    # このファイル
├── LICENSE                      # MITライセンス
├── CONTRIBUTING.md              # コントリビューションガイド
├── .gitignore                   # Git除外設定
├── mirador-custom-highlight.md  # 技術解説ドキュメント
└── docs/                        # GitHub Pages用
    ├── index.html               # ハイライト生成フォーム
    └── viewer.html              # Miradorビューア
```

## Contributing

コントリビューションを歓迎します。詳細は [CONTRIBUTING.md](./CONTRIBUTING.md) を参照してください。

## License

[MIT](./LICENSE)

## Author

- [@nakamura196](https://github.com/nakamura196)
