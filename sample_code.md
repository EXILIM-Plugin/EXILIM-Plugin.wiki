# 概要
ここではEXILIMプラグインのサンプルソースのAndroidプロジェクトについて解説します。  
このAndroidプロジェクトではDeviceWebAPIのEXILIMプラグインを使ったカメラ制御を行う簡単なアプリケーションを提供しています。  


※動画の撮影制御でDeviceConnectSDKのWebSocketの仕組みを使っていますので、  
このプロジェクトディレクトリと同列のディレクトリに[DeviceConnect-Android](https://github.com/DeviceConnect/DeviceConnect-Android)環境を配置しておく必要があります。　　

また、以下のGradle関連ファイルにDeviceConnectSDKのビルド情報を追記してください。  

## setting.gradle ファイル
DeviceConnectSDKをインポートするため、"setting.gradle"に以下の内容を追記してください。
```html:sample
include 'dconnect-sdk-for-android'
project(':dconnect-sdk-for-android').projectDir = new File('../DeviceConnect-Android-master/dConnectSDK/dConnectSDKForAndroid/dconnect-sdk-for-android')
```

## build.gradle(Module:app) ファイル
build.gradleにもDeviceConnectのコンパイル情報を追加する必要があります。
"dependencies"の中に`compile project(':dconnect-sdk-for-android')`を追記します。
以下に記載例を示します。
```
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2', {
        exclude group: 'com.android.support', module: 'support-annotations'
    })
    compile 'com.android.support:appcompat-v7:25.3.1'
    compile 'com.android.support.constraint:constraint-layout:1.0.2'
    compile project(':dconnect-sdk-for-android')
    testCompile 'junit:junit:4.12'
}
```

# ソース構成
サンプルソースの構成は以下のようになっています。  
Activity制御用ソースとEXILIM制御用のプラグインAPI群をまとめたソースのシンプルな構成になっています。  

| ソース名              | 概要                     |
|:--------------------|:-------------------------|
| MainActivity.java   | アプリ起動時のMainページ制御 |
| PluginControl.java  | DeviceWebAPI EXILIMプラグイン制御  |

## MainActivity.java
"activity_main.xml"のレイアウト画面のユーザー操作制御処理です。  
レイアウトはEXILIMプラグインの各制御を呼び出すためのボタンとカメラのLiveView表示や  
Thumbnail表示用のWebViewで構成されています。  

MainActivity.javaでは各ボタン押下時の処理例やWebView表示処理例を記載してます。  
参考情報として下記に各Button、WebView押下時の処理の概要を記載します。

![activity_layout_resize](https://github.com/EXILIM-Plugin/EXILIM-Plugin/wiki/images/sample_code.png)
* "PLUGIN SETUP"ボタン   :  
  servicediscoveryを行い、EXILIMプラグインをサーチしてAPI IDを取得します。  
* "LIVEVIEW START"ボタン :  
  MediaStreamRecording ProfileのPreview API/PUTを使ってLiveViewを開始します。  
  右側の大きなWebViewにLiveViewが表示されます。  
* "LIVEVIEW STOP"ボタン  :  
  MediaStreamRecording ProfileのPreview API/DELETを使ってLiveViewを停止します。  
* "TAKE PHOTO"ボタン     :  
  MediaStreamRecording ProfileのTakePhoto API/POSTを使って静止画撮影を行います。  
  撮影のレスポンスを受け取った後、Thumbnail ProfileのThumbnail API/GETを使って  
  サムネイル画像を取得し、左側の小さいWebViewに表示します。  
* "MOVIE"ボタン          :  
  MediaStreamRecording Profile Record API/POSTとStop API/PUTを使って  
  動画の再生開始/停止を行います。  
  また、OnRecordingChange API/EVENTで状態変化の通知を受け取る処理も実装しています。  
* "WebView" 右側の大きいサイズ側  
  LiveView中にタッチすることが可能で、Camera Profile	Zoom API/PUTを使って  
  ZOOM INとZOOM OUTを行うことができます。  
* "WebView" 左側の小さいサイズ側  
  サムネイル表示中にタッチすることが可能で、File Profile	File API/GETを使って対象画像を  
  取得することができます。  

## PluginControl.java
PluginControl.javaではPluginControlクラスとしてEXILIMプラグイン制御処理をまとめています。  
DeviceWebAPIのEXILIMプラグインにHTTPコマンドを送るラッピング処理になります。  
各単一機能ごとにAPIを定義していますので、それぞれのHTTPコマンド例としてご利用いただけます。  

### メソッド一覧
| メソッド名 　　　　　| 概要 　　　　　　　|
|:-----------|:-------------|
| sendExilimPluginSetUp                     | EXILIMプラグインセットアップ |
| sendExilimLiveViewStart                   | EXILIM LIVE VIEW 開始　　| 
| sendExilimLiveViewEnd                     | EXILIM LIVE VIEW 停止  |
| sendExilimTakePhoto                       | EXILIM 写真撮影         |
| sendExilimMovieStart                      | EXILIM 動画撮影開始     |
| sendExilimMovieStateChangeEventRegister   | EXILIM 動画撮影状態通知 登録 |
| sendExilimMovieStateChangeEventUnregister | EXILIM 動画撮影状態通知 解除 |
| getExilimMovieStateChangeEventURL         | EXILIM 動画撮影状態通知 URL取得 |
| sendExilimMovieStop                       | EXILIM 動画撮影停止     |
| getExilimThumbnailImage                   | EXILIM サムネイル画像取得 |
| getExilimCaptureFile                      | EXILIM 撮影画像取得      |
| sendExilimZoomIn                          | EXILIM ズームイン        |
| sendExilimZoomOut                         | EXILIM ズームアウト       |
