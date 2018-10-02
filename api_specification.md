# API 仕様

## API 一覧

EXILIMプラグインがサポートするプロファイルとAPIの一覧です。


### 標準プロファイル


<table>
  <tr>
    <td>プロファイル名</td>
    <td>API名</td>
    <td>メソッド</td>
    <td>ver.1.0.0</td>
    <td>ver.1.0.1</td>
  </tr>
  <tr>
    <td rowspan=13>MediaStreamRecording Profile</td>
    <td>MediaRecorder API</td>
    <td>GET</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td rowspan=3>OnPhoto API</td>
    <td>PUT</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td rowspan=2>OnRecordingChange API</td>
    <td>PUT</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td rowspan=2>Options API</td>
    <td>PUT</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td rowspan=2>Preview API</td>
    <td>PUT</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>Record API</td>
    <td>POST</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>Stop API</td>
    <td>PUT</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>TakePhoto API</td>
    <td>POST</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
 
  <tr>
    <td>Camera Profile</td>
    <td>Zoom API</td>
    <td>PUT</td>
    <td>〇</td>
    <td>〇</td>
  </tr>

  <tr>
    <td rowspan=2>File Profile</td>
    <td>File API</td>
    <td>GET</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>List API</td>
    <td>GET</td>
    <td>〇</td>
    <td>〇</td>
  </tr>

</table>



### 独自プロファイル

<table>
  <tr>
    <td>プロファイル名</td>
    <td>API名</td>
    <td>メソッド</td>
    <td>ver.1.0.0</td>
    <td>ver.1.0.1</td>
  </tr>
  <tr>
    <td>Thumbnail Profile</td>
    <td>Thumbnail API</td>
    <td>GET</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td rowspan=3>CameraRegister Profile</td>
    <td rowspan=3>RegisterIp API</td>
    <td>PUT</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>〇</td>
    <td>〇</td>
  </tr>
</table>


## 詳細仕様

API仕様はSwagger 2.0形式のドキュメントとして管理しています。

[JSONファイル](https://github.com/EXILIM-Plugin/EXILIM-Plugin/tree/master/spec)を参照してください。

ドキュメント化の方法は[Device Connect API仕様](https://github.com/DeviceConnect/DeviceConnect-Spec)を参照してください。
