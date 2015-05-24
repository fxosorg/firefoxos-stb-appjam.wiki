* STB(実機) 上で、音声ファイルをテストした結果
 * テストサイト：http://hpr.dogphilosophy.net/test/
* ただし HTMLMediaElement に指定する時に、アプリ内の相対パスだと再生されません
 (http スキーマで Web 上のファイルのみ再生可能)

|フォーマット| 結果|
|:-----------|:------------|
|Opus Audio (".opus")|×|
|WebM Audio (".weba")|×|
|Ogg Vorbis (".ogg")|×|
|wave file(".wav")|⚪︎|
|MP3 file (".mp3")|⚪︎|
|FLAC file (".flac")|⚪︎|