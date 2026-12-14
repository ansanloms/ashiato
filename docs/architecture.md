# サーバ構成

ashiato の compose が動かすもの、外への口、経路、依存関係をまとめる。準備と起動は [setup.md](setup.md)、端末の設定は [device.md](device.md) にある。

`<ashiato のホスト>`、`<broker のホスト>`、`<reitti のホスト>` は前段のリバースプロキシ (Caddy) に割り当てたホスト名に読み替える。

## 構成図

```mermaid
flowchart LR
  phone_http["端末 (HTTP モード)"]
  phone_mqtt["端末 (MQTT モード)"]
  reader["読む側"]

  subgraph proxy["前段の Caddy"]
    caddy_ashiato["https://&lt;ashiato のホスト&gt;"]
    caddy_broker["wss://&lt;broker のホスト&gt;"]
    caddy_reitti["https://&lt;reitti のホスト&gt;"]
  end

  subgraph ashiato["ashiato の compose"]
    recorder["Recorder<br/>127.0.0.1:8083"]
    mosquitto["mosquitto<br/>9001 (WebSocket、127.0.0.1)<br/>1883 (TCP、network 内のみ)"]
    reitti["Reitti<br/>127.0.0.1:8084"]
    postgis["PostGIS"]
    redis["Redis"]
    tile_cache["tile-cache"]
  end

  subgraph data["data/"]
    data_recorder["recorder/<br/>位置"]
    data_passwd["mosquitto/passwd/<br/>パスワード"]
    data_mqtt["mosquitto/data/<br/>セッションとキュー"]
    data_reitti["reitti/<br/>Reitti の DB と状態"]
  end

  phone_http -- "POST /pub" --> caddy_ashiato
  reader -- "GET /api/0/*" --> caddy_ashiato
  caddy_ashiato --> recorder

  phone_mqtt <-- "位置の publish<br/>cmd の受信" --> caddy_broker
  caddy_broker --> mosquitto
  recorder -- "owntracks/# を購読<br/>(1883)" --> mosquitto
  reader -- "owntracks/+/+/cmd に publish" --> caddy_broker

  reader -- "https://&lt;reitti のホスト&gt;" --> caddy_reitti
  caddy_reitti --> reitti
  reitti -- "HTTP pull (10 分ごと)" --> recorder
  reitti --> postgis
  reitti --> redis
  reitti --> tile_cache

  recorder --> data_recorder
  mosquitto --> data_passwd
  mosquitto --> data_mqtt
  reitti --> data_reitti
  postgis --> data_reitti
  redis --> data_reitti
```

## 経路

### 位置 (端末からサーバへ)

位置は 2 つの経路で受ける。どちらで受けた位置も同じ `data/recorder/` に、user と device ごとに保存する。

- HTTP: HTTP モードの端末が `https://<ashiato のホスト>/pub` に POST する。前段の Caddy が `127.0.0.1:8083` へ proxy する。
- MQTT: MQTT モードの端末が `wss://<broker のホスト>` (port 443) に繋ぎ、`owntracks/<username>/<deviceId>` に publish する。前段の Caddy が `127.0.0.1:9001` へ proxy する。Recorder は 1883 で broker に繋ぎ、`owntracks/#` を購読して受ける。

### cmd (サーバから端末へ)

端末へ設定 (`setConfiguration` 等) を送る経路は、MQTT の `owntracks/<username>/<deviceId>/cmd` だけである。HTTP モードの端末にはサーバから設定を送れない。読む側は前段の Caddy を経由して `wss://<broker のホスト>` に繋ぎ、cmd の topic に書けるユーザで publish する。経緯は ansanloms/ashiato#2 にある。

### 読み取り

読む側は `https://<ashiato のホスト>/api/0/*` で位置を読む。API の一覧は README にある。同じホストのコンテナからも同じ URL で読める。前段の Caddy がホストの docker bridge からの接続を通すためである。

### Reitti が位置を取る経路

Reitti は compose の network 内の `http://recorder:8083` を 10 分ごとに pull する。前段の Caddy を通らない。

## 公開範囲と認証

Recorder は認証を持たない。境界は 2 つある。前段の Caddy が remote_ip で接続元を tailnet とホストの docker bridge に限ることと、127.0.0.1 への bind である。tailnet 内の端末と同じホストのコンテナは、誰でも位置を送れ、履歴を読める。127.0.0.1 にだけ公開しているので、LAN からは届かない。

broker は Recorder と違い、認証を持つ。パスワードと ACL で、匿名の接続は拒む。9001 は 127.0.0.1 にだけ公開しており、LAN からは届かない。1883 はホストに公開していない。

Reitti は自前のログインを持つ。127.0.0.1:8084 にだけ公開し、postgis と redis は host に公開しない。初期設定 (`/setup`) を済ませるまでは、到達できる者が admin を作れる。手順は [reitti.md](reitti.md) にある。

Reitti は外へ次の通信を出す。

- 地図タイル: tile-cache が `tiles.dedicatedcode.com` から取る。
- 逆ジオコード: Paikka (`geo.dedicatedcode.com`) か OpenStreetMap Nominatim (`nominatim.openstreetmap.org`) に滞在地点の座標を送る。どちらも既定で有効で、無効にする手順は [reitti.md](reitti.md) にある。
- 更新確認: GitHub の API を呼ぶ。
- 路上写真 (Panoramax): `api.panoramax.xyz` を呼ぶ。既定で有効で、無効にするには `compose.yaml` の reitti の `environment` に `PANORAMAX_BASE_URL: ""` を足す。`compose.yaml` はこの変数を reitti に渡していないので、`.env` に書いても効かない。

tile-cache だけ root で動く。公式の image の entrypoint が `/etc/nginx` に書き、80 番で待ち受けるためである。

## broker への依存

Recorder は MQTT も使うので、broker に依存する。

- broker が止まっている、または `OTR_PASS` が broker の `recorder` のパスワードと合わない場合、Recorder は起動時に終了する。HTTP の受信 (`/pub`) と読む側の API (`/api/0/*`) も止まる。
- 起動後に MQTT の接続が異常になると、Recorder は 10 秒ごとに再接続を試みる。その間隔の合間にしか HTTP を処理しないので、HTTP の応答が最大で 10 秒ほど遅れる。

compose では、mosquitto が healthy になってから Recorder を起動する。healthy は 1883 が TCP 接続を受け付けることだけを見る。`recorder` のユーザがあるかと `OTR_PASS` が合っているかは見ない。そのため、ユーザが無いかパスワードが違うと、Recorder はそれでも起動時に終了する。

起動時の終了と 10 秒の遅れは Recorder 1.0.7 のソース (recorder.c) を読んだ結果である。HTTP の待ち受けより先に `mosquitto_connect` を呼ぶ。メインループは MQTT の接続を 10 秒ごとに再試行する。実測はしていない。

## Reitti の依存

Reitti は postgis・redis・tile-cache に依存する。Recorder には依存させない。

- compose では、postgis と redis が healthy になってから Reitti を起動する。tile-cache は起動だけを待つ。
- tile-cache が外の `tiles.dedicatedcode.com` に出られない間は、地図の背景が出ないだけで Reitti は動く。
- Recorder が止まっている間は、pull が失敗するだけで Reitti は動く。復帰後の pull は `lastSuccessfulFetch` 以降を取る。

Recorder が止まっている間と復帰後の挙動は Reitti 5.13.4 のソースを読んだ結果である。実測はしていない。
