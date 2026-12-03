# ZAYAN — onlayn do'kon (sinov versiyasi)

To'y va tadbir bezaklari uchun oddiy onlayn do'kon: katalog, rang tanlash, qidiruv, savatcha va Telegram orqali buyurtma.
Hech qanday server yoki baza kerak emas — bitta `index.html` fayl, GitHub Pages'da bepul ishlaydi.

## GitHub Pages'da ochish

1. GitHub'da repozitoriy oching (masalan `zayan-shop`) yoki ustoz bilan umumiy repozitoriyga kiring.
2. **Add file → Upload files** orqali `index.html` va `README.md` ni yuklang → **Commit changes**.
3. **Settings → Pages** bo'limiga o'ting.
4. **Source**: `Deploy from a branch`, **Branch**: `main`, papka: `/ (root)` → **Save**.
5. 1–2 daqiqadan so'ng sayt shu manzilda ochiladi:
   `https://<github-login>.github.io/zayan-shop/`

Buyruq qatori orqali:

```bash
git init
git add index.html README.md
git commit -m "ZAYAN onlayn do'kon: sinov versiyasi"
git branch -M main
git remote add origin https://github.com/<login>/zayan-shop.git
git push -u origin main
```

## Nima qila oladi

- Model kartalari, toifa bo'yicha filtr va qidiruv
- Har bir model uchun rang tanlash
- Savatcha (sahifa yopilsa ham saqlanadi — `localStorage`)
- Bezak paketlari (STANDART / PREMIUM / INDIVIDUAL)
- Buyurtma: ism, telefon, sana, hudud → tayyor matn Telegram'da `@zayan_admin` ga ochiladi

## Qanday o'zgartiriladi

`index.html` ichidagi `<script>` boshida ikkita ro'yxat bor:

- `PRODUCTS` — modellar: nomi, toifasi, narxi, tavsifi, ranglari
- `PACKAGES` — paketlar

`demo: true` bo'lgan modellarning narxi taxminiy (saytda `*` bilan ko'rinadi) — haqiqiy narxni yozib, `demo` ni o'chiring.
Telegram manzili: `const TELEGRAM = "zayan_admin";`

## Keyingi qadamlar (ustoz bilan)

- Kartalardagi SVG rasm o'rniga haqiqiy fotosuratlar (`images/` papka)
- Telegram bot orqali buyurtmani avtomatik qabul qilish
- To'lov tizimi (Click / Payme) ulash
