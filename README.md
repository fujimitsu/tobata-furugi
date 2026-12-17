# tobata-furugi

古着屋「戸畑無人古着店」の公開サイト (GitHub Pages)。URL: https://fujimitsu.github.io/tobata-furugi/

- `index.html`: 1ページだけのサイト。CSS もこのファイルの中にある
- `assets/shop-*.webp`: 店の写真 (`furugi-site/assets/` と同じもの)
- `sitemap.xml`: 検索エンジン用。`robots.txt` はドメイン直下でないと効かないため、別リポジトリ `fujimitsu.github.io` の `robots.txt` に `Sitemap:` の行を足している
- アプリのサイトへのリンクには `?ref=tobata-shop` を付けている (GoatCounter で流入元を見分けるため)
- 住所・営業時間を変えたら、本文・フッター・JSON-LD (ClothingStore) の3か所を直す。Google ビジネスプロフィールの情報もそろえる
