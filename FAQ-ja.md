# よくある質問

[[English|FAQ]] · [[한국어|FAQ-ko]] · **日本語** · [[Español|FAQ-es]] · [[Português|FAQ-pt]] · [[简体中文|FAQ-zh-CN]] · [[Français|FAQ-fr]]

- Android · [Google Play で MahlerLab の Timeline Visualizer Original をインストール](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)
- iPhone、iPad、パソコン · [ウェブアプリを開く](https://ahn-lab.org/google-timeline-visualizer/)

## タイムライン ビジュアライザーはどのデータを使いますか？

Google マップから書き出した `Timeline.json` または `location-history.json` を使って移動経路の動画を作成します。Google フォト、写真の位置情報、端末の現在地は使用しません。

## iPhone、iPad、パソコンでも使えますか？

はい。インストールせずに、対応するブラウザで[ウェブアプリ](https://ahn-lab.org/google-timeline-visualizer/)を使用できます。iPhone または iPad では **Google マップ → プロフィール写真 → 設定 → 個人的なコンテンツ → タイムライン データのエクスポート**からデータを書き出し、JSON を「ファイル」アプリに保存してください。パソコンで使う場合は、スマートフォンから書き出した JSON ファイルをパソコンに移してからウェブアプリで選択します。

iPhone と iPad で MP4 を作成するには、H.264 エンコードに対応した Safari 16.4 以降が必要です。動画の作成中はブラウザのタブを開いたままにしてください。APK は Android 専用です。

## Android では何をダウンロードすればよいですか？

[Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)から MahlerLab の **Timeline Visualizer Original** をインストールしてください。Android 8.0 以降が必要です。お使いの端末や国で利用できるかどうかは Google Play で確認できます。

APK を直接インストールする場合は、[GitHub の最新リリース](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)から名前が `.apk` で終わるファイルを1つだけダウンロードしてください。ソースコードの圧縮ファイルやチェックサム ファイルはインストールには不要です。APK は必ずこのリポジトリからダウンロードしてください。APK を直接インストールする場合に限り、Android からブラウザまたはファイル管理アプリに不明なアプリのインストールを一時的に許可するよう求められることがあります。インストール後はその許可を無効にできます。

## オリジナルのアプリと公式サイトはどう見分けますか？

[Google Play のオリジナルアプリ](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)は **MahlerLab** が提供する **Timeline Visualizer Original** です。公式サイトは [ahn-lab.org/google-timeline-visualizer/](https://ahn-lab.org/google-timeline-visualizer/)、ソースコードのリポジトリは [mahlernim/google-timeline-visualizer](https://github.com/mahlernim/google-timeline-visualizer)です。

同じ名前や似た名前のアプリやサイトでも、このオリジナルのプロジェクトが提供しているとは限りません。開発者名を確認し、上記の公式リンクを使用してください。タイムライン ビジュアライザーは独立したアプリであり、Google との提携関係や Google による推奨はありません。

## Timeline.json はどのように書き出しますか？

Android では **端末の設定 → 位置情報 → 位置情報サービス → タイムライン → タイムライン データのエクスポート**を開きます。端末によって項目名が異なる場合があります。

iPhone または iPad では **Google マップ → プロフィール写真 → 設定 → 個人的なコンテンツ → タイムライン データのエクスポート**を開きます。

メニューがない場合は [Google マップ タイムライン ヘルプ](https://support.google.com/maps/answer/6258979?hl=ja)をご覧ください。

## タイムラインが空、または以前の旅行が表示されないのはなぜですか？

タイムライン ビジュアライザーは、読み込んだタイムラインデータに含まれる記録だけを表示できます。Android の旅の記録には、以前に読み込んだデータが残っている場合があります。Google マップのタイムラインが無効だった期間の位置を復元することはできません。

機種変更や初期化後に履歴が消えた場合は、まず [Google マップ タイムラインの復元ガイド](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.ja.md)をご覧ください。Google マップで履歴を復元してから、新しい JSON ファイルを書き出します。

## Apple マップや他の位置情報ファイルに対応していますか？

現在は対応していません。Google マップのタイムライン JSON 書き出しだけを入力として使用できます。Apple マップは形式が異なります。重複する Issue を作らず、[Apple マップの要望](https://github.com/mahlernim/google-timeline-visualizer/issues/100)を確認するかコメントしてください。

## 位置履歴はアップロードされますか？

Android アプリは選択した JSON と生成物を端末内で処理します。ウェブアプリはブラウザのタブ内で処理します。Timeline JSON、全経路、タイトル、動画フレーム、完成した動画は開発者へアップロードされません。

Android の旅の記録は、読み込んだ旅程をこの端末のアプリ専用ストレージに保存し、Android のバックアップや端末間のデータ移行の対象には含めません。アプリのストレージを消去したり、アプリをアンインストールしたりすると旅の記録も削除されます。再度読み込む可能性がある場合は、元の書き出しファイルを保管してください。

背景地図は OpenStreetMap データを使う CARTO から取得します。地図タイルのリクエストと通常のネットワーク情報から、表示地域が CARTO に伝わる場合があります。ウェブアプリの Cloudflare Web Analytics は集計された訪問情報だけを扱い、タイムラインの内容や経路座標は含みません。

詳しくは [Android のプライバシー説明](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.ja.md)と[ウェブ版のプライバシー説明](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md)をご覧ください。

## 自宅や職場などの非公開地点を隠せますか？

現在の通常の安定版には、自宅、職場、その他の非公開地点の位置を隠す機能はありません。Android とウェブアプリの **日付を隠す** オプションは、距離を表示したまま動画上の日付表示を隠します。ただし、タイトルは変更せず、経路も隠しません。動画や画像を公開する前に、タイトルと経路全体を必ず確認してください。

## 読み込みや動画作成に失敗した場合はどうしますか？

1. Android アプリは [Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)で更新するか、APK でインストールした場合は [GitHub の最新リリース](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)へ更新します。ウェブアプリではページを再読み込みしてから、ファイルを選び直します。
2. 選んだファイルが `Timeline.json` や `location-history.json` など、Google マップから書き出したタイムライン JSON ファイルであることを確認します。ZIP やタイムラインと無関係な JSON ファイルは使用できません。
3. 読み込みには成功しても動画作成に失敗する場合は、短い期間で試します。特にメモリの少ない端末で有効な場合があります。
4. アプリのバージョン、Android またはブラウザのバージョン、端末モデル、おおよその JSON サイズ、選択期間、正確なエラー文を記録します。
5. まず [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a)で質問し、再現できる問題なら Issue を作成します。

完全な Timeline JSON を添付または公開しないでください。機密性の高い位置履歴が含まれます。例が必要な場合は、再現に必要な構造だけを残した小さな匿名化サンプルを使ってください。

## 質問や機能提案はどこへ投稿しますか？

- 使い方やサポートは [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a)を使います。
- 初期の提案は [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas)へ投稿します。
- 再現できる不具合や具体的で検証可能な機能作業は [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues)を使います。

投稿前に Wiki、Discussions、未解決と解決済みの Issues を検索してください。
