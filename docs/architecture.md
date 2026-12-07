# サーバ構成

ashiato の compose が動かすもの、外への口、経路、依存関係をまとめる。準備と起動、端末の設定、ACL の中身は [README](../README.md) に書く。

`<ashiato のホスト>` と `<broker のホスト>` は、genkan (https://github.com/ansanloms/genkan) で割り当てたホスト名に読み替える。

## 構成図

```mermaid
flowchart LR
  phone_http["端末 (HTTP モード)"]
  phone_mqtt["端末 (MQTT モード)"]
  reader["読む側 (todaimori 等)"]

  subgraph genkan["genkan の Caddy"]
    caddy_ashiato["https://&lt;ashiato のホスト&gt;"]
    caddy_broker["wss://&lt;broker のホスト&gt;"]
  end

  subgraph ashiato["ashiato の compose"]
    recorder["Recorder<br/>127.0.0.1:8083"]
    mosquitto["mosquitto<br/>9001 (WebSocket、127.0.0.1)<br/>1883 (TCP、network 内のみ)"]
  end

  subgraph data["data/"]
    data_recorder["recorder/<br/>位置"]
    data_passwd["mosquitto/passwd/<br/>パスワード"]
    data_mqtt["mosquitto/data/<br/>セッションとキュー"]
  end

  phone_http -- "POST /pub" --> caddy_ashiato
  reader -- "GET /api/0/*" --> caddy_ashiato
  caddy_ashiato --> recorder

  phone_mqtt <-- "位置の publish<br/>cmd の受信" --> caddy_broker
  caddy_broker --> mosquitto
  recorder -- "owntracks/# を購読<br/>(1883)" --> mosquitto
  reader -. "owntracks/+/+/cmd に publish" .-> mosquitto

  recorder --> data_recorder
  mosquitto --> data_passwd
  mosquitto --> data_mqtt
```

読む側が cmd を publish する経路 (点線) は、まだ決まっていない。broker の ACL で `todaimori` に書き込みを許しているだけである。

## コンテナ

| サービス    | image                                     | ホストへの公開   | uid  |
| ----------- | ----------------------------------------- | ---------------- | ---- |
| `recorder`  | `docker.io/owntracks/recorder:1.0.7`      | `127.0.0.1:8083` | 1000 |
| `mosquitto` | `docker.io/eclipse-mosquitto:2.1.4-alpine` | `127.0.0.1:9001` | 1000 |

mosquitto の 1883 はホストに公開しない。同じ compose の network 内のコンテナ (Recorder) だけが使う。

保存先は次のとおりである。どれも git には入れない (clone には `.gitkeep` だけが入る)。

- `data/recorder/`: Recorder が受けた位置。user と device ごとに分かれる。
- `data/mosquitto/passwd/`: broker のパスワードファイル。
- `data/mosquitto/data/`: broker が永続化するセッションとキュー。

設定と ACL は `mosquitto/` に置き、broker には読み取り専用で渡す。

## 経路

### 位置 (端末からサーバへ)

位置は 2 つの経路で受ける。どちらで受けた位置も同じ `data/recorder/` に、user と device ごとに保存する。

- HTTP: HTTP モードの端末が `https://<ashiato のホスト>/pub` に POST する。genkan の Caddy が `127.0.0.1:8083` へ proxy する。
- MQTT: MQTT モードの端末が `wss://<broker のホスト>` (port 443) に繋ぎ、`owntracks/<username>/<deviceId>` に publish する。genkan の Caddy が `127.0.0.1:9001` へ proxy する。Recorder は 1883 で broker に繋ぎ、`owntracks/#` を購読して受ける。

Recorder は client id を `ashiato-recorder` に固定し、clean session false で繋ぐ。そのため Recorder が止まっている間に QoS 1 以上で publish された位置は、再接続したときに受け取れる。受け取れるのは、broker が client ごとに残せる件数 (mosquitto の `max_queued_messages`、既定 1000) までである。

### cmd (サーバから端末へ)

端末へ設定 (`setConfiguration` 等) を送る経路は、MQTT の `owntracks/<username>/<deviceId>/cmd` だけである。HTTP モードの端末には、サーバから設定を送れない。経緯は ansanloms/ashiato#2 にある。

- cmd を publish できるのは broker のユーザ `todaimori` である。
- Recorder には cmd を読ませない。cmd が rec ファイルに位置と並んで書かれてしまうためである。
- 端末は clean session false で、client id を変えずに繋ぐ。そのため、圏外の端末宛てに QoS 1 以上で publish した cmd は、再接続まで broker のキューに残る。broker の `persistent_client_expiration` は既定の「期限なし」なので、接続していない端末のセッションは消えない。

### 読み取り

読む側は `https://<ashiato のホスト>/api/0/*` で位置を読む。API の一覧は README にある。同じホストのコンテナからも同じ URL で読める。genkan がホストの docker bridge からの接続を通すためである。

## 公開範囲と認証

Recorder は認証を持たない。境界は 2 つある。genkan の Caddy が remote_ip で接続元を tailnet とホストの docker bridge に限ること、そして 127.0.0.1 への bind である。tailnet 内の端末と同じホストのコンテナは、誰でも位置を送れ、履歴を読める。

Recorder は 127.0.0.1 にだけ公開しているので、LAN からは届かない。

broker は Recorder と違い、認証を持つ。パスワードと ACL で、匿名の接続は拒む。9001 は 127.0.0.1 にだけ公開しており、LAN からは届かない。1883 はホストに公開していない。

## broker への依存

Recorder は MQTT も使うので、broker に依存する。

- broker が止まっている、または `OTR_PASS` が broker の `recorder` のパスワードと合わない場合、Recorder は起動時に終了する。HTTP の受信 (`/pub`) と読む側の API (`/api/0/*`) も止まる。
- 起動後に MQTT の接続が異常になると、Recorder は 10 秒ごとに再接続を試みる。その間隔の合間にしか HTTP を処理しないので、HTTP の応答が最大で 10 秒ほど遅れる。

compose では、mosquitto が healthy になってから Recorder を起動する。healthy は 1883 が TCP 接続を受け付けることだけを見る。`recorder` のユーザがあるか、`OTR_PASS` が合っているかは見ないので、ユーザが無い、またはパスワードが違うと、Recorder はそれでも起動時に終了する。

起動時の終了と 10 秒の遅れは、Recorder 1.0.7 のソース (recorder.c) を読んだ結果である。HTTP の待ち受けより先に `mosquitto_connect` を呼ぶ。メインループは MQTT の接続を 10 秒ごとに再試行する。実測はしていない。

## broker の永続化

broker は `persistence true` で、セッションとキューを `data/mosquitto/data/` に書く。broker を正常に止めて再起動したときは、セッションとキューが残る。crash や停電では、`autosave_interval` (既定 1800 秒) の間の変更が失われる。
