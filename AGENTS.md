# AGENTS.md
プロジェクトの概要と技術スタックは[README.md](./README.md)を参照します。

## コーディング規約
- コードを書く・変更する前に[docs/coding-guidelines.md](./docs/coding-guidelines.md)を読み、従います
- 変更後は`npm run lint`と`npm run build`を実行し、通ることを確認します
- 画面に影響する変更では、ビルド後に`npm run e2e`も実行します

## コマンド操作
- 動作確認やテストをするコマンドは[CONTRIBUTING.md](./.github/CONTRIBUTING.md)を参照します
- あなたが立ち上げたプロセスは利用終了後に終了させます

## Git操作
- Git操作に関する規約は[CONTRIBUTING.md](./.github/CONTRIBUTING.md)に従います
- 作業用ブランチは`develop`から作成します

## 禁止事項
- `.env`や`.dev.vars`など秘密情報が書かれうるファイルは、読み込み・編集・削除をしません(ファイル名に`example`や`sample`を含むものは除きます)
- コミット、プッシュ、Pull Requestの作成は、指示があるまでしません
