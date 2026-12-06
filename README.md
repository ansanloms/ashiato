# ashiato

スマホの OwnTracks (HTTP モード) が送る位置を受けて保存する、OwnTracks Recorder を動かす repo である。

位置を読む側とは別の repo に置いている。読む側の再起動や設定変更で、位置の受信が止まらないようにするためである。

## 構成

tailscale のサイドカーと Recorder は compose の network に置く。tailscale serve が `http://ashiato.<tailnet>/` を compose の network 越しに Recorder (`recorder:8083`) へ proxy する。host には port を出さない。Recorder は compose の bridge network で待ち受けるので、tailscale コンテナ、同じ compose network の他のコンテナ、docker host (コンテナ IP 経由) からは届く。tailscale の network namespace には入っていないので、tailnet の他の端末は `:8083` へ直接届かない。

保存先は `data/recorder/` である。git には入れない。

## 準備と起動

1. `.env.example` を `.env` にコピーして埋める。
2. `data/` を作業者で作り、その下の保存先を uid / gid 1000 で作る。Recorder は uid / gid 1000 で動く。作業者が uid 1000 でなければ `install` の行に `sudo` が要る。

   ```sh
   mkdir -p data
   install -d -o 1000 -g 1000 data/recorder
   ```

3. 起動する。

   ```sh
   docker compose up -d
   ```

## 端末の設定

OwnTracks のアプリで次を設定する。

1. mode を HTTP にする。
2. URL を `http://ashiato.<tailnet>/pub` にする。
3. username と device ID を必ず入れる。アプリはこの 2 つを `X-Limit-U` / `X-Limit-D` header で送り、Recorder はそれで user と device を決める。入れないと `owntracks` / `phone` になる。

## 読む側の API

- `GET /api/0/last`: 各端末の最新の位置。
- `GET /api/0/locations`: 位置の履歴。`user`、`device`、`from` で絞る。

```sh
curl 'http://ashiato.<tailnet>/api/0/last'
curl 'http://ashiato.<tailnet>/api/0/locations?user=<user>&device=<device>&from=2026-01-01'
```

## 公開範囲

Recorder は認証を持たない。tailnet 内で `ashiato` に届く端末は、誰でも位置を送れ、履歴を読める。境界は tailnet の ACL である。

host には port を出さないので、LAN からは届かない。tailnet の他の端末も `:8083` へは直接届かず、tailscale serve の 80 番だけが入口になる。

## 運用上の注意

`tailscale-state` volume を失う (`docker compose down -v`、host の移行等) と、tailscale は新しい node として登録される。古い `ashiato` が管理画面に残っていると、新しい node は `ashiato-1` のような別の名前になる。serve の設定は `ashiato.<tailnet>` 向けなので一致せず、受信が止まる。

再び起動する前に、Tailscale の管理画面で古い node を削除する。`down -v` は使わない。

## 既存データの移行

移行元の Recorder の保存先から `rec`・`last`・`ghash` のディレクトリと `monitor` のファイルを移す。

1. 移行元の Recorder を止める。受信を止めて、移している間にデータが増えないようにする。
2. 4 つをコピーする。

   ```sh
   cp -a <移行元>/rec <移行元>/last <移行元>/ghash <移行元>/monitor data/recorder/
   ```

3. 所有者を uid / gid 1000 に揃える。コピー元の所有者が違う場合は次が要る。

   ```sh
   sudo chown -R 1000:1000 data/recorder
   ```

4. `docker compose up -d` で起動する。
5. 端末の URL を新しいものに変える。
