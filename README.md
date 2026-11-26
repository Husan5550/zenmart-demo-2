# Zenmart — interaktiv demo do‘kon

Pixso dizayniga tayangan, HTML, CSS va vanilla JavaScript’da qurilgan demo do‘kon. Boshqaruvlar haqiqiy sahifa elementlari bo‘lib, demo ma’lumotlari shu brauzerning `localStorage` xotirasida saqlanadi.

## Ishga tushirish

Loyiha papkasida quyidagini ishga tushiring:

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory outputs/zenmart-site
```

Brauzerda [http://127.0.0.1:8765/](http://127.0.0.1:8765/) manzilini oching. Agar terminal joriy papkasi `outputs/zenmart-site` bo‘lsa, `--directory .` dan foydalaning.

## Sahifalar

- `home.html` — bosh sahifa, kategoriyalar va Top Selling karuseli
- `catalog.html` — qidiruv, kategoriya/brend/rang/narx filtrlari, saralash va sahifalanish
- `product.html?id=...` — mahsulot tafsilotlari, variantlar, sevimlilar, taqqoslash va xarid
- `cart.html`, `checkout.html`, `received.html`, `orders.html` — savatdan buyurtma tarixigacha bo‘lgan oqim
- `account.html`, `login.html`, `register.html` — demo profil, manzillar va saqlangan mahsulotlar
- `about.html`, `contact.html` — do‘kon haqida, FAQ va aloqa formasi

Demo kuponlar: `ZEN10` (10% chegirma), `FREESHIP` (yetkazish bepul).

Haqiqiy server, email yuborish yoki to‘lov tizimi ulanmagan; checkout faqat demo buyurtma yaratadi.
