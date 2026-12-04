# Dear You, in the Middle of the Change: sales website

The sales page for *Dear You, in the Middle of the Change: Letters and Tools for Menopause*, a 57-page digital companion published by **Dear You Press**.

**Buy the book:** https://selar.com/3397i118h1

## What's here

| Path | What it is |
|---|---|
| `website/index.html` | The sales page (one self-contained HTML file) |
| `website/images/` | Cover and inside-page preview images used on the page |
| `listing-copy.md` | Product title and description used on Selar |
| `selar-*.jpg`, `Dear-You-cover.jpg` | Square product and preview images for the store and social media |

The book itself is sold on Selar and is not in this repository.

## Editing the shop settings

The checkout link, price and contact email are set near the top of `website/index.html`:

```js
window.SHOP = {
  checkoutUrl: "https://selar.com/3397i118h1",
  price: "$19",
  contactEmail: "..."
};
```

## Deploying

The `website` folder is a static site. Drag it onto https://app.netlify.com/drop, or connect this repository to Netlify (or GitHub Pages) with `website` as the publish directory.

© 2026 Dear You Press. All rights reserved.
