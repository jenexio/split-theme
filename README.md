<h1 align="center">Split</h1>

<p align="center"><em>Bone white and deep olive, cut in two: words rise on one half while the picture comes down on the other, and a lookbook steps down the page in two columns. For furniture, fashion, design objects and concept stores.</em></p>

<p align="center">
  <a href="https://github.com/jenexio/split-theme/releases/latest/download/split-theme-1.4.1.zip"><img alt="Download" src="https://img.shields.io/badge/download-split--theme--1.4.1.zip-2f3a26?style=flat-square"></a>
  <img alt="Version" src="https://img.shields.io/badge/version-1.4.1-1d1e1a?style=flat-square">
  <img alt="Languages" src="https://img.shields.io/badge/languages-FR%20%C2%B7%20EN%20%C2%B7%20AR-1d1e1a?style=flat-square">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-1d1e1a?style=flat-square">
</p>

![Split: home page on a computer](.github/screens/desktop.png)

| Phone | Arabic | Product page |
|:---:|:---:|:---:|
| <img src=".github/screens/phone.png" width="250" alt="Split on a phone"> | <img src=".github/screens/arabic.png" width="250" alt="Split in Arabic on a phone"> | <img src=".github/screens/product.png" width="380" alt="Split: product page"> |

A theme for [Jenexio](https://jenexio.com) stores, written in Liquid. It works without theme JavaScript:
sliders, menus, gallery, zoom and cart run on the platform's built-in behaviour.

## At a glance

| | |
|---|---|
| **Made for** | Furniture, fashion, design objects and concept stores. |
| **Colours** | <img alt="background #f7f5f0" title="background #f7f5f0" src="https://img.shields.io/badge/background-%23f7f5f0-f7f5f0?style=flat-square"> <img alt="surface #ebe7dd" title="surface #ebe7dd" src="https://img.shields.io/badge/surface-%23ebe7dd-ebe7dd?style=flat-square"> <img alt="text #1d1e1a" title="text #1d1e1a" src="https://img.shields.io/badge/text-%231d1e1a-1d1e1a?style=flat-square"> <img alt="accent #2f3a26" title="accent #2f3a26" src="https://img.shields.io/badge/accent-%232f3a26-2f3a26?style=flat-square"> |
| **Fonts** | Libre Baskerville and Jost · Arabic: Reem Kufi and IBM Plex Sans Arabic |
| **Corners** | square |
| **Product page** | Words first: the words come first and the gallery sits beside them |

## Home page

In this order; each one can be moved, hidden or removed in « Personnaliser »:

| Section | What it does |
|---|---|
| **Split screen** | Words rise on one half while the picture comes down on the other. |
| **Lookbook** | A two-column spread, the second column set lower, with outlined numbers and pictures that rise into place as you scroll. |
| **Products** | A grid or a row of products from a category, the newest or the ones on sale. |
| **Reviews** | Customer reviews (Marketing → Testimonials); hidden while there are none. |
| **Newsletter** | E-mail sign-up, checked in the browser and on the server. |

The slider takes the store's slides (Marketing → Slides). When there are fewer slides than its setting
« Fill up to this many slides with the newest products », it adds the newest products, so it is never empty. Product pictures are always shown whole, never cut by a shape.

## Every other page

- **Product:** the words come first and the gallery sits beside them; gallery with zoom, option swatches, price and stock left per option, quantity, « Buy now » and « Order on WhatsApp ».
- **Category and search:** product grid, result count, « Sort by » and a price range; the new list comes in place, without a new page.
- **Cart:** a panel at the side of the page and a full page, quantities and totals worked out by the server.
- **About, contact and « page not found ».**
- **Forms:** contact and newsletter are checked in the browser before sending and again on the server; each field shows its own message.
- **Languages:** French, English and Arabic, the whole layout mirrored for Arabic.

## Install

1. Download [`split-theme-1.4.1.zip`](https://github.com/jenexio/split-theme/releases/latest/download/split-theme-1.4.1.zip).
2. In Jenexio: **Online store → Themes → Add a theme → Import a zip**.
3. Open **Personnaliser** to set the colours, fonts and sections, then **Publish**.

## Change the code

The files at the root of this repository are the theme:

```
assets/      base.css (shared by the Jenexio themes) and theme.css (Split's own look)
config/      settings and their default values
layout/      the page frame
locales/     words in French, English and Arabic
sections/    one file per section; Split's own ones start with « split- »
snippets/    small parts used by the sections
templates/   which sections each page shows
```

Edit them in Jenexio's code editor, or here, then zip these folders and import the zip again.

## Changes

**1.4.1**

- The messages to the customer (« The cart has been updated »…) and the cookie banner wear the theme’s style: a fine coloured edge, and an olive drawer cut in two. Six models of each, every detail can be changed in « Customize » → Theme settings.
- « Cookie settings » at the foot of every page: a visitor can change the choice at any time, as the privacy policy says.
- A product with a single photo shows it at its full size when the small pictures are set at the side.
- A long store name or a wide logo fits the top bar of every phone.

**1.4.0**

- The shop, category and search pages have « Sort by » and a price range. The new list comes in place, without a new page; each of the two can be hidden in « Customize ».
- « Only 3 left » is said of the options chosen (size, colour…), and the quantity stops at what is left of them.
- « You may also like » shows the other products of the category again: it stayed empty for a product that has a category.
- On a dark background the store’s logo stays readable: in white when it is see-through, on a light plate when the picture has a background of its own.

**1.3.0**

- The cart icon opens a panel at the side of the page: photo, chosen options (size, colour…), quantity, total, checkout. Four designs, seven ways to open, every detail can be shown or hidden in « Customize » → Header → Cart.
- Any block can be added to the header.

**1.2.1**

- The lookbook is now a two-column spread with the second column stepped down, instead of rows changing sides.

**1.2.0**

- The hero picture is always shown whole inside its pane.
- Pictures in this README come from a demo store with products of the theme's own trade.
- Arabic: sale badges read « -20% », words are never pulled apart by letter spacing, and English titles keep their word order.
- The « In stock » green stays readable on dark and light colours.

**1.1.0**

- Its own product page layout.
- Product pictures shown whole everywhere (cards, product page, cart).
- Arabic on phones: the page no longer gets wider than the screen.
- Clearer README with every section explained.

**1.0.0**

- First version.

## Licence

MIT — see [LICENSE](LICENSE).
