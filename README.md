# ashiato

スマホの OwnTracks (HTTP / MQTT モード) が送る位置を受けて保存する、OwnTracks Recorder を動かす repo である。

位置を読む側とは別の repo に置いている。読む側の再起動や設定変更で、位置の受信が止まらないようにするためである。

## 構成

genkan (https://github.com/ansanloms/genkan) の Caddy が `https://<ashiato のホスト>` を受け、`127.0.0.1:8083` へ proxy する。Recorder はホストには 127.0.0.1 だけに公開する。`<ashiato のホスト>` と `<broker のホスト>` は、genkan で割り当てたホスト名に読み替える。

保存先は `data/recorder/` である。git には入れない。

同じ compose に MQTT broker (Mosquitto) を置く。Recorder は次の 2 つの経路で位置を受ける。

- HTTP: HTTP モードの端末が `/pub` に送る。
- MQTT: MQTT モードの端末が broker に publish した位置を、Recorder が broker から購読して受ける。

どちらで受けた位置も同じ `data/recorder/` に、user と device ごとに保存する。

broker は、サーバから端末へ cmd (setConfiguration 等) を送る経路にもなる (ansanloms/ashiato#2)。

- 9001 (WebSocket): 端末が繋ぐ。genkan の Caddy が proxy する (ansanloms/genkan#6)。ホストには 127.0.0.1 だけに公開する。
- 1883 (TCP): この compose の network 内のコンテナだけが使う。ホストには公開しない。

設定と ACL は `mosquitto/` に置く。パスワードと永続化データは `data/mosquitto/` に置く。git には入れない。

## 準備と起動

1. `data/recorder/`・`data/mosquitto/passwd/`・`data/mosquitto/data/` は clone に含まれる (中身の無い `.gitkeep` だけを git に入れてある)。Recorder と mosquitto は uid / gid 1000 で動く。git が作ったディレクトリの所有者は clone した人になる。作業者が uid 1000 なら何もしなくてよい。そうでなければ次を実行する。

   ```sh
   sudo chown -R 1000:1000 data/recorder data/mosquitto
   ```

   `rm -rf` などでこれらのディレクトリを消すと `.gitkeep` も消える。compose は bind mount の元が無いと作らず、コンテナが起動できない。`docker compose up -d` の前に `git checkout -- data/` で戻し、所有者を上と同じに直す。

2. `.env` を作り、`recorder` のパスワードを `OTR_PASS` に書く。Recorder が broker に繋ぐときに使う。`.env` は git に入れない。compose.yaml が `OTR_PASS` を必須にしているので、`.env` が無いと、次の手順の `docker compose run` を含む全ての `docker compose` が失敗する。値は単一引用符で囲む (`OTR_PASS='...'`)。compose は引用符の無い値の `$` を展開し、` #` 以降をコメントとして扱う。単一引用符の中に単一引用符は書けないので、パスワードに単一引用符を含めない。`.env.example` の値は空なので、パスワードに置き換える。ここに書いたパスワードは、次の手順で broker のユーザ `recorder` に設定するパスワードと同じにする。

   ```sh
   cp .env.example .env
   ```

3. broker のユーザを作る。パスワードは対話で入れる。`-b` で引数に渡すとシェルの履歴に残る。最初のユーザだけ `-c` を付ける。`-c` は新しいファイルを作るだけで、ファイルが既にあるとエラーになる。2 人目からは付けない。作り直すときは `data/mosquitto/passwd/passwd` を先に消す。

   ```sh
   docker compose run --rm mosquitto mosquitto_passwd -c /mosquitto/passwd/passwd <user>
   docker compose run --rm mosquitto mosquitto_passwd /mosquitto/passwd/passwd <user>
   ```

   ユーザは端末ごとの username、`todaimori`、`recorder` である。`recorder` のパスワードは、手順 2 で `.env` に書いたものにする。broker の起動中にユーザを足したときは、再読み込みしないとログインできない。初回の起動前には要らない。

   ```sh
   docker compose kill -s HUP mosquitto
   ```

4. ACL ファイルの権限を絞る。mosquitto 2.1.4 は、誰でも読めるファイルと、所有者が broker の uid でないファイルに警告を出す。将来の版では読み込みを拒む。`0700` にすると git が実行ビットを記録するので `0600` にする。作業者が uid 1000 でなければ所有者も変える。

   ```sh
   chmod 0600 mosquitto/acl
   sudo chown 1000:1000 mosquitto/acl
   ```

5. 起動する。mosquitto が healthy になってから Recorder が起動する。healthy は 1883 が TCP 接続を受け付けることだけを見る。`recorder` のユーザがあるか、`OTR_PASS` が合っているかは見ないので、ユーザが無い、またはパスワードが違うと、Recorder は起動時に終了する。

   ```sh
   docker compose up -d
   ```

## broker の ACL

`mosquitto/acl` で決める。

- 端末: 自分の username の下だけ読み書きできる。`owntracks/<username>/#` である。Android は `owntracks/<username>/<deviceId>` に publish し、`owntracks/<username>/<deviceId>/cmd` を subscribe する。
- `todaimori`: `owntracks/+/+/cmd` に書ける。端末へ cmd を送る側である。
- `recorder`: `owntracks/#` を読める。ただし `owntracks/+/+/cmd` は読めない。Recorder が cmd を購読すると、rec ファイルに位置と並んで書かれてしまうためである。Recorder が MQTT で繋ぐときに使う。

端末の username は `mosquitto_passwd` で作ったユーザ名と一致させる。

## 端末の設定

端末は HTTP モードか MQTT モードのどちらかで繋ぐ。どちらも位置は同じ `data/recorder/` に、user と device ごとに保存する。既存の HTTP の位置も、そのまま使える。

共通の手順は次のとおり。

1. tailscale のアプリで同じ tailnet に入る。genkan は tailnet の外からの接続を通さない。
2. [OwnTracks](https://play.google.com/store/apps/details?id=org.owntracks.android) のアプリを Google Play から入れる。
3. 電池の最適化から OwnTracks を外す。

### HTTP モード

Preferences > Connection で次を設定する。

1. mode を HTTP にする。
2. URL を `https://<ashiato のホスト>/pub` にする。
3. username と device ID を必ず入れる。アプリはこの 2 つを `X-Limit-U` / `X-Limit-D` header で送り、Recorder はそれで user と device を決める。入れないと `owntracks` / `phone` になる。

### MQTT モード

Preferences > Connection で次を設定する。

1. mode を MQTT にする。
2. host を `<broker のホスト>`、port を `443` にする。
3. WebSocket と TLS を有効にする。
4. Username と Password に、`mosquitto_passwd` で作ったユーザを入れる。Username は topic の user の部分になる (`owntracks/<username>/<deviceId>`)。ACL の `%u` と照合されるので、broker のユーザ名と一致させる。
5. Identification > Device ID を入れる。topic の device の部分になる。
6. Client ID を一度決めて、以後変えない。broker は Client ID でセッションを区別し、圏外の端末宛ての cmd をそのセッションのキューに残す。変えると別のセッションになり、キューに残った cmd は届かない。既定は username と Device ID を連結し、小文字にして、単語に使える文字以外を除いたものである。
7. サーバ側から設定を切り替えたいときは、Remote Configuration (リモートコマンド) を有効にする。cmd は `owntracks/<username>/<deviceId>/cmd` に届く。

## broker への依存

Recorder は MQTT も使うので、broker に依存する。

- broker が止まっている、または `OTR_PASS` が broker の `recorder` のパスワードと合わない場合、Recorder は起動時に終了する。HTTP の受信 (`/pub`) と読む側の API (`/api/0/*`) も止まる。
- 起動後に MQTT の接続が異常になると、Recorder は 10 秒ごとに再接続を試みる。その間隔の合間にしか HTTP を処理しないので、HTTP の応答が最大で 10 秒ほど遅れる。

compose では、mosquitto が healthy になってから Recorder を起動する。healthy は 1883 が TCP 接続を受け付けることだけを見る。`recorder` のユーザがあるか、`OTR_PASS` が合っているかは見ないので、ユーザが無い、またはパスワードが違うと、Recorder はそれでも起動時に終了する。

起動時の終了と 10 秒の遅れは、Recorder 1.0.7 のソース (recorder.c) を読んだ結果である。HTTP の待ち受けより先に `mosquitto_connect` を呼ぶ。メインループは MQTT の接続を 10 秒ごとに再試行する。実測はしていない。

## 読む側の API

- `GET /api/0/last`: 各端末の最新の位置。
- `GET /api/0/locations`: 位置の履歴。`user`、`device`、`from` で絞る。

```sh
curl 'https://<ashiato のホスト>/api/0/last'
curl 'https://<ashiato のホスト>/api/0/locations?user=<user>&device=<device>&from=2026-01-01'
```

ashiato と同じホストのコンテナ (todaimori の server 等) からも同じ URL で読める。genkan がホストの docker bridge からの接続を通すためである。

## 公開範囲

Recorder は認証を持たない。境界は genkan の Caddy の remote_ip による tailnet とホストの docker bridge への限定と、127.0.0.1 への bind である。tailnet 内の端末と同じホストのコンテナは、誰でも位置を送れ、履歴を読める。

Recorder は 127.0.0.1 にだけ公開しているので、LAN からは届かない。

broker は Recorder と違い、認証を持つ。パスワードと ACL で、匿名の接続は拒む。9001 は 127.0.0.1 にだけ公開しており、LAN からは届かない。1883 はホストに公開していない。

## 既存データの移行

移行元の Recorder の保存先から `rec`・`last`・`ghash` のディレクトリと `monitor` のファイルを移す。

1. genkan の Caddyfile に `<ashiato のホスト>` を追加して反映しておく (genkan の docs/setup.md)。
2. 移行元の Recorder を止める。受信を止めて、移している間にデータが増えないようにする。 同じ 8083 を使うので、止めないと新しい Recorder が起動できない。
3. 4 つをコピーする。

   ```sh
   cp -a <移行元>/rec <移行元>/last <移行元>/ghash <移行元>/monitor data/recorder/
   ```

4. 所有者を uid / gid 1000 に揃える。コピー元の所有者が違う場合は次が要る。

   ```sh
   sudo chown -R 1000:1000 data/recorder
   ```

5. 「準備と起動」の手順 2 から 4 (`.env` の `OTR_PASS`、`recorder` を含む broker のユーザ、ACL の権限) を済ませておく。
6. `docker compose up -d` で起動する。
7. HTTP モードの端末は、URL を `https://<ashiato のホスト>/pub` に変える。
