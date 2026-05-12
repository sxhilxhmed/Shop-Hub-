# Shop-Hub-
const display = document.getElementById('display');
let currentInput = '';
let operator = null;
let previousInput = '';

function appendNumber(num) {
    // Prevent multiple decimal points
    if (num === '.' && currentInput.includes('.')) return;
    currentInput += num;
    updateDisplay();
}

function appendOperator(op) {
    if (currentInput === '') return;
    
    if (operator !== null && previousInput !== '') {
        calculate();
    }
    
    operator = op;
    previousInput = currentInput;
    currentInput = '';
}

function calculate() {
    if (operator === null || currentInput === '' || previousInput === '') return;
    
    let result;
    const prev = parseFloat(previousInput);
    const current = parseFloat(currentInput);
    
    switch(operator) {
        case '+':
            result = prev + current;
            break;
        case '-':
            result = prev - current;
            break;
        case '*':
            result = prev * current;
            break;
        case '/':
            if (current === 0) {
                alert('Cannot divide by zero!');
                clearDisplay();
                return;
            }
            result = prev / current;
            break;
        case '%':
            result = prev % current;
            break;
        default:
            return;
    }
    
    currentInput = result.toString();
    operator = null;
    previousInput = '';
    updateDisplay();
}

function clearDisplay() {
    currentInput = '';
    operator = null;
    previousInput = '';
    updateDisplay();
}

function deleteLast() {
    currentInput = currentInput.slice(0, -1);
    updateDisplay();
}

function updateDisplay() {
    display.value = currentInput || '0';
}

// Keyboard support
document.addEventListener('keydown', (e) => {
    if (e.key >= '0' && e.key <= '9') appendNumber(e.key);
    if (e.key === '.') appendNumber('.');
    if (e.key === '+' || e.key === '-') appendOperator(e.key);
    if (e.key === '*') { e.preventDefault(); appendOperator('*'); }
    if (e.key === '/') { e.preventDefault(); appendOperator('/'); }
    if (e.key === '%') appendOperator('%');
    if (e.key === 'Enter') { e.preventDefault(); calculate(); }
    if (e.key === 'Backspace') deleteLast();
    if (e.key === 'Escape') clearDisplay();
});

// Initialize display
updateDisplay();<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Calculator</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="calculator">
        <div class="display">
            <input type="text" id="display" placeholder="0" readonly>
        </div>
        <div class="buttons">
            <button class="btn btn-clear" onclick="clearDisplay()">C</button>
            <button class="btn btn-operator" onclick="appendOperator('/')">÷</button>
            <button class="btn btn-operator" onclick="appendOperator('*')">×</button>
            <button class="btn btn-operator" onclick="deleteLast()">←</button>
            
            <button class="btn" onclick="appendNumber('7')">7</button>
            <button class="btn" onclick="appendNumber('8')">8</button>
            <button class="btn" onclick="appendNumber('9')">9</button>
            <button class="btn btn-operator" onclick="appendOperator('-')">−</button>
            
            <button class="btn" onclick="appendNumber('4')">4</button>
            <button class="btn" onclick="appendNumber('5')">5</button>
            <button class="btn" onclick="appendNumber('6')">6</button>
            <button class="btn btn-operator" onclick="appendOperator('+')">+</button>
            
            <button class="btn" onclick="appendNumber('1')">1</button>
            <button class="btn" onclick="appendNumber('2')">2</button>
            <button class="btn" onclick="appendNumber('3')">3</button>
            <button class="btn btn-operator" onclick="appendOperator('%')">%</button>
            
            <button class="btn btn-zero" onclick="appendNumber('0')">0</button>
            <button class="btn" onclick="appendNumber('.')">.</button>
            <button class="btn btn-equals" onclick="calculate()">=</button>
        </div>
    </div>
    <script src="script.js"></script>
</body>
</html>* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --primary: #2874f0;
    --primary-dark: #1e53b3;
    --secondary: #ff9f00;
    --danger: #ff0000;
    --success: #388e3c;
    --text-primary: #212121;
    --text-secondary: #878787;
    --bg-light: #f5f5f5;
    --border: #ddd;
}

