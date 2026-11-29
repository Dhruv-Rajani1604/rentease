# RentEase – Furniture & Appliance Rental Platform

RentEase is a website where students and working professionals can rent furniture and appliances every month instead of buying them. Buying is expensive, hard to move when you relocate, and hard to maintain. Renting gives people flexible plans from 3 to 12 months, with no large upfront cost.

## Features

**For customers**

- Browse furniture and appliances, search by name, and filter by category
- View each product's monthly rent, security deposit, and description
- Choose a rental period of 3, 6, or 12 months. Longer plans cost less per month (5% off for 6 months, 10% off for 12 months)
- Add products to a cart, change the period, and remove items
- Check out with validated details: name, email, delivery address, and delivery date
- View active rentals with end dates, and send a maintenance request for any active rental

**For the admin (planned)**

- Monitor active rentals, monthly recurring revenue, utilisation, and maintenance requests (see KPIs below)

## Tech stack

- **HTML5** for the structure of each page
- **CSS3** for layout and design, with media queries for phones, tablets, and desktops
- **JavaScript** for search, filters, the price calculator, the cart, checkout validation, and maintenance requests
- **Node.js with Express 5** for a small server that serves the website and provides the product data at `/api/products`
- **Browser storage (`localStorage`)** for the cart, orders, and maintenance requests

## Project structure

```
rentease/
  index.html          Home page
  products.html       Product list with search and filters
  product.html        Product details and price calculator
  cart.html           Cart
  checkout.html       Checkout form with validation
  rentals.html        My Rentals and maintenance requests
  login.html          Login page (demo)
  faq.html            Frequently asked questions
  css/style.css       Shared styles
  js/products.js      Product list, search, and filters
  js/product.js       Product details and price calculator
  js/cart.js          Cart storage and display
  js/checkout.js      Checkout validation and saved orders
  js/rentals.js       My Rentals and maintenance requests
  images/             Product photos
  data/products.json  Product data for the server
  server.js           Express server
  package.json        Project settings and dependencies
```

## How to run the project

You need Node.js (LTS version) installed.

1. Open a terminal in the `rentease` folder.
2. Install the dependencies:

   ```bash
   npm install
   ```

3. Start the server:

   ```bash
   npm start
   ```

4. Open `http://localhost:3000` in your browser.

To check the product data, open `http://localhost:3000/api/products`. To stop the server, press Ctrl + C.

If the server is not running, the Products page still works. It uses a copy of the product list stored in `js/products.js`.

## KPI formulas

These are the key numbers the admin dashboard is designed to show:

- **Active rentals** = number of orders with status "Active"
- **Monthly recurring revenue (MRR)** = sum of the monthly rent for all active rentals
- **Utilisation rate** = rented units ÷ total units owned × 100
- **Customer retention** = customers with two or more orders ÷ all customers × 100
- **Maintenance resolution time** = average time between a request being sent and being marked resolved

## Reference comparison

I studied the RentoMojo Mumbai rental website as a reference. It uses clear category navigation, bundled packages for whole rooms, and longer rental plans that cost less per month. I took the ideas of clear categories and longer-term discounts, and I wrote my own product descriptions, prices, and page text. RentEase is designed for students and first-time renters, so it uses a simple monthly plan and a single rental period choice on each product page. Future work includes packages for student starter kits, a Quick View popup, a pincode delivery check, and an upgrade option for completed rentals.

## Screenshots

![Home page](images/readme/home.png)

![Products page](images/readme/products.png)

![Cart and checkout pages](images/readme/cart.png)

## Known limitations

- Orders, the cart, and maintenance requests are stored in the browser, so they are only visible on the browser where they were made.
- Login is a demo. It does not check passwords or create real accounts.
- Payment is a demo. No real money is taken.
- The admin dashboard is planned but not built yet.

## Live links

- Website on GitHub Pages: https://dhruv-rajani1604.github.io/rentease/
- GitHub repository: https://github.com/dhruv-rajani1604/rentease

## Author

Dhruv Rajani
Internship project, November 2026