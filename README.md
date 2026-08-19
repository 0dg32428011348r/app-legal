# app-legal

複数アプリ共通のプライバシーポリシー・利用規約等を公開するための静的サイト(GitHub Pages)。

公開URL: https://0dg32428011348r.github.io/app-legal/

## 構成ルール

アプリごとに、ルート直下へ短い小文字スラッグのフォルダを作成する。

```
app-legal/
├── index.html          # 全アプリのポリシー一覧(新しいアプリを追加したらリンクも追加する)
├── stack/
│   └── privacy.html
├── swingclip/
│   └── privacy.html
└── drivedistance/
    └── privacy.html
```

- フォルダ名: アプリ名を短く小文字にしたスラッグ(例: `stack`, `swingclip`)
- プライバシーポリシー以外(利用規約 `terms.html` 等)が必要な場合も、同じアプリのフォルダ内に追加する
- 新しいページを追加したら、ルートの `index.html` にリンクを追加する

## デプロイ

`main` ブランチへの push で GitHub Pages が自動的に再ビルドされる(設定不要)。