body {
    font-family: 'Roboto', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    color: var(--text-primary);
    background-color: var(--bg-light);
}

/* Navbar */
.navbar {
    background-color: var(--primary);
    color: white;
    padding: 0;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.nav-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 30px;
    max-width: 1400px;
    margin: 0 auto;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: white;
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 10px;
}

.search-bar {
    display: flex;
    flex: 1;
    margin: 0 30px;
}

.search-bar input {
    flex: 1;
    padding: 10px 15px;
    border: none;
    border-radius: 4px 0 0 4px;
    font-size: 14px;
}

.search-bar button {
    padding: 10px 20px;
    background-color: var(--secondary);
    color: white;
    border: none;
    border-radius: 0 4px 4px 0;
    cursor: pointer;
    font-size: 16px;
    transition: background-color 0.3s;
}

.search-bar button:hover {
    background-color: #ff8a00;
}

.nav-right {
    display: flex;
    gap: 20px;
    align-items: center;
}

.nav-btn {
    background: none;
    border: none;
    color: white;
    font-size: 20px;
    cursor: pointer;
    position: relative;
    transition: transform 0.2s;
}

.nav-btn:hover {
    transform: scale(1.1);
}

.cart-count, .wishlist-count {
    position: absolute;
    top: -8px;
    right: -8px;
    background-color: var(--danger);
    color: white;
    border-radius: 50%;
    width: 20px;
    height: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    font-weight: bold;
}

/* Container */
.container {
    display: flex;
    max-width: 1400px;
    margin: 0 auto;
    gap: 20px;
    padding: 20px;
}

/* Sidebar */
.sidebar {
    width: 220px;
    background: white;
    padding: 20px;
    border-radius: 8px;
    height: fit-content;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.filter-section h3 {
    font-size: 18px;
    margin-bottom: 20px;
    border-bottom: 2px solid var(--primary);
    padding-bottom: 10px;
}

.filter-group {
    margin-bottom: 20px;
}

.filter-group h4 {
    font-size: 14px;
    margin-bottom: 10px;
    color: var(--text-primary);
    font-weight: 600;
}

.filter-group label {
    display: block;
    margin-bottom: 8px;
    cursor: pointer;
    font-size: 14px;
    display: flex;
    align-items: center;
    gap: 8px;
}

.filter-group input[type="checkbox"],
.filter-group input[type="radio"] {
    cursor: pointer;
}

.filter-group input[type="range"] {
    width: 100%;
    cursor: pointer;
}

.clear-filters {
    width: 100%;
    padding: 10px;
    background-color: var(--danger);
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    margin-top: 20px;
    transition: background-color 0.3s;
}

.clear-filters:hover {
    background-color: #cc0000;
}

/* Main Content */
.main-content {
    flex: 1;
}

.banner {
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
    color: white;
    padding: 60px 40px;
    border-radius: 8px;
    margin-bottom: 40px;
    text-align: center;
}

.banner-content h1 {
    font-size: 36px;
    margin-bottom: 10px;
}

.banner-content p {
    font-size: 18px;
    opacity: 0.9;
}

.products-section h2 {
    font-size: 24px;
    margin-bottom: 20px;
    color: var(--text-primary);
}

.products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 20px;
}

/* Product Card */
.product-card {
    background: white;
    border-radius: 8px;
    overflow: hidden;
    transition: all 0.3s ease;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    cursor: pointer;
}

.product-card:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    transform: translateY(-5px);
}

.product-image {
    width: 100%;
    height: 200px;
    background: var(--bg-light);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 80px;
    position: relative;
    overflow: hidden;
}

.wishlist-btn {
    position: absolute;
    top: 10px;
    right: 10px;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    border: none;
    background-color: white;
    color: var(--text-secondary);
    cursor: pointer;
    font-size: 18px;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
}

.wishlist-btn:hover,
.wishlist-btn.active {
    color: var(--danger);
    background-color: #ffe0e0;
}

.product-info {
    padding: 15px;
}

.product-name {
    font-size: 14px;
    font-weight: 500;
    margin-bottom: 8px;
    color: var(--text-primary);
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
}

