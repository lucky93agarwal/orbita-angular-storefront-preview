# Customizing Orbita — step by step

This guide uses the real file paths and code of the Orbita Angular storefront (v1.5). Every step is small and needs no changes to the page components.

> **Requirements:** Node.js 22+, npm. Run the kit with `npm install` and `npm start`, then open `http://localhost:4200`.

---

## 1. Rebrand: store name, logo and tagline

Almost everything a buyer changes lives in **one file**: `src/app/kit.config.ts`.

```ts
// src/app/kit.config.ts
export const kitConfig: KitConfig = {
  brand: {
    name: 'Lumen Store',                       // header, footer, page titles
    tagline: 'Everyday shoes, made to last',
    logo: '/brand/logo.svg',                   // '' = text logo with the orbit ring
    supportEmail: 'help@lumen.example',
    heroImage: '/demo-assets/placeholders/hero.svg',
  },
  // …
};
```

- Put your logo in `public/brand/logo.svg`. The header shows it at 28 px high (`src/app/layout/logo.ts`).
- Browser icons are plain files: replace `public/favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, and edit `public/manifest.webmanifest`.
- Turn whole features on or off in `kitConfig.features` (wishlist, compare, lookbook, sellerShops, rewards, support, …). Routes and menu links disappear with them.

## 2. Colours, radius and fonts

All colours are CSS variables in **`src/styles/tokens.css`**. Tailwind utilities (`bg-surface`, `text-muted`, `rounded-xl`…) and every component read them.

```css
/* src/styles/tokens.css */
:root {
  --orb-accent: #1f3a5f;      /* primary buttons */
  --orb-accent-fg: #ffffff;
  --orb-accent-2: #e2b04a;    /* sale / notices */
  --orb-sale: #c4261b;

  --orb-bg: #f7f5f0;
  --orb-surface: #ffffff;
  --orb-surface-2: #eeebe4;   /* grey behind product photos */
  --orb-fg: #151515;
  --orb-muted: #6a665c;
  --orb-border: #e2ded4;

  --orb-radius-md: 0.75rem;
  --orb-radius-pill: 999px;
}
```

**Fonts.** The kit ships with Inter (variable) and IBM Plex Sans Arabic via `@fontsource`. To use another font:

```bash
npm install @fontsource-variable/manrope
```

```css
/* src/styles.css */
@import '@fontsource-variable/manrope';
```

```css
/* src/styles/tokens.css */
:root {
  --orb-font-display: 'Manrope Variable', ui-sans-serif, system-ui, sans-serif;
  --orb-font-body: 'Manrope Variable', ui-sans-serif, system-ui, sans-serif;
}
```

## 3. Dark mode

Dark values sit under `[data-theme='dark']` in the same file. Change only what differs:

```css
[data-theme='dark'] {
  --orb-accent: #f2f2f0;
  --orb-accent-fg: #111111;
  --orb-bg: #0f0f0f;
  --orb-surface: #181818;
  --orb-surface-2: #222221;
  --orb-fg: #f2f2f0;
  --orb-muted: #a09f9a;
  --orb-border: #2d2d2b;
}
```

The starting theme is `defaultTheme: 'light' | 'dark' | 'system'` in `kit.config.ts`. Visitors can switch with the moon button, and their choice is remembered.

## 4. Texts and a new language (incl. RTL)

Every UI string is in `public/i18n/en.json` (and `ar.json`). To add French:

1. Copy `public/i18n/en.json` to `public/i18n/fr.json` and translate the values (keep the keys).
2. Add a case to the loader, `src/app/core/i18n/transloco-loader.ts`:

```ts
switch (lang) {
  case 'ar':
    return import('../../../../public/i18n/ar.json').then((m) => m.default);
  case 'fr':
    return import('../../../../public/i18n/fr.json').then((m) => m.default);
  default:
    return import('../../../../public/i18n/en.json').then((m) => m.default);
}
```

3. List it in `kit.config.ts`:

```ts
i18n: {
  defaultLang: 'en',
  availableLangs: [
    { id: 'en', label: 'English', dir: 'ltr' },
    { id: 'fr', label: 'Français', dir: 'ltr' },
    { id: 'ar', label: 'العربية', dir: 'rtl' },
  ],
},
```

For a right-to-left language (Urdu, Hebrew, Persian…), set `dir: 'rtl'`. The kit sets `dir` and `lang` on `<html>` and uses logical CSS, so the whole layout mirrors. Use the `flip-rtl` class on arrows and other direction icons.

## 5. From demo data to your REST API

Pages never call HTTP directly: they inject **contracts** (`src/app/core/data/contracts`) and an adapter is chosen in one line.

```ts
// src/app/kit.config.ts
dataSource: 'http',          // 'mock' | 'http' | 'custom'
api: {
  baseUrl: 'https://api.lumen.example',
  timeoutMs: 15000,
  endpoints: {
    products: '/v1/products',
    productBySlug: '/v1/products/:slug',
    orders: '/v1/orders',
    // … every endpoint is listed; change only what differs
  },
},
auth: { tokenStorage: 'localStorage', header: 'Authorization', scheme: 'Bearer' },
```

The REST adapter expects the shapes in `api-contract/openapi.yaml` (76 operations, with examples). If your API uses other field names, **map them instead of changing pages**:

```ts
// src/app/app.config.ts
import { provideHttpMappers } from './core/data/adapters/http';

