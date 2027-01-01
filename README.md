# 3etra — restaurant menu and ordering

Menu, cart and checkout for 3etra, a restaurant. Arabic-first and RTL throughout: the
menu, the cart, the invoice and the admin dashboard are all in Arabic.

**Live:** https://ahmedhossam231169.github.io/3etra/

There is no backend. Products, orders and the session live in `localStorage`, which is
what makes this a front-end exercise: it all works offline and nothing is shared between
devices.

## Pages

| File | What it does |
| --- | --- |
| `index.html` | Sign-in: admin, client or guest |
| `menu.html` | The menu — categories, sizes, combo options, cart, checkout, printable invoice |
| `dashboard.html` | Admin — add, edit and delete products, upload images (stored as Base64) |
| `reservation.html` | Table reservation form |
| `profile.html` | The signed-in user's orders |
| `login.html` | Alternate sign-in page |

## Demo admin login

Username `admin`, password `3etra-demo`.

That is a demo gate, not security: the password sits in `index.html` because there is no
server to check it against. The client and guest paths need no password at all.

## Stack

HTML, CSS, vanilla JavaScript, Tailwind CSS 4. `i18n.js` holds the Arabic and English
strings; the cart and product catalogue are serialised to `localStorage`.

## Run it

Open `index.html` directly, or serve the folder:

```bash
npx serve .
```

The CSS is compiled from `src/input.css`:

```bash
npm install
npm run build:css
```