.product-rating {
    display: flex;
    align-items: center;
    gap: 5px;
    margin-bottom: 8px;
    font-size: 12px;
}

.rating-stars {
    background-color: var(--success);
    color: white;
    padding: 2px 6px;
    border-radius: 4px;
    font-size: 12px;
}

.rating-count {
    color: var(--text-secondary);
}

.price-section {
    margin-bottom: 10px;
}

.current-price {
    font-size: 18px;
    font-weight: bold;
    color: var(--text-primary);
}

.original-price {
    font-size: 12px;
    color: var(--text-secondary);
    text-decoration: line-through;
    margin-right: 8px;
}

.discount {
    color: var(--success);
    font-size: 12px;
    font-weight: bold;
}

.add-to-cart-btn {
    width: 100%;
    padding: 12px;
    background-color: var(--primary);
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-weight: 600;
    transition: background-color 0.3s;
}

.add-to-cart-btn:hover {
    background-color: var(--primary-dark);
}

.add-to-cart-btn:active {
    transform: scale(0.98);
}

/* Cart Sidebar */
.cart-sidebar,
.wishlist-sidebar {
    position: fixed;
    right: -400px;
    top: 0;
    width: 400px;
    height: 100vh;
    background: white;
    box-shadow: -2px 0 5px rgba(0, 0, 0, 0.1);
    z-index: 200;
    transition: right 0.3s ease;
    display: flex;
    flex-direction: column;
}

.cart-sidebar.open,
.wishlist-sidebar.open {
    right: 0;
}

.cart-header,
.wishlist-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
    border-bottom: 1px solid var(--border);
}

.close-btn {
    background: none;
    border: none;
    font-size: 24px;
    cursor: pointer;
    color: var(--text-secondary);
}

.cart-items,
.wishlist-items {
    flex: 1;
    overflow-y: auto;
    padding: 20px;
}

.cart-item,
.wishlist-item {
    display: flex;
    gap: 15px;
    margin-bottom: 20px;
    padding-bottom: 20px;
    border-bottom: 1px solid var(--border);
}

.cart-item-image,
.wishlist-item-image {
    width: 80px;
    height: 80px;
    background: var(--bg-light);
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 40px;
}

.cart-item-details,
.wishlist-item-details {
    flex: 1;
}

.cart-item-name,
.wishlist-item-name {
    font-weight: 600;
    margin-bottom: 8px;
}

.cart-item-price,
.wishlist-item-price {
    color: var(--primary);
    font-weight: bold;
    margin-bottom: 10px;
}

.quantity-control {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 10px;
}

.quantity-btn {
    width: 24px;
    height: 24px;
    border: 1px solid var(--border);
    background: white;
    cursor: pointer;
    border-radius: 4px;
}

.remove-btn {
    color: var(--danger);
    text-decoration: none;
    font-size: 12px;
    cursor: pointer;
    transition: color 0.3s;
}

.remove-btn:hover {
    color: #cc0000;
}

.cart-summary {
    padding: 20px;
    border-top: 2px solid var(--border);
    background: var(--bg-light);
}

.cart-summary p {
    display: flex;
    justify-content: space-between;
    margin-bottom: 10px;
    font-size: 14px;
}

.cart-summary h3 {
    display: flex;
    justify-content: space-between;
    margin-bottom: 20px;
    font-size: 18px;
    color: var(--primary);
}

.checkout-btn,
.continue-shopping {
    width: 100%;
    padding: 12px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-weight: 600;
    margin-bottom: 10px;
    transition: all 0.3s;
}

.checkout-btn {
    background-color: var(--primary);
    color: white;
}

.checkout-btn:hover {
    background-color: var(--primary-dark);
}

.continue-shopping {
    background-color: var(--bg-light);
    color: var(--primary);
    border: 1px solid var(--primary);
}

.continue-shopping:hover {
    background-color: #e8f0ff;
}

/* Modal */
.modal {
    display: none;
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: white;
    z-index: 300;
    border-radius: 8px;
    box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
    max-width: 600px;
    width: 90%;
    max-height: 90vh;
    overflow-y: auto;
}

.modal.open {
    display: block;
}

.modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
    border-bottom: 1px solid var(--border);
}

