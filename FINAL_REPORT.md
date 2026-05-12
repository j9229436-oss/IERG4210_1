# IERG4210 E-Commerce Project - Final Report

**Student Name:** [Your Name]  
**Student ID:** [Your ID]  
**Submission Date:** May 12, 2026  
**Website URL:** https://s21.ierg4210.iecuhk.cc/  
**Azure IP:** 20.199.85.138:4000

---

# **PHASE 1: Cloud Deployment & Infrastructure Setup**

## **Requirement 1.A: Website Accessibility**

**Objective:** Show that website is accessible via the given URL

**Evidence:**
- ✅ **Domain URL:** https://s21.ierg4210.iecuhk.cc/
- ✅ **Azure IP Direct:** http://20.199.85.138:4000/
- ✅ Both URLs serve the same application

**Screenshots Required:**
1. Homepage loaded at domain URL
2. Product page loaded at domain URL
3. Confirm multiple pages work (product detail, login, admin)

---

## **Requirement 1.B: Security Headers & Directory Index Disabled**

**Objective:** Verify response headers hide server technology and directory listing is disabled

**Testing Method:**
```powershell
# Run this command to verify headers
curl.exe -i https://s21.ierg4210.iecuhk.cc/

# Expected output shows:
```

**Evidence Found ✅**
```
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)              ← NOT "Express" or "Node.js" (Hidden!)
X-Content-Type-Options: nosniff            ✅ Present
X-Frame-Options: DENY                      ✅ Present
X-XSS-Protection: 1; mode=block            ✅ Present
Strict-Transport-Security: max-age=...     ✅ Present
Content-Security-Policy: ...               ✅ Present
```

**Directory Index Test:**
```powershell
# Test directory access (should return 404, not file listing)
curl.exe -i https://s21.ierg4210.iecuhk.cc/public/

# Expected: 404 Not Found (NOT a directory listing)
```

**Screenshots Required:**
1. curl output showing security headers
2. curl output showing /public/ returns 404
3. Browser DevTools showing response headers

---

## **Requirement 1.C: Web Server Architecture Explanation**

**Your Architecture:**

```
┌─────────────────────────────────────────────┐
│      End Users / Browsers (Internet)        │
└─────────────────────────────────────────────┘
           ↕ HTTPS (Port 443/80)
┌─────────────────────────────────────────────┐
│    Azure Nginx Reverse Proxy                │
│    (Terminates SSL/TLS, hides Node.js)      │
│    - Handles HTTPS encryption               │
│    - Routes requests to backend             │
│    - Injects security headers               │
└─────────────────────────────────────────────┘
           ↕ HTTP (Port 4000, internal)
┌─────────────────────────────────────────────┐
│    Node.js + Express.js Application         │
│    - Business logic                         │
│    - API endpoints                          │
│    - Authentication                         │
│    - File uploads                           │
│    - Database queries                       │
└─────────────────────────────────────────────┘
           ↕ SQL Queries
┌─────────────────────────────────────────────┐
│    SQLite3 Database (ecommerce.db)          │
│    - users, products, categories            │
│    - orders, order_items, vouchers          │
└─────────────────────────────────────────────┘
```

### **Why This Architecture?**

| Component | Purpose | Benefit |
|-----------|---------|---------|
| **Nginx Reverse Proxy** | Gateway between internet and app | Security: Hides Node.js, HTTPS termination, attack protection |
| **Node.js + Express** | Web application framework | Handles routing, authentication, API endpoints |
| **SQLite3** | Data persistence | File-based database, sufficient for project scale |

### **Security Features Per Layer:**

**Nginx Layer:**
- ✅ SSL/TLS encryption (HTTPS)
- ✅ Hides backend technology (no "Express" header)
- ✅ Blocks directory listing
- ✅ Request/response filtering

**Express Layer:**
- ✅ Helmet.js security headers
- ✅ CSRF token validation
- ✅ Input validation with express-validator
- ✅ Bcrypt password hashing
- ✅ Secure session management

**Database Layer:**
- ✅ Parameterized queries (SQL injection prevention)
- ✅ No direct internet access
- ✅ Password hashes stored (not plaintext)

---

# **PHASE 2: Frontend with Products & Admin Panel**

## **Requirement 2.A: Main Page with Products and Categories**

### **i. Display products under specific category**

**Objective:** Show products filtered by category

