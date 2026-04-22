# 🌿 e-plantShopping - Paradise Nursery

An elegant and interactive e-commerce platform for purchasing indoor and outdoor plants. Paradise Nursery provides a curated selection of air-purifying plants, flowering plants, low-light plants, and more, delivered with care.

## ✨ Features

- **🏠 Landing Page**: A welcoming hero section with smooth navigation to the product catalog
- **🛍️ Product Catalog**: Browse and explore plants organized by categories:
  - Air Purifying Plants
  - Flowering Plants
  - Low-Light Plants
  - And more...
- **🛒 Shopping Cart**: Add/remove items, update quantities, and manage your orders
- **📱 Responsive Design**: Optimized for desktop and mobile devices
- **ℹ️ About Us**: Learn more about Paradise Nursery and our mission
- **🎨 Modern UI**: Beautiful, user-friendly interface with smooth animations and transitions

## 🛠️ Tech Stack

- **Frontend Framework**: React 19.2.5
- **State Management**: Redux Toolkit 2.11.2 with React-Redux 9.2.0
- **Build Tool**: Vite 8.0.9
- **Styling**: CSS custom properties for flexible theming
- **Code Quality**: ESLint for code linting and best practices

## 📁 Project Structure

```
e-plantShopping/
├── src/
│   ├── components/
│   │   ├── App.jsx           # Main application component
│   │   ├── ProductList.jsx   # Product catalog and shopping interface
│   │   ├── CartItem.jsx      # Individual cart item component
│   │   └── AboutUs.jsx       # About Us section
│   ├── CartSlice.jsx         # Redux slice for cart management
│   ├── store.js              # Redux store configuration
│   ├── styles/
│   │   ├── App.css
│   │   ├── ProductList.css
│   │   ├── CartItem.css
│   │   ├── AboutUs.css
│   │   └── index.css
│   └── main.jsx              # Application entry point
├── public/                    # Static assets
├── vite.config.js            # Vite configuration
├── package.json              # Project dependencies
└── index.html                # HTML template
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd e-plantShopping
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The application will open in your browser at `http://localhost:5173` (or the next available port).

## 📜 Available Scripts

- **`npm run dev`** - Start the development server with hot module replacement
- **`npm run build`** - Build the project for production
- **`npm run preview`** - Preview the production build locally
- **`npm run lint`** - Run ESLint to check code quality

## 🎯 Redux Store Structure

The application uses Redux Toolkit for state management with the following structure:

```javascript
store: {
  cart: {
    items: [] // Array of items in the shopping cart
  }
}
```

### Available Actions

- **`addItem`** - Add a plant to the cart
- **`removeItem`** - Remove a plant from the cart
- **`updateQuantity`** - Update the quantity of a plant in the cart

## 🌱 How to Use

1. **Explore Products**: Click "Get Started" on the landing page to browse our plant collection
2. **Add to Cart**: Select plants and add them to your shopping cart
3. **Manage Cart**: Update quantities or remove items as needed
4. **Learn More**: Visit the About Us section to learn about Paradise Nursery
5. **Return Home**: Click the home button to back to the landing page

## 🎨 Styling

The application uses CSS modules and custom properties for consistent styling. Key design files:
- `App.css` - Main application styles and layout
- `ProductList.css` - Product grid and catalog styles
- `CartItem.css` - Shopping cart item styling
- `AboutUs.css` - About Us section styling
- `index.css` - Global styles and CSS variables

## 🔧 Development

### Component Overview

- **App.jsx**: Main component managing landing page and product list visibility
- **ProductList.jsx**: Core shopping interface with product categories and cart management
- **CartItem.jsx**: Reusable cart item component for displaying individual products
- **AboutUs.jsx**: Information component for company background

### State Management

Redux Toolkit is configured in `store.js` with a cart slice. The store is provided to all components via React-Redux.

## 📦 Dependencies

### Production Dependencies
- `react`: UI library
- `react-dom`: React DOM rendering
- `@reduxjs/toolkit`: State management
- `react-redux`: React bindings for Redux

### Development Dependencies
- `vite`: Build tool and dev server
- `@vitejs/plugin-react`: React plugin for Vite
- `eslint`: Code linting
- `gh-pages`: GitHub Pages deployment

## 🚢 Deployment

To deploy the application:

1. Build for production:
```bash
npm run build
```

2. The production-ready files will be in the `dist` directory

3. Deploy to GitHub Pages (if configured):
```bash
npm run preview
```

## 🌟 Future Enhancements

- Product search and filtering capabilities
- User authentication and accounts
- Order history and wishlist
- Product reviews and ratings
- Payment integration
- Delivery tracking
- More plant categories and products

## 📝 License

This project is licensed under the terms specified in the LICENSE file.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## 📧 Contact

For questions or support, please contact Paradise Nursery.

---

**Paradise Nursery** - Where Green Meets Serenity 🌱