.modal-content {
    padding: 20px;
}

.form-section {
    margin-bottom: 30px;
}

.form-section h3 {
    font-size: 16px;
    margin-bottom: 15px;
    color: var(--text-primary);
}

.form-section input,
.form-section label {
    display: block;
    width: 100%;
    padding: 12px;
    margin-bottom: 10px;
    border: 1px solid var(--border);
    border-radius: 4px;
    font-size: 14px;
}

.form-section label {
    padding: 10px;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 10px;
}

.form-section input[type="radio"],
.form-section input[type="checkbox"] {
    width: auto;
    padding: 0;
    margin: 0;
}

.place-order-btn {
    width: 100%;
    padding: 15px;
    background-color: var(--success);
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-weight: 600;
    font-size: 16px;
    transition: background-color 0.3s;
}

.place-order-btn:hover {
    background-color: #2e7d32;
}

/* Success Modal */
.success-content {
    text-align: center;
    padding: 40px 20px;
}

.success-icon {
    font-size: 80px;
    color: var(--success);
    margin-bottom: 20px;
}

.success-content h2 {
    font-size: 24px;
    margin-bottom: 10px;
}

.success-content p {
    font-size: 14px;
    color: var(--text-secondary);
    margin-bottom: 10px;
}

.success-content button {
    padding: 12px 30px;
    background-color: var(--primary);
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-weight: 600;
    margin-top: 20px;
    transition: background-color 0.3s;
}

.success-content button:hover {
    background-color: var(--primary-dark);
}

/* Overlay */
.overlay {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
    z-index: 150;
}

.overlay.open {
    display: block;
}

.empty-message {
    text-align: center;
    padding: 40px 20px;
    color: var(--text-secondary);
}

.empty-message i {
    font-size: 60px;
    margin-bottom: 20px;
    opacity: 0.5;
}

/* Responsive */
@media (max-width: 768px) {
    .nav-container {
        padding: 10px 15px;
    }
    
    .search-bar {
        margin: 0 15px;
    }
    
    .container {
        flex-direction: column;
        padding: 10px;
    }
    
    .sidebar {
        width: 100%;
        display: flex;
        gap: 20px;
        flex-direction: row;
        overflow-x: auto;
        height: auto;
    }
    
    .products-grid {
        grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    }
    
    .cart-sidebar,
    .wishlist-sidebar {
        width: 100%;
        right: -100%;
    }
    
    .modal {
        width: 95%;
    }
    
    .banner-content h1 {
        font-size: 24px;
    }
    
    .banner-content p {
        font-size: 14px;
    }
}

@media (max-width: 480px) {
    .products-grid {
        grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
    }
    
    .product-card {
        font-size: 12px;
    }
}// Product Database
const products = [
    { id: 1, name: 'Wireless Headphones', category: 'Electronics', price: 3999, originalPrice: 7999, rating: 4.5, reviews: 1240, image: '🎧', discount: 50 },
    { id: 2, name: 'Smart Watch', category: 'Electronics', price: 5999, originalPrice: 12999, rating: 4.3, reviews: 890, image: '⌚', discount: 54 },
    { id: 3, name: 'USB-C Cable', category: 'Electronics', price: 499, originalPrice: 999, rating: 4.7, reviews: 3420, image: '🔌', discount: 50 },
    { id: 4, name: 'T-Shirt', category: 'Fashion', price: 599, originalPrice: 1499, rating: 4.4, reviews: 2100, image: '👕', discount: 60 },
    { id: 5, name: 'Running Shoes', category: 'Fashion', price: 2999, originalPrice: 6999, rating: 4.6, reviews: 1850, image: '👟', discount: 57 },
    { id: 6, name: 'Denim Jeans', category: 'Fashion', price: 1499, originalPrice: 3499, rating: 4.5, reviews: 2340, image: '👖', discount: 57 },
    { id: 7, name: 'Coffee Maker', category: 'Home', price: 1999, originalPrice: 4499, rating: 4.4, reviews: 1200, image: '☕', discount: 56 },
    { id: 8, name: 'Blender', category: 'Home', price: 2499, originalPrice: 5999, rating: 4.6, reviews: 980, image: '🔨', discount: 58 },
    { id: 9, name: 'Lamp', category: 'Home', price: 799, originalPrice: 1999, rating: 4.3, reviews: 650, image: '💡', discount: 60 },
    { id: 10, name: 'JavaScript Book', category: 'Books', price: 399, originalPrice: 999, rating: 4.8, reviews: 4200, image: '📚', discount: 60 },
    { id: 11, name: 'Python Guide', category: 'Books', price: 349, originalPrice: 899, rating: 4.7, reviews: 3100, image: '📖', discount: 61 },
    { id: 12, name: 'Web Design Book', category: 'Books', price: 299, originalPrice: 799, rating: 4.5, reviews: 2400, image: '📕', discount: 63 },
    { id: 13, name: 'Portable Speaker', category: 'Electronics', price: 1999, originalPrice: 4999, rating: 4.5, reviews: 1560, image: '🔊', discount: 60 },
    { id: 14, name: 'Phone Stand', category: 'Electronics', price: 299, originalPrice: 899, rating: 4.6, reviews: 2890, image: '📱', discount: 67 },
    { id: 15, name: 'Backpack', category: 'Fashion', price: 1799, originalPrice: 4499, rating: 4.4, reviews: 1340, image: '🎒', discount: 60 },
    { id: 16, name: 'Microwave', category: 'Home', price: 4999, originalPrice: 9999, rating: 4.5, reviews: 890, image: '🔥', discount: 50 }
];