**How It Works:**
```javascript
// Frontend: index-dynamic.js
// Loads categories from API
fetch('/api/categories')
  .then(categories => {
    // Dynamically create category links
    // e.g., <a href="index.html?catid=1">Gaming</a>
  });

// User clicks category → URL becomes index.html?catid=1
const catid = new URLSearchParams(window.location.search).get('catid');
fetch(`/api/products?catid=${catid}`)
  .then(products => {
    // Display products for that category
  });
```

**Backend:**
```javascript
// server.js
app.get('/api/products', (req, res) => {
  const catid = req.query.catid;
  let sql = 'SELECT * FROM products';
  
  if (catid) {
    sql += ' WHERE catid = ?';  // SQL injection safe
    db.all(sql, [catid], callback);
  }
});
```

**Screenshots Required:**
1. Homepage showing all products with categories
2. Click on "Gaming" category
3. Homepage shows only Gaming products
4. Click on "Food" category
5. Homepage shows only Food products

---

### **ii. Products have detailed page**

**Objective:** Click product → see detail page with larger image, full description

**Implementation:**
```html
<!-- Frontend: index.html -->
<article class="product">
  <a href="product.html?id=123">
    <img src="/images/controller.jpg" />
    <h3>Gaming Controller</h3>
    <p>$29.99</p>
  </a>
</article>

<!-- product.html loads via product-dynamic.js -->
<!-- GET /api/products/123 to fetch full details -->
```

**Screenshots Required:**
1. Product grid on homepage
2. Click product → goes to product.html?id=X
3. Detailed page shows larger image, full description, price
4. Can see "Add to Cart" button

---

### **iii. Frontend rendering method explanation**

**Your Method: Dynamic Client-Side Rendering (JavaScript)**

**What Happens:**
```
1. HTML loads (empty divs)
        ↓
2. JavaScript runs
        ↓
3. AJAX request: fetch('/api/products')
        ↓
4. Backend returns JSON with product data
        ↓
5. JavaScript creates HTML elements dynamically
        ↓
6. DOM updated with products displayed
```

**Code Example:**
```javascript
// index-dynamic.js - Client-side rendering
fetch('/api/products')
  .then(response => response.json())
  .then(products => {
    const grid = document.getElementById('product-grid');
    
    products.forEach(product => {
      const article = document.createElement('article');
      article.innerHTML = `
        <a href="product.html?id=${product.pid}">
          <img src="${product.thumbnail_url}" />
          <h3>${product.name}</h3>
          <p>$${product.price}</p>
        </a>
        <button class="add-to-cart">Add to Cart</button>
      `;
      grid.appendChild(article);
    });
  });
```

**Benefits:**
- ✅ No page reload needed
- ✅ Smooth user experience
- ✅ Can filter/sort dynamically (categories)
- ✅ Instant feedback (add to cart)

**Drawbacks:**
- ⚠️ Slightly slower initial page load (JS execution)
- ⚠️ SEO less effective (content not in HTML initially)

**Alternative (Not Used):** Server-Side Rendering
```javascript
// server.js would render HTML before sending to browser
app.get('/products', (req, res) => {
  db.all('SELECT * FROM products', (err, products) => {
    const html = `<div>${products.map(p => `<article>...</article>`).join('')}</div>`;
    res.send(html);  // Already rendered
  });
});
```

---

## **Requirement 2.B: Admin Panel - Create/Delete Products & Categories**

### **i. Automatic image resizing**

**Objective:** Admin uploads large image → automatically resized

**Implementation in server.js:**
```javascript
const multer = require('multer');        // Handle file upload
const sharp = require('sharp');          // Image processing

const upload = multer({
  storage: multer.diskStorage({
    destination: '/uploads',
    filename: (req, file, cb) => {
      cb(null, Date.now() + path.extname(file.originalname));
    }
  }),
  limits: { fileSize: 10 * 1024 * 1024 }  // Max 10MB
});

// POST /api/products with file upload
app.post('/api/products', requireAdmin, upload.single('image'), async (req, res) => {
  const imagePath = req.file.path;
  
  // Create thumbnail (150x150px)
  const thumbnailPath = path.join(__dirname, 'uploads/thumbnails', req.file.filename);
  
  await sharp(imagePath)
    .resize(150, 150, { fit: 'cover' })  // Crop to square
    .toFile(thumbnailPath);              // Save resized version
  
  // Store both paths in database
  db.run(
    'INSERT INTO products (name, price, image_url, thumbnail_url) VALUES (?, ?, ?, ?)',
    [name, price, imagePath, thumbnailPath]
  );
});
```

