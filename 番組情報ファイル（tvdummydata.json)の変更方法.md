Firefox OS Simulator 3.0 for STB では、 番組情報ファイル(tvdummydata.json)を変更することで、  
[TV Manager API](http://seanyhlin.github.io/TV-Manager-API/) の返す値を任意に変更することが可能です。

* 差し替え方法
 1. シミュレータの Gaia プロファイルフォルダを開く ( [シミュレータ Gaia プロファイルの開き方](https://github.com/fxosorg/firefoxos-stb-appjam/wiki/%E3%82%B7%E3%83%9F%E3%83%A5%E3%83%AC%E3%83%BC%E3%82%BF-Gaia-%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E9%96%8B%E3%81%8D%E6%96%B9) )
 2. 番組情報ファイル「dummy/tvdummydata.json」 を修正する
 3. 番組情報ファイルに記載した動画ファイルを「dummy」フォルダにコピーする

* フォーマット  
 番組情報ファイルに記載するデータは、TV Manager API で取得できるプロパティと1対1の関係となっています。(型も TV Manager API の定義と同じ)  
 詳細なフォーマット以下の通り　　
```
{
  "Tuners":[
    {
      "id":"TVTuner.id",
      "supportedType": [TVSourceType],
      "sources":[
        {
          "type":"TVSourceType",
          "channels":[
            {
              "networkid"        :"TVChannel.networkId",
              "transportStreamId":"TVChannel.transportStreamId",
              "serviceId"        :"TVChannel.serviceId",
              "type"             :"TVChannel.type",
              "name"             :"TVChannel.name",
              "number"           :"TVChannel.number",
              "isEmergency"      :"TVChannel.isEmergency",
              "isFree"           :"TVChannel.isFree",
              "movieFile"        :"チャンネルの映像として再生する動画ファイル",
              "programs":[
                {
                  "eventId"         :"TVProgram.eventId",
                  "title"           :"TVProgram.title",
                  "startTime"       :"TVProgram.startTime",
                  "duration"        :"TVProgram.duration",
                  "description"     :"TVProgram.description",
                  "rating"          :"TVProgram.rating",
                  "audioLanguage"   :"TVProgram.getAudioLanguages()",
                  "subtitleLanguage":"TVProgram.getSubtitleLanguages()"
                },...
              ]
            },...
          ]
        }
      ]
    }, ....
  ]
}
```

* 注意点
 * ファイルは UTF-8 で保存すると日本語が使えます。
 * JSON フォーマット上不正になる場合、 TV Manager API が動作しないようです。 [JSON Parser](http://json.parser.online.fr/) 等で確認してください。
 * 再生できる動画フォーマットはシミュレータを動作させるプラットフォームに依存します。詳細は　[Firefox OS Simulator Audio/Video コーデックの制限](https://developer.mozilla.org/ja/docs/Tools/Firefox_OS_Simulator#Audio.2Fvideo_codecs) を参照してください。
 * TVTuner に対し、登録できる TVSource は1つだけの様です。
 * 動画ファイルは必ず「dummy」フォルダに入っている必要があります。(入っていないと TV Manager API が使えません!)

* 実際の番組表データを埋め込んだ番組情報ファイル
 * [tvdummydata.json](https://raw.githubusercontent.com/fxosorg/firefoxos-stb-appjam/master/tvdummydata/201505202220/tvdummydata.json)
 * 実機で番組表データを取得し、番組情報ファイルに埋め込みました。(取得日時: 2015/5/20 22:20)
 * 番組名や説明等、主要な情報は取得しましたが、チャネルの networkid, serviceId などは取り忘れたのでダミーです。ご容赦ください。