// Global Variables
let cart = [];
let wishlist = [];
let filteredProducts = [...products];

// Initialize app
document.addEventListener('DOMContentLoaded', () => {
    displayProducts(products);
    loadCartFromStorage();
    loadWishlistFromStorage();
    updateCartUI();
    updateWishlistUI();
});

// Display Products
function displayProducts(productsToDisplay) {
    const grid = document.getElementById('productsGrid');
    grid.innerHTML = '';
    
    if (productsToDisplay.length === 0) {
        grid.innerHTML = '<div style="grid-column: 1/-1; text-align: center; padding: 40px;"><p>No products found</p></div>';
        return;
    }
    
    productsToDisplay.forEach(product => {
        const isInWishlist = wishlist.some(item => item.id === product.id);
        const productCard = document.createElement('div');
        productCard.className = 'product-card';
        productCard.innerHTML = `
            <div class="product-image">
                ${product.image}
                <button class="wishlist-btn ${isInWishlist ? 'active' : ''}" onclick="toggleWishlistItem(${product.id}, event)">
                    <i class="fas fa-heart"></i>
                </button>
            </div>
            <div class="product-info">
                <div class="product-name">${product.name}</div>
                <div class="product-rating">
                    <span class="rating-stars">★ ${product.rating}</span>
                    <span class="rating-count">(${product.reviews})</span>
                </div>
                <div class="price-section">
                    <span class="current-price">$${product.price}</span>
                    <span class="original-price">$${product.originalPrice}</span>
                    <span class="discount">${product.discount}% OFF</span>
                </div>
                <button class="add-to-cart-btn" onclick="addToCart(${product.id})">
                    <i class="fas fa-shopping-cart"></i> Add to Cart
                </button>
            </div>
        `;
        grid.appendChild(productCard);
    });
}

// Add to Cart
function addToCart(productId) {
    const product = products.find(p => p.id === productId);
    const cartItem = cart.find(item => item.id === productId);
    
    if (cartItem) {
        cartItem.quantity++;
    } else {
        cart.push({ ...product, quantity: 1 });
    }
    
    saveCartToStorage();
    updateCartUI();
    showNotification('Product added to cart!');
}