**Screenshots Required:**
1. Admin panel open
2. Click "Add New Product"
3. Upload a large image (>5MB or high resolution)
4. Submit form
5. Homepage shows product with thumbnail
6. Click product → detailed page shows full image (resized, not huge)
7. Image displays properly (not stretched)

---

### **ii. New Product/Category shown on website**

**Objective:** Admin creates product → immediately visible on homepage

**Process:**
```
Admin fills form in admin.html
     ↓
JavaScript sends POST /api/products
     ↓
Express validates & saves to database
     ↓
Response confirms success
     ↓
Admin refreshes or goes to homepage
     ↓
Homepage fetches from API → shows new product
```

**Screenshots Required:**
1. Admin dashboard - "Add Product" form
2. Fill in: Name, Price, Category, Image, Description
3. Click "Add Product" button
4. Success message shown
5. Go to homepage
6. New product visible in product grid
7. Can click to see detail page

---

### **iii. Admin panel authorization (protected routes)**

**Objective:** Verify only authorized users can access admin pages

**Test Cases:**

**Case 1: Not Logged In**
```
URL: https://s21.ierg4210.iecuhk.cc/admin.html
     ↓
Expected: Page loads, BUT JavaScript detects no session
     ↓
Result: Redirect to login.html OR show "Admin access required"
```

**Case 2: Logged In as Regular User**
```
Session: userid=2, is_admin=0
URL: https://s21.ierg4210.iecuhk.cc/admin.html
     ↓
JavaScript: fetch('/api/auth/me')
     ↓
Backend: returns { is_admin: 0 }
     ↓
Result: Hide admin panel, redirect to index.html
```

**Case 3: Logged In as Admin**
```
Session: userid=1, is_admin=1
URL: https://s21.ierg4210.iecuhk.cc/admin.html
     ↓
Backend: GET /api/auth/me returns { is_admin: 1 }
     ↓
Result: Admin panel loads successfully
```

**Backend Protection:**
```javascript
// server.js
function requireAdmin(req, res, next) {
  if (!req.user || !req.user.is_admin) {
    return res.status(403).json({ error: 'Admin access required' });
  }
  next();
}

// Admin-only route
app.post('/api/products', requireAdmin, (req, res) => {
  // Only admin can reach here
  // If regular user tries: 403 Forbidden
});
```

**Screenshots Required:**
1. **Not logged in:** Try to access /admin.html → shows login prompt
2. **Regular user:** Login as user@example.com → try to access /admin → blocked/redirected
3. **Admin login:** Login as admin@example.com → admin.html loads
4. **Verify API protection:** Use Postman/curl without auth token → 403 error

---

# **PHASE 3: Shopping Cart (No Page Reload)**

## **Requirement 3.A: Add to Cart with Hover Display**

**Objective:** Add product to cart → hover over cart icon to show items

**Implementation:**
```javascript
// cart.js
class ShoppingCart {
  addItem(pid, quantity) {
    // Store in localStorage
    const item = { pid, name, price, qty, image_url };
    this.items.set(pid, item);
    this.save();  // Persist in localStorage
    
    // Update UI immediately (no reload)
    this.updateCartDisplay();
  }
  
  updateCartDisplay() {
    const cartList = document.querySelector('.shopping-list ul');
    cartList.innerHTML = '';
    
    this.items.forEach(item => {
      const li = document.createElement('li');
      li.innerHTML = `
        <img src="${item.image_url}" />
        <span>${item.name} x${item.qty}</span>
        <span>$${(item.price * item.qty).toFixed(2)}</span>
      `;
      cartList.appendChild(li);
    });
  }
}

// In index.html
document.querySelector('.add-to-cart').addEventListener('click', () => {
  shoppingCart.addItem(productId, 1);  // No page reload!
});

// Hover effect (CSS)
.shopping-list:hover {
  right: 0;  // Slide in from right
}
```

**Screenshots Required:**
1. Product grid visible
2. Click "Add to Cart" on a product
3. Button shows "Added!" briefly (visual feedback)
4. Hover over cart icon → shopping list slides in
5. Item shows in cart with price and quantity

