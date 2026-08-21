# よくある質問

[[English|FAQ]] · [[한국어|FAQ-ko]] · **日本語** · [[Español|FAQ-es]] · [[Português|FAQ-pt]] · [[简体中文|FAQ-zh-CN]] · [[Français|FAQ-fr]]

## タイムライン ビジュアライザーはどのデータを使いますか？

Google マップから書き出した `Timeline.json` を使って移動経路の動画を作成します。Google フォト、写真の位置情報、端末の現在地は使用しません。

## iPhone や iPad でも使えますか？

はい。最新のブラウザで[ウェブアプリ](https://ahn-lab.org/google-timeline-visualizer/)を使用してください。iPhone または iPad では **Google マップ → プロフィール写真 → 設定 → 個人的なコンテンツ → タイムライン データのエクスポート**からデータを書き出せます。

APK は Android 専用です。Apple 端末にはインストールできません。

## Android では何をダウンロードすればよいですか？

[最新リリース](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)を開き、名前が `.apk` で終わるファイルを1つだけダウンロードしてください。ソースコードの圧縮ファイルやチェックサム ファイルはインストールには不要です。

APK は必ずこのリポジトリからダウンロードしてください。

## Google Play で見つからないのはなぜですか？

まだ Google Play の公開検索には表示されません。GitHub の最新リリースから APK をインストールしてください。Android からブラウザまたはファイル管理アプリに不明なアプリのインストールを一時的に許可するよう求められる場合があります。インストール後はその許可を無効にできます。

Android 8.0 以降が必要です。

## Timeline.json はどのように書き出しますか？

Android では **端末の設定 → 位置情報 → 位置情報サービス → タイムライン → タイムライン データのエクスポート**を開きます。端末によって項目名が異なる場合があります。

iPhone または iPad では **Google マップ → プロフィール写真 → 設定 → 個人的なコンテンツ → タイムライン データのエクスポート**を開きます。

メニューがない場合は [Google マップ タイムライン ヘルプ](https://support.google.com/maps/answer/6258979?hl=ja)をご覧ください。

## タイムラインが空、または以前の旅行が表示されないのはなぜですか？

タイムライン ビジュアライザーは書き出したファイルに含まれるデータだけを表示できます。Google マップのタイムラインが無効だった期間の位置を復元することはできません。

機種変更や初期化後に履歴が消えた場合は、まず [Google マップ タイムラインの復元ガイド](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.ja.md)をご覧ください。Google マップで履歴を復元してから、新しい JSON ファイルを書き出します。

## Apple マップや他の位置情報ファイルに対応していますか？

現在は対応していません。Google マップのタイムライン JSON 書き出しだけを入力として使用できます。Apple マップは形式が異なります。重複する Issue を作らず、[Apple マップの要望](https://github.com/mahlernim/google-timeline-visualizer/issues/100)を確認するかコメントしてください。

## 位置履歴はアップロードされますか？

Android アプリは選択した JSON と生成物を端末内で処理します。ウェブアプリはブラウザのタブ内で処理します。Timeline JSON、全経路、タイトル、動画フレーム、完成した動画は開発者へアップロードされません。

背景地図は OpenStreetMap データを使う CARTO から取得します。地図タイルのリクエストと通常のネットワーク情報から、表示地域が CARTO に伝わる場合があります。ウェブアプリの Cloudflare Web Analytics は集計された訪問情報だけを扱い、タイムラインの内容や経路座標は含みません。

詳しくは [Android のプライバシー説明](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.ja.md)と[ウェブ版のプライバシー説明](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md)をご覧ください。

## 自宅や職場などの非公開地点を隠せますか？

非公開地点の機能を試験中ですが、通常の安定版にはまだ含まれていません。正式提供までは、動画や画像を公開する前に内容を必ず確認してください。

## 読み込みや動画作成に失敗した場合はどうしますか？

1. [最新リリース](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)へ更新します。
2. 選んだファイルが ZIP や別の JSON ではなく、Google マップのタイムライン JSON 書き出しであることを確認します。
3. メモリの少ない端末では短い期間で試します。
4. アプリのバージョン、Android またはブラウザのバージョン、端末モデル、おおよその JSON サイズ、選択期間、正確なエラー文を記録します。
5. まず [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a)で質問し、再現できる問題なら Issue を作成します。

完全な Timeline JSON を添付または公開しないでください。機密性の高い位置履歴が含まれます。例が必要な場合は、再現に必要な構造だけを残した小さな匿名化サンプルを使ってください。

## 質問や機能提案はどこへ投稿しますか？

- 使い方やサポートは [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a)を使います。
- 初期の提案は [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas)へ投稿します。
- 再現できる不具合や具体的で検証可能な機能作業は [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues)を使います。

投稿前に Wiki、Discussions、未解決と解決済みの Issues を検索してください。
