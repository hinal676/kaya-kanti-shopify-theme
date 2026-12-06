# Kaya Kanti: Shopify Store (Skin Care and Hair Care)

A live Shopify storefront for **Kaya Kanti**, an Indian organic skincare and haircare brand. I first built the brand as a pure Node.js app ([Node.js version](https://github.com/hinal676/kaya-kanti-nodejs-ecommerce)) to learn how e-commerce works from scratch, then rebuilt it on Shopify the way a real team would: products and collections in the Admin, a customized Dawn theme, a custom Liquid section, and technical SEO.

**Live store:** `https://f9a9te-fc.myshopify.com`
**Theme code:** this repository
**Role focus:** Shopify and E-commerce Developer (Liquid, theme customization, SEO, performance)

> This is a portfolio demo store. Orders placed here are not fulfilled. Testimonials are sample content and product photos are placeholders for demonstration.

---

## Screenshots

| Home (desktop)                                | Home (mobile)                               |
| --------------------------------------------- | ------------------------------------------- |
| ![Home desktop](screenshots/home-desktop.png) | ![Home mobile](screenshots/home-mobile.png) |

| Skin Care collection                                | Product page                             |
| --------------------------------------------------- | ---------------------------------------- |
| ![Collection](screenshots/collection-skin-care.png) | ![Product](screenshots/product-page.png) |

| Cart Page                              |
| -------------------------------------- |
| ![Cart](screenshots/cart-subtotal.png) |

| Custom section in the theme editor                             |
| -------------------------------------------------------------- |
| ![Custom section](screenshots/theme-editor-custom-section.png) |

| Test order in Admin                   |
| ------------------------------------- |
| ![Order](screenshots/admin-order.png) |

| Product SEO Listing                                               |
| ----------------------------------------------------------------- |
| ![Technical SEO Metadata](screenshots/technical-seo-metadata.png) |

| URL Redirects                                   |
| ----------------------------------------------- |
| ![URL Redirects](screenshots/url-redirects.png) |

---

## What I built

### 1. Storefront, products and collections

- Imported **18 products** (9 Skin Care, 9 Hair Care) into Shopify through the Admin.
- Created two **automated collections**, Skin Care and Hair Care, driven by product tags, so a newly tagged product appears in its collection without manual work.
- Configured the store for India: INR currency, Cash on Delivery as a manual payment method, a free-shipping rate above Rs. 999 with a flat rate below it, and store policy pages.

### 2. Dawn theme customization

- Started from Shopify's **Dawn** theme and applied the Kaya Kanti brand: purple, gold, ivory and cream colour schemes, DM Serif Display headings, Assistant body text, logo, favicon, and navigation.
- Configured the homepage in `templates/index.json` with an image-banner hero, Dawn's featured-products section, and the custom Skin Care and Hair Care collection sections.
- Product pages show description, ingredients and benefits, size selector, and add to cart. Layouts were checked at 360, 768 and 1440 px and adjusted for mobile.
- Added a small stylesheet (`assets/kaya-kanti.css`) for heading letter spacing, card hover effects and uppercase buttons.
- Added `assets/standard-actions-override.js` to refresh Dawn's cart UI after Shopify Standard Actions updates the cart.

### 3. Custom Liquid section: KK Featured Collection

`sections/kk-featured-collection.liquid` is a reusable section that shows products from **any collection the merchant picks in the theme editor**. It is used twice on the homepage (Skin Care and Hair Care).

What it does:

- **Configurable schema:** heading, collection picker, product limit, desktop columns, button label, color scheme and vertical padding.
- **Dynamic output:** loops over the selected collection's products up to the configured limit and delegates regular, sale and compare-at price presentation to Dawn's `price` snippet.
- **Responsive images:** uses `image_url` with 300, 600 and 900 pixel `srcset` candidates, a `sizes` hint, intrinsic dimensions and lazy loading. Image markup is omitted when a product has no featured image.
- **Escaping and fallbacks:** escapes the section heading, button label and image alt text; displays a message when no collection is selected and an empty state when the selected collection has no products.
- **Presets:** makes the section appear in the "Add section" list in the editor.

The product loop in the section:

```liquid
{%- for product in cl.products limit: section.settings.limit -%}
  {%- assign img = product.featured_image -%}
  <li class='kk-card'>
    <a href='{{ product.url }}'>
      {%- if img -%}
        <div class='kk-card__media'>
          <img
            src='{{ img | image_url: width: 600 }}'
            srcset='{{ img | image_url: width: 300 }} 300w, {{ img | image_url: width: 600 }} 600w, {{ img | image_url: width: 900 }} 900w'
            sizes='(min-width: 990px) 22vw, 46vw'
            width='{{ img.width }}'
            height='{{ img.height }}'
            alt='{{ img.alt | default: product.title | escape }}'
            loading='lazy'
          >
        </div>
      {%- endif -%}
      <h3 class='kk-card__title h5'>{{ product.title }}</h3>
    </a>
    <div class='kk-card__price'>
      {% render 'price', product: product %}
    </div>
  </li>
{%- else -%}
  <li>No products in this collection yet.</li>
{%- endfor -%}
```

### 4. Technical SEO and image optimization

- **Product metadata:** a unique SEO title and meta description on every product, collection and the homepage, kept within recommended lengths (about 60 and 155 characters).
- **Image alt text** on product, collection and hero images.
- **Clean, keyword-based URL handles** such as `/products/organic-rose-face-serum`.
- **Image optimization:** compressed images to WebP and resized them to a consistent square ratio.
- **Example**
  | Product Image | Before (Original) | After (WebP) | Size Reduction |
  | --------------------------------------------- | --------------------- | ------------ | -------------- |
  | Castor Oil Overnight Serum (100 ml) — Image 1 | 1.06 MB (1,085.44 KB) | 75 KB | ~93.1% |
  | Castor Oil Overnight Serum (100 ml) — Image 2 | 767.77 KB | 32.63 KB | ~95.7% |
  | Onion Black Seed Hair Oil (100 ml) | 387 KB | 36.03 KB | ~90.7% |

### 5. Google Analytics 4

- Created the **Kaya Kanti - Shopify Store** GA4 property with one web data stream, **Kaya Kanti Storefront**, for `https://f9a9te-fc.myshopify.com`.
- Connected the Shopify store through the Google & YouTube app and completed the tag setup.
- Set up measurement to help analyze storefront engagement and the purchase journey, supporting sales and customer-retention decisions.
- **Validation pending:** verify incoming data and ecommerce event coverage in Google Analytics before reporting tracked events or business results.

### 6. Testing and quality

- Tested the full purchase flow: home, collection, product, add to cart, cart, Cash on Delivery checkout, and the order appearing in Admin.
- Checked responsive behavior with Chrome DevTools across mobile (360×800), tablet (768×1024), and desktop (1440×900) viewports.
- Ran Lighthouse (mobile) on the live store:

| Page    | Performance | Accessibility | Best Practices | SEO |
| ------- | ----------- | ------------- | -------------- | --- |
| Home    | 85          | 97            | 96             | 100 |
| Product | 83          | 90            | 96             | 100 |

| Homepage Lighthouse audit                                                | Product-page Lighthouse audit                                                    |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| ![Homepage Lighthouse audit](screenshots/lighthouse-homepage-mobile.png) | ![Product-page Lighthouse audit](screenshots/lighthouse-product-page-mobile.png) |

---

## From Node.js to Shopify

| Node.js version                       | Shopify version                                               |
| ------------------------------------- | ------------------------------------------------------------- |
| `products.json`                       | Products, collections and tags in the Admin                   |
| HTML templates with `{%PLACEHOLDER%}` | Liquid sections and templates (`{{ product.title }}`)         |
| Custom routing in `app.js`            | Shopify routes (`/collections/all`, `/collections/skin-care`) |
| `localStorage` cart                   | Shopify's server-side cart                                    |
| Hand-calculated 10% tax               | Shopify tax and shipping settings                             |
| Hand-built checkout                   | Shopify checkout with Cash on Delivery                        |

Building the platform myself first meant I understood what Shopify handles for me, and where theme code (Liquid, CSS, JavaScript) adds value.

---

## Tech stack

Shopify, Dawn theme (Online Store 2.0), Liquid, HTML5, CSS3, JavaScript, Git and GitHub, Google Analytics 4, Chrome DevTools and Lighthouse, Node.js.

## Repository structure

Based on Shopify's Dawn theme. The files I wrote or changed are marked.

```
assets/
  kaya-kanti.css                  <- custom brand styles (mine)
config/
  settings_data.json              <- brand colours, fonts, logo settings
layout/
  theme.liquid                    <- loads kaya-kanti.css (edited)
sections/
  kk-featured-collection.liquid   <- custom section (mine)
snippets/                         <- Dawn snippets
templates/
  index.json                      <- homepage sections and settings (edited)
```

Everything else is unmodified Dawn code (MIT licensed by Shopify).

## Workflow

1. Downloaded the published theme as a ZIP from the Shopify Admin.
2. Added the theme files to this GitHub repository for version control.
3. Connected the repository to Shopify using the GitHub integration, which created a separate connected theme in the Shopify Admin.
4. Edited and configured the connected theme in Shopify; developed the custom section and CSS locally in VS Code.
5. Published the connected theme using Shopify Admin's Publish action.

## What I learned

- How Online Store 2.0 works: JSON templates, sections, blocks, snippets and the theme editor.
- Liquid objects, tags and filters, writing a schema, and handling empty states.
- Responsive image delivery, lazy loading and image compression for page speed.
- Writing SEO metadata and alt text, and managing products and collections at scale with CSV import.
- Using Git and GitHub for theme code, and testing a store end to end.

## Next improvements

- Move ingredients and benefits into product metafields and render them with a snippet.
- Add a free-shipping progress bar using the Cart AJAX API.
- Verify GA4 data collection and confirm add-to-cart, checkout and purchase event coverage.
- Add product reviews and storefront filters (Search and Discovery).

---

**Author:** Hinal Padia · [LinkedIn](https://linkedin.com/in/hinal-padia) · [GitHub](https://github.com/hinal676) · hinalpadia26@gmail.com