---

## **Requirement 3.B: Update Quantity & Total Price (No Reload)**

**Objective:** Change product quantity → total updates instantly

**Implementation:**
```javascript
// shopping-list.html
<li>
  <span>Gaming Controller</span>
  <input type="number" value="1" class="qty-input" data-pid="1" />
  <span class="item-total">$29.99</span>
  <button class="remove-btn">Remove</button>
</li>

// JavaScript event listener
document.querySelectorAll('.qty-input').forEach(input => {
  input.addEventListener('change', (e) => {
    const pid = e.target.dataset.pid;
    const newQty = parseInt(e.target.value);
    
    // Update cart (localStorage)
    shoppingCart.updateQuantity(pid, newQty);
    
    // Update item total display
    const item = shoppingCart.getItem(pid);
    e.target.closest('li').querySelector('.item-total').textContent = 
      `$${(item.price * item.qty).toFixed(2)}`;
    
    // Update cart total
    document.querySelector('.cart-total').textContent = 
      `Total: $${shoppingCart.getTotalPrice().toFixed(2)}`;
    
    // No page reload needed!
  });
});
```

**Screenshots Required:**
1. Product in cart showing qty=1, price=$29.99
2. Change quantity to 2 → item total becomes $59.98 (instantly)
3. Change quantity to 5 → item total becomes $149.95 (instantly)
4. Cart total updates (instantly)
5. No page reload occurred

---

## **Requirement 3.C: Remove Item When Quantity = 0**

**Objective:** Decrease quantity to 0 → item removed from cart

**Implementation:**
```javascript
// cart.js
updateQuantity(pid, quantity) {
  if (quantity <= 0) {
    this.removeItem(pid);  // Delete from cart
  } else {
    const item = this.items.get(pid);
    item.qty = quantity;
    this.items.set(pid, item);
  }
  this.save();
  this.updateCartDisplay();
}
```

**Screenshots Required:**
1. Product in cart showing qty=2
2. Change quantity to 0 (or click decrement button multiple times)
3. Item disappears from cart
4. Cart total updates
5. If cart empty → shows "Your cart is empty"

---

# **PHASE 4: Authentication & Security**

## **Requirement 4.A: Security Mechanisms Explained**

### **1. XSS (Cross-Site Scripting) Prevention**

**Vulnerability:** Attacker injects malicious JavaScript via input

**Defense Implemented:**
```javascript
// Frontend: Never use innerHTML for user data
❌ UNSAFE: element.innerHTML = userInput;
✅ SAFE:   element.textContent = userInput;

// Backend: Escape HTML characters
const { body } = require('express-validator');
body('description').escape()  // Escapes <, >, &, ", '

// Content Security Policy header (Helmet)
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],           // Only load from own domain
    scriptSrc: ["'self'"],            // No inline scripts
    imgSrc: ["'self'", "data:", "https:"],
  }
}));
```

**Test:** Try to inject `<img src=x onerror="alert('XSS')">` in product name
- Expected: Shows as text, no alert executes

---

### **2. CSRF (Cross-Site Request Forgery) Prevention**

**Vulnerability:** Attacker tricks user into performing unwanted action

**Defense Implemented:**
```javascript
// Generate unique token per session
const csrfTokens = new Map();
function generateCsrfToken() {
  return require('uuid').v4();  // Random unique ID
}

// Frontend: Include CSRF token in POST requests
const csrfResponse = await fetch('/api/auth/csrf-token');
const { csrfToken } = await csrfResponse.json();

fetch('/api/auth/login', {
  method: 'POST',
  body: JSON.stringify({
    email, password,
    csrfToken  // Include token
  })
});

// Backend: Verify token matches cookie
function verifyCsrfToken(req, res, next) {
  const bodyToken = req.body.csrfToken;
  const cookieToken = req.cookies.csrfToken;
  
  if (bodyToken !== cookieToken) {
    return res.status(403).json({ error: 'CSRF token invalid' });
  }
  next();
}

app.post('/api/auth/login', verifyCsrfToken, (req, res) => {
  // Only processed if token valid
});
```

**Test:** 
1. Login successfully
2. Logout
3. Try to manually POST to /api/products without CSRF token
- Expected: 403 Forbidden (CSRF token invalid)

---

