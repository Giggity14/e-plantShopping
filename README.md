# coding-project-template

Paradise Nursery

An online house-plant shop with a working shopping cart, built with React and Redux Toolkit. Browse plants by category, add them to your cart, and adjust quantities with live totals.

Features
Landing page with a "Get Started" button that opens the plant listing
Navbar with links to the landing page, plant listing, and cart, plus a cart icon showing the total number of plants
Plant listing grouped into five categories:
Air Purifying Plants
Aromatic Fragrant Plants
Insect Repellent Plants
Medicinal Plants
Low Maintenance Plants
Plant cards with image, name, description, price, and an Add to Cart button (the button is disabled and shows "Added to Cart" after a plant is added)
Cart page with a card for each plant type showing:
thumbnail, unit cost, and subtotal for that plant
buttons to increase and decrease quantity
a Delete button
Cart total that updates instantly as quantities change
Continue Shopping button to return to the plant listing
Checkout button (placeholder alert for now)
Tech Stack
React
Redux Toolkit and React Redux
Vite
CSS
Project Structure
src/
├── main.jsx          # App entry point, wraps the app in the Redux Provider
├── App.jsx           # Landing page and page switching
├── AboutUs.jsx       # About section on the landing page
├── ProductList.jsx   # Navbar, plant data, and plant cards
├── CartItem.jsx      # Cart page with quantity controls and totals
├── CartSlice.jsx     # Redux slice: addItem, removeItem, updateQuantity
├── store.js          # Redux store configuration
└── *.css             # Component styles
How the Cart Works

The cart lives in a Redux slice (CartSlice.jsx) with three actions:

Action	Payload	What it does
addItem	plant object	Adds the plant, or increases its quantity if it's already in the cart
removeItem	plant name	Removes that plant from the cart
updateQuantity	{ name, quantity }	Sets a plant's quantity

Components read from the store with useSelector and update it with useDispatch, so the navbar count, item subtotals, and cart total all stay in sync.

Getting Started
Prerequisites
Node.js (v18 or later recommended)
npm
Installation
bash
# Clone the repository
git clone <your-repository-url>

# Move into the project folder
cd e-plantShopping

# Install dependencies
npm install
Run in development
bash
npm run dev

Then open the local URL shown in the terminal (usually http://localhost:5173/).

Build and preview production version
bash
npm run build
npm run preview

If the page is blank when previewing, check the base setting in vite.config.js and open the matching path.

Future Improvements
Working checkout flow
Search and filter for plants
Persist the cart between visits
Separate pages with React Router
Author

Sandesh Dhakal
