## React Native 環境構築 for Windows ～実機確認まで～
### コマンドを使って事前準備

◎まえおき：今回の作業場所を作っておく。そこに移動しておく。

<br>

①Node.js をインストールする

https://nodejs.org/ja/download/

インストール後、以下コマンドでバージョンが表示されたらOK。

```node -v```

<br>

②ExpoCLIをインストールする

```npm install -g expo-cli```

<br>

③プロジェクトをつくる。

"AwesomeProject"は任意のプロジェクト名。

```expo init AwesomeProject```　

テンプレートを聞かれたら"blank"でいいかと。

<br>

### Expoにアカウント登録、アプリインストール

①以下のリンクにアクセスし、アカウント登録をする。

https://expo.io/signup

<br>

②以下のリンクにアクセスし、"xde-Setup-2.25.0.exe"をダウンロード、インストールする。

https://github.com/expo/xde/releases

<br>

③スマホにExpoClientのアプリをインストールする

https://apps.apple.com/us/app/expo-client/id982107779

<br>

④インストール後、先ほど登録したアカウントでサインインする。

<br>

### Expoを起動させる

①VSCodeを開き、先ほど作ったプロジェクトフォルダを開く。

<br>

②ターミナルを起動させ、以下のコマンドを実行する。

```expo start```

<br>

③ブラウザでサーバが立ち上がる画面が表示されるので、QRコード(Tennel)をスマホで読み取る。

<br>

④インストールしたExpoClientのアプリで開くと、初期画面がうつっているはず！

<br>