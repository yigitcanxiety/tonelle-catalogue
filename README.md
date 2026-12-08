# Tonelle catalogue

Makeup shade list used by the Tonelle app for product suggestions (lipstick, blush, eyeshadow).
The app downloads `products.json` and merges it with its bundled list.

Tonelle uygulamasının ürün önerilerinde kullandığı makyaj tonu listesi (ruj, allık, far).
Uygulama `products.json` dosyasını indirir ve içindeki listeyle birleştirir.

## Format

```json
{
  "version": 1,
  "updated": "2026-12-08",
  "products": [
    {
      "id": "flormar-sheer-up-ruj-001-harmony",
      "kind": "lip",
      "brand": "Flormar",
      "product": "Sheer Up Ruj",
      "shade": "001 Harmony",
      "hex": "#D48A81",
      "markets": ["TR"],
      "query": { "tr": "Flormar Sheer Up Ruj 001 Harmony" }
    }
  ]
}
```

- `kind`: `lip`, `blush` or `eyeshadow`.
- `hex`: the colour shown in the brand's own shade selector. It is a screen swatch, not a
  measurement of the product, and can differ from the real product (sheer, glossy and shimmer
  shades in particular).
- `markets`: `TR` and/or `GB`, where the shade is listed.
- `query`: store search text that finds the shade in that market.

## Notes

- Entries are suggestions for app users, not endorsements. Tonelle is not affiliated with the
  brands or stores named here.
- Brand and product names belong to their owners and are used only to identify the products.
- To correct or remove an entry, open an issue or write to support@tonelleapp.com.
