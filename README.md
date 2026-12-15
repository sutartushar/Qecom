qkart/
├── public/                  # static images, favicon
└── src/
    ├── app/
    │   ├── layout.jsx       # root layout (Navbar + Footer)
    │   ├── page.jsx         # Home  /
    │   ├── not-found.jsx    # 404
    │   ├── loading.jsx
    │   ├── products/
    │   │   ├── page.jsx             # /products
    │   │   └── [id]/page.jsx        # /products/:id
    │   ├── cart/page.jsx            # /cart
    │   ├── checkout/page.jsx        # /checkout
    │   ├── orders/page.jsx          # /orders
    │   └── (auth)/
    │       ├── login/page.jsx       # /login
    │       └── register/page.jsx    # /register
    ├── components/
    │   ├── layout/          # Navbar, Footer
    │   ├── product/         # ProductCard, ProductGrid
    │   ├── cart/            # CartItem, CartSummary
    │   └── ui/              # Button, Input, Loader
    ├── context/             # CartContext, AuthContext
    ├── hooks/               # useCart, useAuth
    ├── data/                # products.js (mock data)
    ├── lib/                 # helpers, API functions
    └── styles/              # globals.css# Qecom
