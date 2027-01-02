<div align="center">
  <img src="images/x-icon/x-icon.svg" width="88" alt="VIPAWN icon">

# VIPAWN
**Multi-page layout of a luxury pawn shop and marketplace, with vanilla JS interactions.**

[![Live demo](https://img.shields.io/badge/Live%20demo-open-111827?style=for-the-badge)](https://mea6ea6.github.io/vipawn/)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](#tech-stack) [![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](#tech-stack) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](#tech-stack) [![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)](#tech-stack) [![BEM](https://img.shields.io/badge/BEM-nested%20folders-444?style=flat)](#tech-stack)

<img src="docs/screenshots/home-desktop.png" width="720" alt="VIPAWN: home page">
</div>

## About
A layout and interaction practice project (Yandex Practicum course): six linked pages of a fictional luxury pawn shop / marketplace built from a design mockup. It continues [**vipawn-mockup**](https://github.com/Mea6ea6/vipawn-mockup), the earlier single-page layout. There is no backend: all data is static placeholder content and the forms do not submit. Educational mockup, not affiliated with any brand.

## Screenshots
| Home (desktop) | Home (mobile) | Mobile burger menu |
| --- | --- | --- |
| <img src="docs/screenshots/home-desktop.png" width="360" alt="Home, desktop"> | <img src="docs/screenshots/home-mobile.png" width="150" alt="Home, mobile"> | <img src="docs/screenshots/burger-mobile.png" width="150" alt="Burger menu, mobile"> |

| Market | Market filters (mobile) |
| --- | --- |
| <img src="docs/screenshots/market-desktop.png" width="400" alt="Market page"> | <img src="docs/screenshots/market-filters-mobile.png" width="150" alt="Filters panel, mobile"> |

| Product | Installment popup |
| --- | --- |
| <img src="docs/screenshots/product-desktop.png" width="400" alt="Product page"> | <img src="docs/screenshots/product-installment-popup-desktop.png" width="400" alt="Installment conditions popup"> |

| Cart | Add a card popup | Pawn flow popup |
| --- | --- | --- |
| <img src="docs/screenshots/cart-desktop.png" width="270" alt="Cart"> | <img src="docs/screenshots/cart-add-card-popup-desktop.png" width="270" alt="Add card popup"> | <img src="docs/screenshots/pawn-popup-desktop.png" width="270" alt="Pawn popup"> |

## Features
Pages: `index.html` (home), `market.html`, `product.html`, `cart.html`, `pawn.html`, `profile.html`.
- **All pages:** adaptive layout, floating navbar, burger menu with expandable items on small screens
- **Home:** autoplay promo video with Play/Pause button, expandable "novelties" cards (desktop >= 1440 px), featured cards with like toggle, FAQ accordion, Log in / Register popups
- **Market:** filters panel (toggle on mobile, expandable categories), toggleable filter tags, like buttons
- **Product:** layaway/installment popup with a months dropdown, copy-to-clipboard for article and serial numbers, like buttons, recommendation cards
- **Cart:** select all / per-item checkboxes, copy item code, payment card selection, "Add a card" popup with expiry-date input mask, other payment methods popup, recipient and address popups (select existing or add new), months dropdown
- **Pawn:** category popup with a 4-step flow (next / back / close)
- **Profile:** account sidebar layout (static)

## Tech stack
- HTML5, CSS3 (Flexbox, Grid, media queries at 1439 px and 767 px), BEM with nested folders
- Vanilla JavaScript, one script per page
- Self-hosted Roboto and Playfair Display fonts, CSS variables
- Git

## Project structure
```
*.html         # index, market, product, cart, pawn, profile
pages/         # per-page CSS and JS
blocks/        # BEM blocks (Navbar, Header, Catalog, Filters, Cart, PawnPopup, Sign, ...)
variables/     # CSS custom properties
vendor/        # normalize.css, fonts
images/        # icons, product images, favicon
docs/          # README screenshots
```

## Getting started

No build step: it is plain static files.

```bash
git clone https://github.com/Mea6ea6/vipawn.git
cd vipawn
# open index.html in a browser, or serve the folder:
npx serve .
# alternative: python3 -m http.server 8000
```

## Related projects
- [vipawn-mockup](https://github.com/Mea6ea6/vipawn-mockup): the earlier single-page version

## Notes
Educational project. Brand names, logos and the promo video belong to their owners.

## License
MIT, see [LICENSE](LICENSE).