// Update Cart UI
function updateCartUI() {
    const cartCount = document.getElementById('cartCount');
    const cartItems = document.getElementById('cartItems');
    
    const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
    cartCount.textContent = totalItems;
    
    if (cart.length === 0) {
        cartItems.innerHTML = '<div class="empty-message"><i class="fas fa-shopping-cart"></i><p>Your cart is empty</p></div>';
    } else {
        cartItems.innerHTML = cart.map(item => `
            <div class="cart-item">
                <div class="cart-item-image">${item.image}</div>
                <div class="cart-item-details">
                    <div class="cart-item-name">${item.name}</div>
                    <div class="cart-item-price">$${item.price}</div>
                    <div class="quantity-control">
                        <button class="quantity-btn" onclick="decreaseQuantity(${item.id})">−</button>
                        <span>${item.quantity}</span>
                        <button class="quantity-btn" onclick="increaseQuantity(${item.id})">+</button>
                    </div>
                    <a class="remove-btn" onclick="removeFromCart(${item.id})">Remove</a>
                </div>
            </div>
        `).join('');
    }
    
    updateCartSummary();
}

// Update Cart Summary
function updateCartSummary() {
    const subtotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
    const tax = Math.round(subtotal * 0.1);
    const total = subtotal + tax;
    
    document.getElementById('subtotal').textContent = subtotal;
    document.getElementById('tax').textContent = tax;
    document.getElementById('total').textContent = total;
}

// Quantity Controls
function increaseQuantity(productId) {
    const item = cart.find(item => item.id === productId);
    if (item) {
        item.quantity++;
        saveCartToStorage();
        updateCartUI();
    }
}

function decreaseQuantity(productId) {
    const item = cart.find(item => item.id === productId);
    if (item && item.quantity > 1) {
        item.quantity--;
        saveCartToStorage();
        updateCartUI();
    }
}

// Remove from Cart
function removeFromCart(productId) {
    cart = cart.filter(item => item.id !== productId);
    saveCartToStorage();
    updateCartUI();
    showNotification('Product removed from cart');
}

// Wishlist Functions
function toggleWishlistItem(productId, event) {
    event.stopPropagation();
    const product = products.find(p => p.id === productId);
    const isInWishlist = wishlist.some(item => item.id === productId);
    
    if (isInWishlist) {
        wishlist = wishlist.filter(item => item.id !== productId);
        showNotification('Removed from wishlist');
    } else {
        wishlist.push(product);
        showNotification('Added to wishlist!');
    }
    
    saveWishlistToStorage();
    updateWishlistUI();
    displayProducts(filteredProducts);
}

// Update Wishlist UI
function updateWishlistUI() {
    const wishlistCount = document.getElementById('wishlistCount');
    const wishlistItems = document.getElementById('wishlistItems');
    
    wishlistCount.textContent = wishlist.length;
    
    if (wishlist.length === 0) {
        wishlistItems.innerHTML = '<div class="empty-message"><i class="fas fa-heart"></i><p>Your wishlist is empty</p></div>';
    } else {
        wishlistItems.innerHTML = wishlist.map(item => `
            <div class="wishlist-item">
                <div class="wishlist-item-image">${item.image}</div>
                <div class="wishlist-item-details">
                    <div class="wishlist-item-name">${item.name}</div>
                    <div class="wishlist-item-price">$${item.price}</div>
                    <button class="add-to-cart-btn" onclick="addToCart(${item.id}); showNotification('Added to cart!');">
                        Add to Cart
                    </button>
                    <a class="remove-btn" onclick="toggleWishlistItem(${item.id}, event)">Remove</a>
                </div>
            </div>
        `).join('');
    }
}

// Toggle Cart Sidebar
function toggleCart() {
    const cartSidebar = document.getElementById('cartSidebar');
    const overlay = document.getElementById('overlay');
    cartSidebar.classList.toggle('open');
    overlay.classList.toggle('open');
}

// Toggle Wishlist Sidebar
function toggleWishlist() {
    const wishlistSidebar = document.getElementById('wishlistSidebar');
    const overlay = document.getElementById('overlay');
    wishlistSidebar.classList.toggle('open');
    overlay.classList.toggle('open');
}

// Search Products
function searchProducts() {
    const query = document.getElementById('searchInput').value.toLowerCase();
    filteredProducts = products.filter(product => 
        product.name.toLowerCase().includes(query) ||
        product.category.toLowerCase().includes(query)
    );
    displayProducts(filteredProducts);
}