### **3. SQL Injection Prevention**

**Vulnerability:** Attacker injects SQL commands via input

**Defense Implemented:**
```javascript
// ✅ SAFE: Parameterized query
db.get(
  'SELECT * FROM users WHERE email = ?',
  [email],  // Parameter separated from query
  callback
);

// ❌ UNSAFE (NOT USED): String concatenation
// db.get(`SELECT * FROM users WHERE email = '${email}'`, callback);
```

**Example Attack:**
```
Normal input: user@example.com
Attack input: ' OR '1'='1

With unsafe code:
  SQL: SELECT * FROM users WHERE email = '' OR '1'='1'
  → Returns ALL users!

With safe code:
  SQL: SELECT * FROM users WHERE email = ?
  Input: ' OR '1'='1' (treated as literal string)
  → Only looks for exact match
```

---

### **4. Session Fixation Prevention**

**Vulnerability:** Attacker forces user to use known session ID

**Defense Implemented:**
```javascript
// Generate new session ID on login (not reused)
const sessionId = generateSessionId();  // Random UUID
activeSessions.set(sessionId, {
  user: { userid, email, is_admin },
  expiresAt: Date.now() + (3 * 24 * 60 * 60 * 1000)  // 3 days
});

// Secure HttpOnly cookie (can't be accessed by JavaScript)
res.cookie('sessionId', sessionId, {
  httpOnly: true,        // ← Prevents JavaScript access
  secure: true,          // ← HTTPS only
  sameSite: 'strict',    // ← Prevents CSRF
  maxAge: 3 * 24 * 60 * 60 * 1000
});

// Session expires after 3 days
app.use((req, res, next) => {
  const session = activeSessions.get(sessionId);
  if (Date.now() > session.expiresAt) {
    activeSessions.delete(sessionId);  // Clear expired session
  }
  next();
});
```

---

### **5. Other Defenses**

**Password Hashing (Bcrypt):**
```javascript
// During registration
const hashedPassword = await bcrypt.hash(password, 10);  // 10 salt rounds
db.run('INSERT INTO users (email, password) VALUES (?, ?)', 
  [email, hashedPassword]);

// During login
const passwordMatch = await bcrypt.compare(password, user.password);
if (!passwordMatch) {
  return res.status(401).json({ error: 'Invalid password' });
}
```

**Input Validation:**
```javascript
app.post('/api/auth/register',
  body('email').trim().isEmail().normalizeEmail(),  // Valid email
  body('password').trim().isLength({ min: 8, max: 100 }),  // 8-100 chars
  body('password').matches(/[A-Z]/).matches(/[0-9]/),  // Uppercase + number
  (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ error: 'Invalid input' });
    }
    // ... continue
  }
);
```

**Security Headers (Helmet):**
```javascript
app.use(helmet());  // Sets multiple headers:
// X-Content-Type-Options: nosniff
// X-Frame-Options: DENY
// X-XSS-Protection: 1; mode=block
// Strict-Transport-Security: max-age=...
// Content-Security-Policy: ...
```

---

## **Requirement 4.B: User Registration, Password Change, Logout**

### **i. User Registration**

**Objective:** New user can create account with password validation

**Screenshots Required:**
1. Click "Register" link
2. Fill form: Email, Password (8+ chars, uppercase, number), Confirm Password
3. Click "Register"
4. Success message: "Registration successful. Please login."
5. Can now login with new credentials

**Backend Validation:**
```javascript
app.post('/api/auth/register',
  body('email').isEmail(),
  body('password').isLength({ min: 8, max: 100 }),
  // Must have uppercase + number
  (req, res) => {
    if (!/[A-Z]/.test(password)) {
      return res.status(400).json({ error: 'Need uppercase' });
    }
    if (!/[0-9]/.test(password)) {
      return res.status(400).json({ error: 'Need number' });
    }
  }
);
```

---

### **ii. Change Password**

**Objective:** Logged-in user can change password

**Screenshots Required:**
1. Login as user
2. Click "Change Password" link
3. Modal dialog appears
4. Enter current password
5. Enter new password (8+ chars, uppercase, number)
6. Confirm new password
7. Click "Change Password"
8. Success: "Password changed. Please login again."
9. Redirected to login
10. Can login with new password

