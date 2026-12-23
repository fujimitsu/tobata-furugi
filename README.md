# tobata-furugi

古着屋「戸畑無人古着店」の公開サイト (GitHub Pages)。URL: https://tobata-furugi.com/ (独自ドメイン。`CNAME` は GitHub が管理するので消さない)。旧 URL `https://fujimitsu.github.io/tobata-furugi/` は GitHub が新しいドメインへ転送する (このリポジトリを消す・名前を変えると転送が切れる)。アプリのサイトは `https://app.tobata-furugi.com/` (別リポジトリ `furugi-site`)

- `index.html`: 1ページだけのサイト。CSS もこのファイルの中にある
- `assets/shop-*.webp`: 店の写真 (`furugi-site/assets/` と同じもの)
- `sitemap.xml`: 検索エンジン用。場所は `robots.txt` で伝えている
- `robots.txt`: 検索エンジン用 (ドメイン直下でないと効かない)
- `get/`: アプリのダウンロードページ (`https://app.tobata-furugi.com/get/`) へ転送するだけのページ。2026-12-23 に旧 URL `fujimitsu.github.io/furugi-site/get/` が一時的にこのドメインへ転送されていたため、その間に届いた共有リンク・QR コードを `?ref=` ごと移す。検索には出さない (noindex)
- `app-ads.txt`: アプリの AdMob 用。`furugi-site` の直下にも同じものを置いている (中身を変えるときは両方直す)
- アプリのサイトへのリンクには `?ref=tobata-shop` を付けている (GoatCounter で流入元を見分けるため)
- 住所・営業時間を変えたら、本文・フッター・JSON-LD (ClothingStore) の3か所を直す。Google ビジネスプロフィールの情報もそろえる
