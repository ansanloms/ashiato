# ashiato

スマホの OwnTracks (HTTP モード) が送る位置を受けて保存する、OwnTracks Recorder を動かす repo である。

位置を読む側とは別の repo に置いている。読む側の再起動や設定変更で、位置の受信が止まらないようにするためである。

## 構成

genkan (https://github.com/ansanloms/genkan) の Caddy が `https://ashiato.ansanloms.org` を受け、`127.0.0.1:8083` へ proxy する。Recorder はホストには 127.0.0.1 だけに公開する。

保存先は `data/recorder/` である。git には入れない。

## 準備と起動

1. `data/` を作業者で作り、その下の保存先を uid / gid 1000 で作る。Recorder は uid / gid 1000 で動く。作業者が uid 1000 でなければ `install` の行に `sudo` が要る。

   ```sh
   mkdir -p data
   install -d -o 1000 -g 1000 data/recorder
   ```

2. 起動する。

   ```sh
   docker compose up -d
   ```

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

ceres 上のコンテナ (todaimori の server 等) からも同じ URL で読める。genkan が ceres の docker bridge からの接続を通すためである。

## 公開範囲

Recorder は認証を持たない。境界は genkan の Caddy の remote_ip による tailnet と ceres の docker bridge への限定と、127.0.0.1 への bind である。tailnet 内の端末と ceres 上のコンテナは、誰でも位置を送れ、履歴を読める。

Recorder は 127.0.0.1 にだけ公開しているので、LAN からは届かない。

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
