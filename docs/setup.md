# 準備と起動

1. Recorder・mosquitto・Reitti・postgis・redis は uid と gid 1000 で動く。作業者が uid 1000 でなければ、`data/` の所有者を変える。tile-cache は root で動き、`data/` を使わない。

   ```sh
   sudo chown -R 1000:1000 data/recorder data/mosquitto data/reitti
   ```

2. `.env` を作り、`OTR_PASS` に broker のユーザ `recorder` のパスワードを、`POSTGIS_PASSWORD` に Reitti の DB の任意のパスワードを、単一引用符で囲んで書く。書き方の注意は `.env.example` にある。

   ```sh
   cp .env.example .env
   ```

3. broker のユーザを作る。ユーザは端末ごとの username と、`mosquitto/acl` に書いてあるユーザである。`recorder` のパスワードは手順 2 と同じにする。`-c` はファイルを新しく作るので、最初のユーザにだけ付ける。

   ```sh
   docker compose run --rm mosquitto mosquitto_passwd -c /mosquitto/passwd/passwd <user>
   docker compose run --rm mosquitto mosquitto_passwd /mosquitto/passwd/passwd <user>
   ```

   起動中の broker にユーザを足したときは、再読み込みする。

   ```sh
   docker compose kill -s HUP mosquitto
   ```

4. ACL ファイルの権限を絞る。誰でも読める ACL ファイルには mosquitto が警告を出す。

   ```sh
   chmod 0600 mosquitto/acl
   sudo chown 1000:1000 mosquitto/acl
   ```

5. 起動する。

   ```sh
   docker compose up -d
   ```

6. 続けて、[reitti.md](reitti.md) の手順で Reitti の初期設定をする。
