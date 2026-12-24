# ShopEase – E-Commerce Storefront

A responsive React storefront that loads products from the free Fake Store API. Users can browse products, search and filter the catalogue, view product details and manage a shopping cart.

## Features

- Product listing fetched from `https://fakestoreapi.com/products`.
- Product details page using the product ID route.
- Loading and error states for API requests.
- Category filter, title search and price sorting.
- Add products to cart from listing and details pages.
- Increase, decrease and remove cart items.
- Live cart item count and calculated totals.
- Cart saved in browser `localStorage`.
- Friendly empty-cart and 404 pages.
- Responsive design for desktop, tablet and mobile.

## Tech stack

- React 18
- Vite
- React Router
- Context API
- JavaScript (ES6+)
- CSS
- Fake Store API

## Run locally

1. Install Node.js (LTS version).
2. Extract this ZIP file.
3. Open the `ecommerce_storefront_react` folder in VS Code.
4. Open the VS Code terminal (**Terminal → New Terminal**).
5. Run:

   ```bash
   npm install
   npm run dev
   ```

6. Open the local URL printed in the terminal (usually `http://localhost:5173`).

## Build for deployment

```bash
npm run build
npm run preview
```

The production files are created in the `dist` folder. Deploy the project to Vercel or Netlify using the project folder / GitHub repository.

## Project structure

```text
ecommerce_storefront_react/
├── index.html
├── package.json
├── vite.config.js
├── .gitignore
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── styles.css
    ├── components/
    │   ├── Navbar.jsx
    │   ├── ProductCard.jsx
    │   └── Loading.jsx
    ├── context/
    │   └── CartContext.jsx
    └── pages/
        ├── Home.jsx
        ├── ProductDetails.jsx
        ├── Cart.jsx
        └── NotFound.jsx
```

## API endpoints used

- `GET /products`
- `GET /products/categories`
- `GET /products/:id`

The Fake Store API is a demo API. Cart actions are handled locally in React state and browser storage; no real payment or order is created.

## Screenshots

Add your own desktop and mobile screenshots here after running the application:

- `screenshots/desktop.png`
- `screenshots/mobile.png`

## Live link

Add your deployed Vercel or Netlify URL here after deployment.

## AI usage note

AI assistance was used for project planning, code drafting and debugging support. Review and understand each component before submitting. Update this note to describe any additional AI assistance you use.
