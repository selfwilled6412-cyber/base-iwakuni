# NOVABEAT 音源ファイル

リズムゲーム「NOVABEAT」の初期曲（Suno制作）の音源です。

## 注意：Base64形式で保存しています

Muse の GitHub コネクターはテキストファイルしかアップロードできないため、
MP3 本体を Base64 エンコードした `.mp3.b64` 形式で保存しています。
元の MP3 に戻すには Base64 デコードしてください（例: `base64 -d file.mp3.b64 > file.mp3`）。
ゲーム側はこのファイルを fetch してデコードし、実音源として再生します。

## 曲一覧

| ファイル | 曲名 | BPM | 長さ |
|---|---|---|---|
| novabeat-electro-rush.mp3.b64 | NOVABEAT Electro Rush | 150 | 2:00 |
| novabeat-rock-drive.mp3.b64 | NOVABEAT Rock Drive | 160 | 1:59 |
| novabeat-neon-drive.mp3.b64 | NOVABEAT Neon Drive | 110 | 2:00 |