providers: [
  // …
  provideHttpMappers({
    product: (json: any) => ({
      id: json._id,
      slug: json.handle,
      name: json.title,
      description: json.body ?? '',
      category: json.category_slug,
      brand: json.vendor,
      price: json.price.amount,
      compareAtPrice: json.compare_at?.amount,
      colors: json.colours.map((c: any) => ({
        id: c.code, name: c.label, hex: c.hex,
        images: c.photos.map((u: string) => ({ url: u, alt: json.title })),
      })),
      sizes: json.sizes,
      variants: json.skus.map((s: any) => ({ id: s.id, sku: s.sku, colorId: s.colour, size: s.size, stock: s.qty })),
    }),
    productPage: (json: any, map) => ({
      items: json.data.map(map),
      total: json.meta.total,
      page: json.meta.page,
      pageSize: json.meta.per_page,
    }),
  }),
];
```

**Custom adapter** (Shopify, Firebase, Supabase…): extend a contract and bind it in `src/app/core/data/adapters/custom/index.ts`, then set `dataSource: 'custom'`. Services you don't override keep using mock data, so you can migrate one at a time.

```ts
@Injectable()
export class SupabaseProductService extends ProductService {
  private readonly db = inject(SupabaseClient);
  list(query: ProductQuery = {}): Observable<Page<Product>> {
    return from(this.db.from('products').select('*', { count: 'exact' }).range(0, (query.pageSize ?? 12) - 1)).pipe(
      map(({ data, count }) => ({ items: data!.map(toProduct), total: count ?? 0, page: 1, pageSize: query.pageSize ?? 12 })),
    );
  }
  // bySlug, related, categories …
}
```

## 6. Add a product category

With the mock adapter, categories and products are JSON files in `public/mock-data/`.

1. Add the category to `public/mock-data/categories.json`:

```json
{
  "id": "c7",
  "slug": "sandals",
  "name": "Sandals",
  "description": "Light pairs for warm days.",
  "image": { "url": "/demo-assets/placeholders/product.svg", "alt": "Sandals" },
  "productCount": 0,
  "subcategories": [
    { "slug": "men", "gender": "men", "name": "Men's Sandals", "productCount": 0 },
    { "slug": "women", "gender": "women", "name": "Women's Sandals", "productCount": 0 }
  ]
}
```

2. Give products `"category": "sandals"` in `public/mock-data/products.json`.
3. The shop (`/shop/sandals`), the men/women pages and the mega menu pick it up automatically. Prerendered pages read the list at build time (`src/app/app.routes.server.ts`).

With a real API, return the new category from `GET /categories`; nothing changes in the front end.

## 7. Build and deploy

| Command | Output | Host on |
| --- | --- | --- |
| `npm run build` | SSR + prerendered catalogue (Node server) | Any Node host |
| `npm run build:static` | Fully static prerendered site | Cloudflare, Netlify, Vercel, Firebase, S3 |
| `npm run build:spa` | Client-only SPA | Any static host |

**Cloudflare Workers** (config in `wrangler.jsonc`):

```bash
npm run build:cloudflare
npx wrangler deploy
```

**Netlify:** connect the repository; `netlify.toml` already sets the build command, the publish folder (`dist/orbita-ui-kit-static/browser`) and `NODE_VERSION = 22`.

## FAQ

**Can I remove pages I don't need?** Turn the feature off in `kitConfig.features`, or delete its folder in `src/app/features/` and its route in `src/app/app.routes.ts`.

**Where are the demo photos?** The download ships neutral placeholders. Put your photos in `public/demo-assets/products/<id>/` or point image URLs at your CDN.

**How do I change the currency?** `currency.code` and `currency.locale` in `kit.config.ts`; extra display currencies go in `currency.options`.

**Is there a backend?** No. Orbita is a front-end UI kit. It runs on demo data, and the OpenAPI contract tells your backend developer exactly what to build.

---

Orbita is available on Codester: https://www.codester.com/items/78242/orbita-angular-fashion-storefront-ui-kit