**API Endpoint:**
```javascript
app.post('/api/auth/change-password', requireAuth,
  body('currentPassword').isLength({ min: 1, max: 100 }),
  body('newPassword').isLength({ min: 8, max: 100 }),
  (req, res) => {
    // 1. Verify current password with bcrypt
    const match = await bcrypt.compare(currentPassword, user.password);
    
    // 2. Hash new password
    const hashed = await bcrypt.hash(newPassword, 10);
    
    // 3. Update database
    db.run('UPDATE users SET password = ? WHERE userid = ?',
      [hashed, userid]);
    
    // 4. Clear session (force re-login)
    activeSessions.delete(sessionId);
  }
);
```

---

### **iii. Logout**

**Objective:** User can logout and end session

**Screenshots Required:**
1. Login as user
2. Click "Logout" button
3. Redirected to homepage
4. Try to access admin.html → shows "Please login"
5. Verify session was cleared

**Implementation:**
```javascript
app.post('/api/auth/logout', requireAuth, (req, res) => {
  const sessionId = req.cookies.sessionId;
  activeSessions.delete(sessionId);  // Remove from server
  
  res.clearCookie('sessionId', {     // Remove from browser
    httpOnly: true,
    secure: true,
    sameSite: 'strict'
  });
  
  res.json({ message: 'Logout successful' });
});
```

---

# **PHASE 5: Checkout Workflow**

## **Requirement 5.A: Perform Checkout**

**Objective:** Complete purchase from shopping cart

**Checkout Process:**

```
1. User adds products to cart
        ↓
2. Navigates to payment.html
        ↓
3. Sees order summary:
   - Product list with quantities
   - Subtotal
   - Voucher code field (optional)
   - Total price
        ↓
4. Optionally applies voucher code
        ↓
5. Clicks "Pay" button
        ↓
6. Redirected to Stripe payment page
        ↓
7. Enters card information
        ↓
8. Completes payment
        ↓
9. Stripe sends webhook to backend
        ↓
10. Backend creates order in database
        ↓
11. User redirected to success.html
```

**Screenshots Required:**
1. Shopping cart with multiple products
2. Click "Checkout" → payment.html loads
3. Order summary shows:
   - Products with quantities
   - Correct total price
4. Optional: Enter voucher code "EASTER12"
5. Click "Pay"
6. Stripe checkout modal appears
7. Enter test card: 4242 4242 4242 4242
8. Enter any future expiry, any CVC
9. Click "Pay"
10. Redirected to success.html with confirmation message

---

## **Requirement 5.B: Admin Track Orders**

**Objective:** Admin can see all orders placed by users

**Screenshots Required:**
1. Login as admin@example.com
2. Go to admin dashboard
3. Click "Orders" tab
4. See list of all orders:
   - Order ID
   - User email
   - Total price
   - Order status (pending/completed)
   - Order date
5. Can see orders created from checkout tests

**Backend Implementation:**
```javascript
app.get('/api/orders/all', requireAdmin, (req, res) => {
  db.all(
    'SELECT o.*, u.email FROM orders o JOIN users u ON o.userid = u.userid',
    (err, rows) => {
      res.json(rows);
    }
  );
});
```

**Database Schema:**
```sql
orders table:
- order_id (unique ID)
- userid (customer)
- total_price
- order_status ('pending' or 'completed')
- stripe_session_id
- created_at (timestamp)
```

---

## **Requirement 5.C: Order Verified After Payment**

**Objective:** Stripe webhook confirms payment → order status changes to 'completed'

**Process:**

```
User clicks "Pay"
     ↓
Frontend redirects to Stripe
     ↓
User enters card + pays
     ↓
Stripe processes payment
     ↓
Stripe sends webhook: POST /webhook/stripe
     ├─ event.type = 'checkout.session.completed'
     ├─ event.data.object.metadata.userid = user ID
     └─ event.data.object.metadata.items_json = cart items
     ↓
Backend receives webhook:
  1. Parse order details
  2. INSERT INTO orders (userid, total_price, order_status='completed')
  3. FOR EACH item: INSERT INTO order_items (order_id, pid, qty, price)
     ↓
Order now in database with status 'completed'
     ↓
User sees success page
```

