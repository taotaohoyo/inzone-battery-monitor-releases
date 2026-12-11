# INZONE Battery Monitor（配布用）

Sony INZONE Buds（WF-G700N）の**充電不良を早めに見つける**ための Windows 向け非公式ツールの配布ページです。

- 左右のイヤホンとケースの残量をタスクトレイに表示
- ケースに入れたのに片方だけ接続が続く（端子が触れていない）などの**接触不良の疑い**をその場で通知
- 取り出した時に収納前と残量を比べ、充電されていなかった側を通知
- 充電中の残量や充電状態はイヤホンが送ってこないため、取得できない値を作って表示することはありません

## Microsoft Store 版（DockCheck）

[Microsoft Store の DockCheck](https://apps.microsoft.com/detail/9P434W0CV8LQ) からもインストールできます。中身は同じアプリで、Store 版は SmartScreen の警告が出ず、更新も Store から自動で届きます。

## ダウンロード（ZIP 版）

[Releases](https://github.com/taotaohoyo/inzone-battery-monitor-releases/releases/latest) から `InzoneBatteryMonitor-x.y.z-win-x64.zip` をダウンロードして展開し、`InzoneBatteryMonitor.exe` を起動してください（インストール不要）。

- 動作環境: Windows 10 / 11（x64）、.NET Framework 4.8（Windows に標準搭載）、INZONE Buds と純正 USB ドングル
- 署名なしの実行ファイルのため、SmartScreen の警告が出たら「詳細情報 → 実行」
- 0.6.0 以降は、アプリが起動時と 6 時間ごとにこのページの最新リリースを確認し、アプリ内で更新できます（ZIP の SHA-256 を検証してから入れ替えます）

## 注意

- 本ソフトウェアは Sony とは無関係の非公式ツールです。Sony、INZONE、INZONE Hub、WF-G700N は Sony Group Corporation またはその関連会社の商標です。
- USB ドングルへは既知の読み取りコマンドだけを送ります（設定の書き換え・ファームウェア更新などは行いません）。ゲームプロセスには一切触れませんが、アンチチートとの互換性は保証しません。
- ソースコードは非公開です。
