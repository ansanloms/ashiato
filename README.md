# ashiato

スマホの OwnTracks (HTTP モード) が送る位置を受けて保存する、OwnTracks Recorder を動かす repo である。

位置を読む側とは別の repo に置いている。読む側の再起動や設定変更で、位置の受信が止まらないようにするためである。

## 構成

genkan (https://github.com/ansanloms/genkan) の Caddy が `https://ashiato.ansanloms.org` を受け、`127.0.0.1:8083` へ proxy する。Recorder はホストには 127.0.0.1 だけに公開する。

保存先は `data/recorder/` である。git には入れない。

同じ compose に MQTT broker (Mosquitto) を置く。端末への cmd が届くかを実機で試すためのもの (ansanloms/ashiato#2) で、Recorder は変えていない。

Recorder は MQTT を購読しない (`OTR_PORT: "0"`)。端末を MQTT モードにすると、その間に端末が送る位置は保存されない。Recorder を broker に繋ぐのは後の PR である。端末を MQTT に切り替える手順も、genkan#6 の後の PR で書く。

- 9001 (WebSocket): 端末が繋ぐ。genkan の Caddy が proxy する (ansanloms/genkan#6)。ホストには 127.0.0.1 だけに公開する。
- 1883 (TCP): この compose の network 内のコンテナだけが使う。ホストには公開しない。

設定と ACL は `mosquitto/` に置く。パスワードと永続化データは `data/mosquitto/` に置く。git には入れない。

## 準備と起動

1. `data/` を作業者で作り、その下の保存先を uid / gid 1000 で作る。Recorder は uid / gid 1000 で動く。作業者が uid 1000 でなければ `install` の行に `sudo` が要る。

   ```sh
   mkdir -p data
   install -d -o 1000 -g 1000 data/recorder
   install -d -o 1000 -g 1000 data/mosquitto/passwd data/mosquitto/data
   ```

2. broker のユーザを作る。パスワードは対話で入れる。`-b` で引数に渡すとシェルの履歴に残る。最初のユーザだけ `-c` を付ける。`-c` は新しいファイルを作るだけで、ファイルが既にあるとエラーになる。2 人目からは付けない。作り直すときは `data/mosquitto/passwd/passwd` を先に消す。

   ```sh
   docker compose run --rm mosquitto mosquitto_passwd -c /mosquitto/passwd/passwd <user>
   docker compose run --rm mosquitto mosquitto_passwd /mosquitto/passwd/passwd <user>
   ```

   ユーザは端末ごとの username、`todaimori`、`recorder` である。broker の起動中にユーザを足したときは、再読み込みしないとログインできない。初回の起動前には要らない。

   ```sh
   docker compose kill -s HUP mosquitto
   ```

3. ACL ファイルの権限を絞る。mosquitto 2.1.4 は、誰でも読めるファイルと、所有者が broker の uid でないファイルに警告を出す。将来の版では読み込みを拒む。`0700` にすると git が実行ビットを記録するので `0600` にする。作業者が uid 1000 でなければ所有者も変える。

   ```sh
   chmod 0600 mosquitto/acl
   sudo chown 1000:1000 mosquitto/acl
   ```

4. 起動する。

   ```sh
   docker compose up -d
   ```

## broker の ACL

`mosquitto/acl` で決める。

- 端末: 自分の username の下だけ読み書きできる。`owntracks/<username>/#` である。Android は `owntracks/<username>/<deviceId>` に publish し、`owntracks/<username>/<deviceId>/cmd` を subscribe する。
- `todaimori`: `owntracks/+/+/cmd` に書ける。端末へ cmd を送る側である。
- `recorder`: `owntracks/#` を読める。Recorder を MQTT に繋ぐときに使う。今は使っていない。

端末の username は `mosquitto_passwd` で作ったユーザ名と一致させる。

## 端末の設定

端末で次を設定する。

1. tailscale のアプリで同じ tailnet に入る。genkan は tailnet の外からの接続を通さない。
2. [OwnTracks](https://play.google.com/store/apps/details?id=org.owntracks.android) のアプリを Google Play から入れる。
3. mode を HTTP にする。
4. URL を `https://ashiato.ansanloms.org/pub` にする。
5. username と device ID を必ず入れる。アプリはこの 2 つを `X-Limit-U` / `X-Limit-D` header で送り、Recorder はそれで user と device を決める。入れないと `owntracks` / `phone` になる。
6. 電池の最適化から OwnTracks を外す。

## 読む側の API

- `GET /api/0/last`: 各端末の最新の位置。
- `GET /api/0/locations`: 位置の履歴。`user`、`device`、`from` で絞る。

```sh
curl 'https://ashiato.ansanloms.org/api/0/last'
curl 'https://ashiato.ansanloms.org/api/0/locations?user=<user>&device=<device>&from=2026-01-01'
```

ashiato と同じホストのコンテナ (todaimori の server 等) からも同じ URL で読める。genkan がホストの docker bridge からの接続を通すためである。

## 公開範囲

Recorder は認証を持たない。境界は genkan の Caddy の remote_ip による tailnet とホストの docker bridge への限定と、127.0.0.1 への bind である。tailnet 内の端末と同じホストのコンテナは、誰でも位置を送れ、履歴を読める。

Recorder は 127.0.0.1 にだけ公開しているので、LAN からは届かない。

broker は Recorder と違い、認証を持つ。パスワードと ACL で、匿名の接続は拒む。9001 は 127.0.0.1 にだけ公開しており、LAN からは届かない。1883 はホストに公開していない。

## 既存データの移行

移行元の Recorder の保存先から `rec`・`last`・`ghash` のディレクトリと `monitor` のファイルを移す。

1. genkan の Caddyfile に ashiato.ansanloms.org を追加して反映しておく (genkan の docs/setup.md)。
2. 移行元の Recorder を止める。受信を止めて、移している間にデータが増えないようにする。 同じ 8083 を使うので、止めないと新しい Recorder が起動できない。
3. 4 つをコピーする。

   ```sh
   cp -a <移行元>/rec <移行元>/last <移行元>/ghash <移行元>/monitor data/recorder/
   ```

4. 所有者を uid / gid 1000 に揃える。コピー元の所有者が違う場合は次が要る。

   ```sh
   sudo chown -R 1000:1000 data/recorder
   ```

5. `docker compose up -d` で起動する。
6. 端末の URL を `https://ashiato.ansanloms.org/pub` に変える。