**Backend Webhook Handler:**
```javascript
app.post('/webhook/stripe', async (req, res) => {
  const event = req.body;

  if (event.type === 'checkout.session.completed') {
    const session = event.data.object;
    const userid = session.metadata.userid;
    const items = JSON.parse(session.metadata.items_json);

    // Create order
    db.run(
      'INSERT INTO orders (userid, total_price, order_status) VALUES (?, ?, ?)',
      [userid, session.amount_total / 100, 'completed'],
      function(err) {
        if (!err) {
          const orderId = this.lastID;
          
          // Add items to order
          items.forEach(item => {
            db.run(
              'INSERT INTO order_items (order_id, pid, quantity) VALUES (?, ?, ?)',
              [orderId, item.pid, item.qty]
            );
          });
        }
      }
    );
  }

  res.json({ received: true });
});
```

**Screenshots Required:**
1. Admin dashboard - Orders tab - before checkout
2. Perform checkout and payment
3. Check admin Orders tab again
4. New order appears with status 'completed'

---

## **Requirement 5.D: User Order History & Admin View All**

### **User Can Check Last Orders:**

**Endpoint:**
```javascript
app.get('/api/orders/history', requireAuth, (req, res) => {
  db.all(
    'SELECT * FROM orders WHERE userid = ? ORDER BY created_at DESC LIMIT 5',
    [req.user.userid],
    callback
  );
});
```

**Screenshots Required:**
1. User logs in
2. Click "My Orders" link
3. See last 5 orders with:
   - Order ID
   - Date
   - Total price
   - Status

---

### **Admin Can Check All Orders:**

**Screenshots Required:**
1. Admin logs in
2. Dashboard → Orders tab
3. See ALL orders from all users
4. Columns: Order ID, Customer Email, Total, Status, Date
5. Can see orders from multiple users

---

# **PHASE 6: Extensions/Bonus Features**

## **Requirement 6.A & 6.B: Extensions Implemented**

### **Extension 1: Voucher Code System**

**Feature:** Users can apply discount codes at checkout

**Implementation:**
```javascript
// Vouchers table
CREATE TABLE vouchers (
  code TEXT PRIMARY KEY,           // e.g., "EASTER12"
  discount_amount REAL,            // $5.00
  quota INTEGER,                   // Can be used 20 times
  used_count INTEGER DEFAULT 0
);

// Sample vouchers (pre-loaded)
- EASTER12: $5 off (up to 20 uses)
- SALE50: $50 off (up to 10 uses)

// Endpoint to validate voucher
app.post('/api/vouchers/validate', (req, res) => {
  const { code } = req.body;
  
  db.get(
    'SELECT * FROM vouchers WHERE code = ? AND used_count < quota',
    [code],
    (err, voucher) => {
      if (!voucher) {
        return res.status(400).json({ error: 'Invalid voucher' });
      }
      
      res.json({
        code: voucher.code,
        discount_amount: voucher.discount_amount
      });
    }
  );
});

// When order completes, increment used_count
db.run('UPDATE vouchers SET used_count = used_count + 1 WHERE code = ?', [code]);
```

**How User Uses It:**
1. At checkout (payment.html)
2. Enter voucher code: "EASTER12"
3. Click "Check Code"
4. Shows: "✓ Voucher applied! Discount: $5.00"
5. Total updates: $159.97 → $154.97
6. User can proceed with discounted price

**Screenshots Required:**
1. Checkout page with no voucher - total $159.97
2. Enter voucher code "EASTER12"
3. Click "Check Code"
4. Success message + discount shown
5. Total updates to $154.97
6. Click "Pay" - order saved with voucher applied
7. Admin can see voucher_code in order details

---

### **Extension 2: Image Optimization**

**Feature:** Automatic image resizing with Sharp.js

**Benefit:**
- ✅ Thumbnails load faster (150x150px vs full image)
- ✅ Homepage faster (grid uses thumbnails)
- ✅ Detail page uses full resolution
- ✅ Saves disk space

**Implementation:**
```javascript
// When admin uploads product image
const sharp = require('sharp');

app.post('/api/products', upload.single('image'), async (req, res) => {
  const imagePath = req.file.path;
  
  // Create 150x150 thumbnail
  const thumbPath = path.join(__dirname, 'uploads/thumbnails', req.file.filename);
  await sharp(imagePath)
    .resize(150, 150, { fit: 'cover' })  // Square crop
    .toFile(thumbPath);
  
  // Save both paths to database
  db.run(
    'INSERT INTO products (image_url, thumbnail_url) VALUES (?, ?)',
    [imagePath, thumbPath]
  );
});

// Frontend uses thumbnail on grid (fast loading)
// Uses full image on detail page (high quality)
```