// Apply Filters
function applyFilters() {
    const categories = Array.from(document.querySelectorAll('.filter-group input[type="checkbox"]:checked'))
        .map(cb => cb.value);
    const maxPrice = parseInt(document.getElementById('priceRange').value);
    document.getElementById('priceValue').textContent = maxPrice;
    
    filteredProducts = products.filter(product => {
        const categoryMatch = categories.length === 0 || categories.includes(product.category);
        const priceMatch = product.price <= maxPrice;
        return categoryMatch && priceMatch;
    });
    
    displayProducts(filteredProducts);
}

// Clear Filters
function clearFilters() {
    document.querySelectorAll('.filter-group input[type="checkbox"]').forEach(cb => cb.checked = false);
    document.getElementById('priceRange').value = 50000;
    document.getElementById('priceValue').textContent = 50000;
    filteredProducts = [...products];
    displayProducts(filteredProducts);
}

// Checkout
function goToCheckout() {
    if (cart.length === 0) {
        showNotification('Your cart is empty!');
        return;
    }
    
    const modal = document.getElementById('checkoutModal');
    const overlay = document.getElementById('overlay');
    const subtotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
    const tax = Math.round(subtotal * 0.1);
    const shipping = 5;
    const total = subtotal + tax + shipping;
    
    document.getElementById('checkoutSubtotal').textContent = subtotal;
    document.getElementById('checkoutTax').textContent = tax;
    document.getElementById('checkoutTotal').textContent = total;
    
    modal.classList.add('open');
    overlay.classList.add('open');
}

// Close Checkout
function closeCheckout() {
    document.getElementById('checkoutModal').classList.remove('open');
    document.getElementById('overlay').classList.remove('open');
}

// Place Order
document.getElementById('checkoutForm')?.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const orderNumber = 'ORD' + Math.random().toString(36).substring(2, 11).toUpperCase();
    document.getElementById('orderNumber').textContent = `Order #${orderNumber}`;
    
    closeCheckout();
    document.getElementById('successModal').classList.add('open');
    document.getElementById('overlay').classList.add('open');
    
    cart = [];
    saveCartToStorage();
    updateCartUI();
});

// Close Success Modal
function closeSuccess() {
    document.getElementById('successModal').classList.remove('open');
    document.getElementById('overlay').classList.remove('open');
}

// Close All Modals
function closeAllModals() {
    document.getElementById('cartSidebar').classList.remove('open');
    document.getElementById('wishlistSidebar').classList.remove('open');
    document.getElementById('checkoutModal').classList.remove('open');
    document.getElementById('successModal').classList.remove('open');
    document.getElementById('overlay').classList.remove('open');
}

// Notification
function showNotification(message) {
    const notification = document.createElement('div');
    notification.style.cssText = `
        position: fixed;
        bottom: 20px;
        right: 20px;
        background-color: #388e3c;
        color: white;
        padding: 15px 20px;
        border-radius: 4px;
        z-index: 400;
        animation: slideIn 0.3s ease;
    `;
    notification.textContent = message;
    document.body.appendChild(notification);
    
    setTimeout(() => {
        notification.style.animation = 'slideOut 0.3s ease';
        setTimeout(() => notification.remove(), 300);
    }, 3000);
}

// Add animation styles
const style = document.createElement('style');
style.textContent = `
    @keyframes slideIn {
        from {
            transform: translateX(400px);
            opacity: 0;
        }
        to {
            transform: translateX(0);
            opacity: 1;
        }
    }
    
    @keyframes slideOut {
        from {
            transform: translateX(0);
            opacity: 1;
        }
        to {
            transform: translateX(400px);
            opacity: 0;
        }
    }
`;
document.head.appendChild(style);

// Local Storage Functions
function saveCartToStorage() {
    localStorage.setItem('cart', JSON.stringify(cart));
}

function loadCartFromStorage() {
    const saved = localStorage.getItem('cart');
    if (saved) {
        cart = JSON.parse(saved);
    }
}

function saveWishlistToStorage() {
    localStorage.setItem('wishlist', JSON.stringify(wishlist));
}

function loadWishlistFromStorage() {
    const saved = localStorage.getItem('wishlist');
    if (saved) {
        wishlist = JSON.parse(saved);
    }
}

// Keyboard Events
document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeAllModals();
});
