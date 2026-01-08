# STATUS SHARAN - Supermarket GST Billing System

## 🚀 Premium Offline-First POS Software

A complete **Supermarket Billing & Inventory Management System** with multi-role access control, real-time GST calculations, and a premium dark-themed UI with glassmorphism effects.

---

## 📋 Project Overview

**Tech Stack:**
- **Frontend:** React 19 + Vite + Tailwind CSS 4.0 + Framer Motion + Recharts
- **Backend:** Node.js + Express.js
- **Database:** SQLite3 (Offline-first)
- **Authentication:** JWT + bcrypt

---

## 👥 User Roles & Features

### 1️⃣ **SUPER ADMIN (God Mode)**
**Purpose:** Complete business oversight and system control

**Features:**
- ✅ **User Management:** Create/Edit/Delete Admin and Cashier accounts
- ✅ **Global Analytics:** Revenue trends, profit estimation, inventory valuation
- ✅ **GST Tax Reports:** Date-range based CGST/SGST summaries for compliance
- ✅ **Database Backup:** Export entire system data to JSON
- ✅ **Sales Graphs:** 7-day revenue visualization with Recharts
- ✅ **System Security:** Root-level access controls

**Dashboard Sections:**
- God Dashboard (Analytics)
- Access Control (User Management)
- Tax Audits (GST Reports)
- Kernel Matrix (Settings & Backup)

---

### 2️⃣ **ADMIN (Manager)**
**Purpose:** Daily operations and inventory control

**Features:**
- ✅ **Inventory Master:** Add/Edit/Delete products with barcode, HSN, GST rates
- ✅ **Low Stock Alerts:** Automatic red warnings for items ≤10 units
- ✅ **Daily Operations:** Real-time tracking of today's sales, cash vs online
- ✅ **Sales History:** Search past bills by Bill No or Customer Mobile
- ✅ **Stock Management:** Update quantities, pricing, and GST slabs

**Dashboard Sections:**
- Daily Ops (Live Pulse)
- Inventory Master (SKU Ledger)
- Sales History (Transaction Archives)

---

### 3️⃣ **CASHIER (User)**
**Purpose:** Fast and accurate billing at POS counter

**Features:**
- ✅ **Barcode Scanner Integration:** Auto-add items via barcode input
- ✅ **Manual Search:** Fallback product search by name
- ✅ **Real-time GST Calculation:** Automatic CGST + SGST splitting
- ✅ **Payment Modes:** Cash, UPI, Card selection
- ✅ **Stock Validation:** Prevents overselling with live stock checks
- ✅ **Keyboard Shortcuts:**
  - `F2` - Finalize & Print Bill
  - `F4` - Start New Bill
  - `F5` - Cancel Current Bill
- ✅ **Shift Analytics:** Today's total collection display
- ✅ **Recent Bills:** Last 5 invoices quick view

**UI Design:**
- High-contrast minimalist interface for speed
- Large fonts for easy readability
- Instant feedback on all actions

---

## 🗄️ Database Schema

### **Users Table**
```sql
- id (PRIMARY KEY)
- username (UNIQUE)
- password (bcrypt hashed)
- role (super_admin | admin | cashier)
```

### **Inventory Table**
```sql
- id (PRIMARY KEY)
- barcode (UNIQUE)
- product_name
- hsn_code
- unit_price
- stock_qty
- gst_rate
```

### **Invoices Table**
```sql
- id (PRIMARY KEY)
- bill_no (UNIQUE)
- customer_mobile
- date (TIMESTAMP)
- sub_total
- cgst
- sgst
- grand_total
- payment_mode
```

### **InvoiceItems Table**
```sql
- id (PRIMARY KEY)
- invoice_id (FOREIGN KEY)
- product_id
- product_name
- quantity
- price
- gst_rate
- total
```

---

## 🔐 Default Login Credentials

**Super Admin:**
- Username: `admin`
- Password: `admin123`

*(Use Super Admin to create Admin and Cashier accounts)*

---

## 🛠️ Installation & Setup

### **Prerequisites:**
- Node.js 18+ installed
- npm or yarn package manager

### **Backend Setup:**
```bash
cd backend
npm install
npm start
# Server runs on http://localhost:5000
```

### **Frontend Setup:**
```bash
cd frontend
npm install
npm run dev
# UI runs on http://localhost:5173
```

---

## 📡 API Endpoints

### **Authentication**
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - Create new user (Super Admin only)
- `GET /api/auth/users` - Get all users (Super Admin only)
- `PUT /api/auth/users/:id` - Update user (Super Admin only)
- `DELETE /api/auth/users/:id` - Delete user (Super Admin only)

