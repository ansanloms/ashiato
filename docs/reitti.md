# Reitti の初期設定

Reitti の画面で行う設定をまとめる。compose の起動は [setup.md](setup.md) で済ませておく。

1. 前段の Caddy で公開する前に、ssh のポート転送等で `http://127.0.0.1:8084/setup` を開き、admin を作る。理由: admin のパスワードが空の間は、最初に開いた者が admin を作れる。
2. Settings > Geocoding で Paikka と OpenStreetMap Nominatim を無効にする。どちらも既定で有効で、無効にしないと滞在地点の座標が `geo.dedicatedcode.com` か `nominatim.openstreetmap.org` へ送られる。Paikka だけを無効にすると、Nominatim が代わりに使われる。
3. Settings > Integrations で OwnTracks Recorder を設定する。
   - base URL は `http://recorder:8083` にする。
   - user と device id は Recorder に記録されているものにする。
   - Basic 認証は空にする。
4. 同じ画面で、過去分を読み込む操作をする。
   - 位置が 1 つ取り込まれるまで、各同期は直近 5 分だけを取る。過去分の読み込みだけでは、読み込みと最初に取り込まれた位置の間の位置が入らない。
   - そのため、最初の取り込みの後に、過去分の読み込みをもう一度行う。同じ位置は重複として取り込まれないので、二重にはならない。
   - 同期は 10 分ごとに走る。
   - user・device・timestamp が同じ位置は、重複として取り込まれない。
   - 「位置が 1 つ取り込まれるまで直近 5 分だけを取る」挙動は、Reitti 5.13.4 のソース (`OwnTracksRecorderIntegrationService`) を読んだ結果である。実測はしていない。
5. 移動手段を設定する。
   - 既定は Walking・Cycling・Driving・Transit である。
   - Motorcycle は Settings の Transportation Modes から追加し、速度の範囲を決める。
   - Driving と範囲が重なるので、車との区別は timeline の trip から区間ごとに直す。
