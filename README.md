# ashiato

スマホの OwnTracks (HTTP/MQTT モード) が送る位置を受けて保存する、OwnTracks Recorder を動かす repo である。

- 構成: [docs/architecture.md](docs/architecture.md)
- 準備と起動: [docs/setup.md](docs/setup.md)

`<ashiato のホスト>` と `<broker のホスト>` は、前段のリバースプロキシに割り当てたホスト名に読み替える。

## 端末の設定

1. tailscale のアプリで同じ tailnet に入る。
2. [OwnTracks](https://play.google.com/store/apps/details?id=org.owntracks.android) のアプリを Google Play から入れる。
3. 電池の最適化から OwnTracks を外す。
4. Preferences > Connection で、下のどちらかのモードを設定する。

### HTTP モード

1. mode を HTTP にする。
2. URL を `https://<ashiato のホスト>/pub` にする。
3. username と device ID を必ず入れる。入れないと user と device が `owntracks` と `phone` になる。

### MQTT モード

1. mode を MQTT にする。
2. host を `<broker のホスト>`、port を `443` にする。
3. WebSocket と TLS を有効にする。
4. Username と Password に、broker のユーザを入れる。Username は topic の user の部分になり、ACL で照合される。
5. Identification > Device ID を入れる。
6. Client ID を一度決めたら変えない。変えると、broker に溜まった cmd が届かない。
7. サーバ側から設定を切り替えたいときは、Remote Configuration を有効にする。

## 読む側の API

- `GET /api/0/last`: 各端末の最新の位置。
- `GET /api/0/locations`: 位置の履歴。`user`、`device`、`from` で絞る。

```sh
curl 'https://<ashiato のホスト>/api/0/last'
curl 'https://<ashiato のホスト>/api/0/locations?user=<user>&device=<device>&from=2026-01-01'
```