### **Inventory**
- `GET /api/inventory` - Get all products
- `POST /api/inventory` - Add new product (Admin/Super Admin)
- `PUT /api/inventory/:id` - Update product (Admin/Super Admin)
- `DELETE /api/inventory/:id` - Delete product (Admin/Super Admin)
- `GET /api/inventory/barcode/:barcode` - Search by barcode

### **Billing**
- `POST /api/billing/generate` - Create invoice & deduct stock
- `GET /api/billing/history` - Get all invoices
- `GET /api/billing/daily-summary` - Today's sales summary
- `GET /api/billing/:id` - Get invoice details

### **Reports**
- `GET /api/reports/analytics` - 7-day sales data
- `GET /api/reports/gst-report` - GST summary by date range
- `GET /api/reports/backup-json` - Full database JSON export
- `GET /api/reports/backup-csv` - Invoice CSV export

---

## 🎨 Design Philosophy

### **Color Palette:**
- **Primary:** Indigo (#6366f1) & Violet (#8b5cf6)
- **Background:** Slate-950 (#020617)
- **Accents:** Emerald (success), Rose (alerts), Sky (info)

### **UI/UX Principles:**
- **Glassmorphism:** Semi-transparent frosted cards with backdrop blur
- **Micro-animations:** Framer Motion for smooth transitions
- **Typography:** Plus Jakarta Sans (Google Fonts)
- **Accessibility:** High contrast for cashier speed
- **Responsiveness:** Optimized for 1920x1080 desktop displays

---

## 🔥 Key Features

### **Business Logic:**
✅ Automatic stock deduction on bill finalization  
✅ Transaction-safe database operations  
✅ Real-time GST splitting (CGST + SGST)  
✅ Low stock threshold alerts (≤10 units)  
✅ Multi-payment mode support  
✅ Date-range based reporting  

### **Security:**
✅ JWT token-based authentication  
✅ Role-based access control (RBAC)  
✅ Password hashing with bcrypt  
✅ Protected API routes with middleware  
✅ Self-deletion prevention for Super Admin  

### **Performance:**
✅ Offline-first SQLite database  
✅ Optimized React rendering with keys  
✅ Lazy loading for large inventories  
✅ Debounced search inputs  

---

## 📦 Project Structure

```
supermarket-billing/
├── backend/
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── inventoryController.js
│   │   └── billingController.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── inventory.js
│   │   ├── billing.js
│   │   └── reports.js
│   ├── database.js
│   ├── server.js
│   ├── .env
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── ProtectedRoute.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── SuperAdmin/
│   │   │   │   └── SuperAdminDashboard.jsx
│   │   │   ├── Admin/
│   │   │   │   └── AdminDashboard.jsx
│   │   │   └── Cashier/
│   │   │       └── BillingScreen.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── package.json
│
└── README.md
```

---

## 🚨 Important Notes

### **Stock Management:**
- Stock is automatically deducted when a bill is finalized
- Cashiers cannot add more items than available stock
- Low stock alerts appear in Admin dashboard when qty ≤ 10

### **GST Calculation:**
- GST is split equally: 50% CGST + 50% SGST
- Example: 18% GST = 9% CGST + 9% SGST
- Supported GST slabs: 5%, 12%, 18%, 28%

### **Data Backup:**
- Super Admin can export full database to JSON
- CSV export available for invoice history
- Recommended: Daily backups for data safety

---

## 🎯 Future Enhancements

- [ ] Thermal printer integration (3-inch receipt)
- [ ] Barcode label printing
- [ ] Supplier/Vendor management
- [ ] Purchase order tracking
- [ ] Batch & expiry date management
- [ ] Multi-store support
- [ ] WhatsApp bill sharing
- [ ] Offline sync with cloud backup

---

## 📞 Support & Credits

**Developed by:** Antigravity AI  
**Project Name:** STATUS SHARAN Supermarket POS  
**Version:** 2.0  
**License:** Proprietary  

---

## 🔧 Troubleshooting

### **Backend not starting:**
```bash
# Check if port 5000 is available
netstat -ano | findstr :5000

# Install dependencies again
cd backend
rm -rf node_modules package-lock.json
npm install
```

### **Frontend styles not loading:**
```bash
# Ensure Tailwind plugin is installed
cd frontend
npm install -D @tailwindcss/vite
npm run dev
```

### **Database errors:**
```bash
# Delete and recreate database
cd backend
rm supermarket.db
npm start  # Auto-creates fresh DB with default admin
```

---

**🎉 Your STATUS SHARAN POS System is ready to use!**

Login at: http://localhost:5173  
Default credentials: `admin` / `admin123`
