# クマーナ情報室（info.ecoaz.jp）

非公開。有限会社エコアズの情報サイト。

- `site/` の中身がそのまま info.ecoaz.jp に置かれる。
- `draft` = 下書きの枝。ここでは何も公開されない。
- `main` = 本番の枝。ここに入ると GitHub Actions がさくらのサーバーへ自動転送する。
- 公開は広報の監督の判断のあと、`draft` から `main` へのプルリクエストを取り込んで行う。
- 戻すとき: 取り込んだプルリクエストの「Revert」を押して取り込む（1操作で前の状態に戻り、自動で再転送される）。

転送に使う値は GitHub の Secrets に入れる（SAKURA_HOST / SAKURA_USER / SAKURA_KEY / SAKURA_PATH / SAKURA_KNOWN_HOSTS）。SAKURA_PATH は /home/…/www/info 以外だと転送を中止する。このリポジトリに鍵やパスワードは書かない。