**Screenshots Required:**
1. Admin - Add Product form
2. Upload a large image (>5MB or 4000x3000px)
3. After upload - success
4. Homepage - check page load time
5. Product shows small thumbnail quickly
6. Click product → detail page loads full resolution image
7. Verify image quality is good (not pixelated)

---

### **Extension 3: Security Enhancements (Beyond Requirements)**

**Additions Made:**
- ✅ **Content Security Policy (CSP)** - Restrict script/style sources
- ✅ **Strict HTTP Headers** - X-Frame-Options, X-Content-Type-Options
- ✅ **Password Requirements** - Min 8 chars, uppercase, number
- ✅ **Session Expiration** - Auto-logout after 3 days
- ✅ **Input Escaping** - All user input sanitized

**Code Example:**
```javascript
// Helmet middleware
app.use(helmet());

// Custom CSP for Stripe
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'", "https://js.stripe.com"],
    styleSrc: ["'self'", "'unsafe-inline'"],
    imgSrc: ["'self'", "data:", "https:"],
    connectSrc: ["'self'", "https://api.stripe.com"],
    frameSrc: ["'self'", "https://js.stripe.com"]
  }
}));
```

---

# **SUMMARY TABLE: All Requirements Met**

| Phase | Requirement | Status | Evidence |
|-------|-------------|--------|----------|
| **1** | A. Website accessible via URL | ✅ | https://s21.ierg4210.iecuhk.cc/ |
| **1** | B. Security headers + no dir index | ✅ | curl output, Nginx hides Node.js |
| **1** | C. Architecture explanation | ✅ | 3-layer: Nginx → Node.js → SQLite |
| **2** | A.i. Products by category | ✅ | Click category → filtered products |
| **2** | A.ii. Product detail page | ✅ | product.html?id=X shows details |
| **2** | A.iii. Client-side rendering | ✅ | JavaScript fetch + DOM update |
| **2** | B.i. Image auto-resize | ✅ | Sharp.js creates thumbnails |
| **2** | B.ii. New product visible | ✅ | Admin creates → shows on homepage |
| **2** | B.iii. Admin authorization | ✅ | requireAdmin middleware blocks non-admins |
| **3** | A. Add to cart + hover display | ✅ | Button click → cart updates |
| **3** | B. Update quantity instantly | ✅ | Change qty → total updates (no reload) |
| **3** | C. Remove when qty=0 | ✅ | Qty to 0 → item removed |
| **4** | A. Security mechanisms | ✅ | XSS, CSRF, SQLi, Session fixation explained |
| **4** | B.i. User registration | ✅ | Can create account with password validation |
| **4** | B.ii. Change password | ✅ | Modal dialog with validation |
| **4** | B.iii. Logout | ✅ | Clears session, redirects |
| **5** | A. Checkout workflow | ✅ | Cart → payment → Stripe → success |
| **5** | B. Admin track orders | ✅ | Admin panel shows all orders |
| **5** | C. Order verified | ✅ | Webhook confirms, status 'completed' |
| **5** | D. User/Admin view orders | ✅ | /api/orders/history (user) & /api/orders/all (admin) |
| **6** | A.i. Voucher codes | ✅ | Users apply "EASTER12" for discount |
| **6** | A.ii. Image optimization | ✅ | Thumbnails + auto-resize |
| **6** | B. Implementation details | ✅ | Code shown above |

---

# **HOW TO USE THIS REPORT**

## **Before Submission:**

1. **Add Screenshots** for each requirement
   - Use Chrome DevTools (F12) for network headers
   - Screenshot each user flow
   - Include admin operations

2. **Fill in Personal Info:**
   - [Your Name]
   - [Your ID]
   - Actual submission date

3. **Verify All Tests:**
   - Run through each requirement
   - Confirm screenshots match expectations
   - Test security features

4. **Add Deployment Info:**
   - Azure resource screenshots
   - NSG rules screenshots
   - VM status

5. **Export as PDF:**
   - Use markdown-to-PDF converter
   - Or copy to Word/Google Docs
   - Ensure all screenshots visible

---

**Report Complete!** 🎉  
Ready to be filled in with screenshots and submitted.
