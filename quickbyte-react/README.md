# 🍔 QuickByte – Food Delivery Website

QuickByte is a simple food delivery website built with **HTML, CSS and JavaScript**. Users can browse the menu, add items to a cart, adjust quantities and see their total bill.

---

## ✨ Features

### 🛒 Cart
- Add items to the cart
- Increase or decrease each item's quantity with **+ / −** buttons
- An item is removed automatically when its quantity reaches 0
- Remove an item instantly with the **×** button
- Cart icon badge showing the total item count
- Live **total bill** (₹)
- Order summary on checkout
- Clicking outside the sidebar closes the cart

### 🟢 Add to Cart Button
- On click, the button turns **green** and shows **"Added ✅"**
- It then shows quantity controls (− 1 +) right on the button
- When the quantity drops to 0, it returns to the orange "Add to Cart" state

### 🎡 Circular Slider (Home Page)
- Rotates with the Prev / Next arrow buttons
- Also works with the **← →** keyboard keys
- Auto-rotates every 4 seconds (pauses on hover)
- The title and tagline below update to match the active item

### 🍕 Menu Filter
- Filter by All / Pizza / Burgers / Pasta / Desserts / Drinks

---

## 📁 Project Structure

```
QuickByte/
├── food.html          # Home page (menu, slider, cart)
├── about.html         # About page
├── contact.html       # Contact page
├── login.html         # Login page
├── signup.html        # Sign up page
├── styles.css         # All site styling
├── script.js          # Cart + slider + filter (combined JS)
└── images/            # Food images, logoFinal.png, etc.
```

> **Note:** `script.js` is now all you need. **Remove** `circular-slider.js` from the HTML, otherwise the slider will initialize twice.

---

## 🚀 Getting Started

1. Put all files in one folder (with the images in the paths the HTML expects).
2. At the bottom of `food.html`, keep only this one script tag:
   ```html
   <script src="script.js"></script>
   ```
   (Delete the `circular-slider.js` line.)
3. Open `food.html` in a browser. No server or installation required.

---

## 🧩 JavaScript Functions

| Function | Purpose |
|---|---|
| `toggleCart()` | Open/close the cart sidebar |
| `addToCart(name, price)` | Adds an item to the cart |
| `increaseQuantity(i)` / `decreaseQuantity(i)` | Change quantity inside the cart |
| `removeFromCart(i)` | Remove an item |
| `updateCart()` | Refreshes the cart UI, badge and total |
| `updateAllButtons()` | Keeps the menu buttons in sync with the cart |
| `checkout()` | Shows the order summary and clears the cart |
| `filterMenu(category)` | Filters the menu by category |
| `initCircularSlider()` | Sets up the circular slider |

---

## ⚠️ Things to Watch Out For

1. **Each item needs its own `onclick`.** Many items currently use `addToCart('Margherita Pizza', 299)`, so they all add Margherita Pizza. Give every item its own name and price, for example:
   ```html
   onclick="addToCart('Classic Cheeseburger', 299)"
   ```
2. The item name passed to `addToCart` must be **unique**, because button syncing relies on it.
3. The **Fries** item uses `data-category="fries"`, but there is no Fries filter button. You can add one:
   ```html
   <button class="filter-btn" onclick="filterMenu('fries')">Fries</button>
   ```
4. The cart sidebar HTML (inside `cartItems`) has leftover menu-item markup and a missing opening `<div>` for `cart-total`. Clean it up; the JS builds the total and checkout button itself.
5. Cart data lives only on the page, so refreshing clears it (saving to `localStorage` would be a good next step).

---

## 🔮 Possible Next Steps
- Save the cart in `localStorage`
- A real payment / checkout page
- A backend for login and signup
- Make the search and location inputs functional

---

## 🛠 Tech Stack
- HTML5
- CSS3 (parallax, grid, flexbox, animations)
- Vanilla JavaScript

Made with ❤️ in India
