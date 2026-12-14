# ashiato

スマホの OwnTracks (HTTP/MQTT モード) が送る位置を受けて保存する OwnTracks Recorder と、保存した位置を trip と移動手段つきで見る Reitti を動かす repo である。

- 構成: [docs/architecture.md](docs/architecture.md)
- 準備と起動: [docs/setup.md](docs/setup.md)
- 端末の設定: [docs/device.md](docs/device.md)
- Reitti の初期設定: [docs/reitti.md](docs/reitti.md)

`<ashiato のホスト>`、`<broker のホスト>`、`<reitti のホスト>` は、前段のリバースプロキシに割り当てたホスト名に読み替える。

## 読む側の API

- `GET /api/0/last`: 各端末の最新の位置。
- `GET /api/0/locations`: 位置の履歴。`user`、`device`、`from` で絞る。

```sh
curl 'https://<ashiato のホスト>/api/0/last'
curl 'https://<ashiato のホスト>/api/0/locations?user=<user>&device=<device>&from=2026-01-01'
```
