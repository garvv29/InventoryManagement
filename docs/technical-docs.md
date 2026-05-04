# 🔧 SARASWATI GLOBAL - TECHNICAL DOCUMENTATION

---

## 📋 TABLE OF CONTENTS

1. [Architecture Overview](#architecture-overview)
2. [Technology Stack](#technology-stack)
3. [Project Structure](#project-structure)
4. [Database Schema](#database-schema)
5. [Core Models & Relationships](#core-models--relationships)
6. [Controllers & Methods](#controllers--methods)
7. [API Routes & Endpoints](#api-routes--endpoints)
8. [Livewire Components](#livewire-components)
9. [Helper Functions & Utilities](#helper-functions--utilities)
10. [Configuration Files](#configuration-files)

---

## 🏗️ ARCHITECTURE OVERVIEW

### **Layered Architecture**

```
┌─────────────────────────────────────────────────────────┐
│              PRESENTATION LAYER                         │
│  - Blade Templates (HTML/CSS)                           │
│  - Livewire Components (Real-time UI)                   │
│  - JavaScript (assets/js/)                              │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              APPLICATION LAYER                          │
│  - HTTP Controllers (Business Logic)                    │
│  - Livewire Classes (State Management)                  │
│  - Request Validation                                   │
│  - Service Classes (if any)                             │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              DATA LAYER                                 │
│  - Eloquent Models (ORM)                                │
│  - Model Relationships                                  │
│  - Queries & Scopes                                     │
│  - Database Migrations                                  │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              DATABASE LAYER                             │
│  - MySQL/SQLite Database                                │
│  - Tables & Relationships                               │
│  - Indexes & Constraints                                │
└─────────────────────────────────────────────────────────┘
```

### **MVC Pattern Used**

```
REQUEST → ROUTE → CONTROLLER → MODEL → DATABASE
                      ↓
                   VIEW (Blade)
                      ↑
                  RESPONSE
```

---

## 📦 TECHNOLOGY STACK

```
FRAMEWORK & CORE
├─ Laravel 11.x           (PHP Web Framework)
├─ PHP 8.2+               (Server-side language)
├─ Composer               (Package manager)
└─ Artisan                (Command-line tool)

REAL-TIME & FRONTEND
├─ Livewire 3.4           (Real-time interactive components)
├─ Laravel UI             (Bootstrap scaffolding)
├─ Blade Templating       (View rendering)
├─ JavaScript/jQuery      (Client-side logic)
└─ Bootstrap 5            (CSS Framework)

DATABASE
├─ MySQL 8.0+ / SQLite    (Data storage)
├─ Eloquent ORM           (Database abstraction)
└─ Laravel Migrations     (Schema versioning)

EXTENSIONS & PACKAGES
├─ Spatie Permission      (Role-based access control)
├─ Maatwebsite Excel      (Excel import/export)
├─ DomPDF                 (PDF generation)
├─ PHPMailer              (Email sending)
├─ Laravel Tinker         (Debug command)
└─ PHPUnit 11             (Testing framework)

DEVELOPMENT
├─ Laravel Sail           (Docker environment)
├─ Faker                  (Test data generation)
├─ Pint                   (Code formatter)
└─ Mockery                (Mocking library)
```

---

## 📂 PROJECT STRUCTURE

```
saraswati-global/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/
│   │   │   │   ├── LoginController.php
│   │   │   │   └── RegisterController.php
│   │   │   ├── CategoryController.php
│   │   │   ├── CompanyController.php          [Suppliers/Buyers]
│   │   │   ├── PurchaseController.php         [Purchase Orders]
│   │   │   ├── SalesController.php            [Sales Orders]
│   │   │   ├── WareHouseController.php        [Storage locations]
│   │   │   ├── InwardController.php           [Goods received]
│   │   │   ├── OutwardController.php          [Goods shipped]
│   │   │   ├── StockController.php            [Inventory]
│   │   │   ├── DispatchController.php         [Shipments]
│   │   │   ├── ReportController.php           [Reports & Analytics]
│   │   │   ├── TransactionController.php      [Ledger]
│   │   │   ├── ValuationController.php        [FIFO/LIFO/AVG]
│   │   │   ├── HomeController.php             [Dashboard]
│   │   │   └── [Other Controllers...]
│   │   └── Middleware/
│   │       └── [Authentication middleware]
│   │
│   ├── Models/
│   │   ├── Company.php                        [Suppliers/Buyers]
│   │   ├── Purchase.php                       [PO Header]
│   │   ├── PurchaseItem.php                   [PO Line Items]
│   │   ├── Sales.php                          [SO Header]
│   │   ├── SalesItem.php                      [SO Line Items]
│   │   ├── Warehouse.php                      [Storage location]
│   │   ├── Stock.php                          [Current inventory]
│   │   ├── InventoryTransaction.php           [All movements]
│   │   ├── Inward.php                         [Goods received]
│   │   ├── InwardItem.php
│   │   ├── Outward.php                        [Goods shipped]
│   │   ├── Dispatch.php                       [Shipment tracking]
│   │   ├── Category.php                       [Product category]
│   │   ├── SubCategory.php
│   │   ├── FifoTransaction.php                [FIFO valuation]
│   │   ├── LifoTransaction.php                [LIFO valuation]
│   │   ├── AverageTransaction.php             [Weighted average]
│   │   ├── Ageing.php                         [Stock aging]
│   │   ├── User.php
│   │   ├── CompanySetting.php
│   │   ├── EmailSetting.php
│   │   ├── GstSetting.php
│   │   └── [20+ More Models]
│   │
│   ├── Livewire/
│   │   ├── Category.php                       [Real-time category]
│   │   ├── City.php
│   │   ├── Purchase.php                       [Real-time PO]
│   │   ├── Sales.php                          [Real-time SO]
│   │   ├── State.php
│   │   └── Warehouse.php
│   │
│   ├── Exports/
│   │   ├── ExportSubCategory.php              [Excel export]
│   │   └── [Other exports...]
│   │
│   ├── Imports/
│   │   ├── SubCategoryImport.php              [Excel import]
│   │   └── [Other imports...]
│   │
│   └── Providers/
│       ├── AppServiceProvider.php
│       └── [Other providers...]
│
├── bootstrap/
│   ├── app.php                                [App initialization]
│   └── cache/
│
├── config/
│   ├── app.php                                [App config]
│   ├── database.php                           [DB config]
│   ├── auth.php
│   ├── session.php
│   ├── mail.php                               [Email config]
│   ├── cache.php
│   ├── logging.php
│   ├── queue.php
│   ├── permission.php                         [Spatie roles]
│   ├── livewire.php                           [Livewire config]
│   ├── excel.php                              [Maatwebsite config]
│   ├── dompdf.php                             [PDF config]
│   └── [Other configs...]
│
├── database/
│   ├── migrations/                            [Schema changes]
│   │   ├── xxxx_create_companies_table.php
│   │   ├── xxxx_create_purchases_table.php
│   │   ├── xxxx_create_sales_table.php
│   │   ├── xxxx_create_stock_table.php
│   │   └── [More migrations...]
│   ├── factories/
│   │   └── [Test data factories]
│   └── seeders/
│       └── [Database seeders]
│
├── public/
│   ├── index.php                              [Entry point]
│   ├── assets/
│   │   ├── DataTables/                        [Table plugin]
│   │   ├── select2/                           [Search dropdown]
│   │   ├── sweet_alert/                       [Alert dialogs]
│   │   └── font_awesome/                      [Icons]
│   └── [Static files]
│
├── resources/
│   ├── views/                                 [Blade templates]
│   │   ├── auth/
│   │   │   └── login.blade.php
│   │   ├── dashboard/
│   │   ├── companies/
│   │   ├── purchase/
│   │   ├── sales/
│   │   ├── warehouse/
│   │   ├── reports/
│   │   ├── settings/
│   │   └── layouts/
│   │       └── app.blade.php                  [Master layout]
│   ├── css/                                   [Stylesheets]
│   ├── js/                                    [JavaScript]
│   └── sass/                                  [SCSS files]
│
├── routes/
│   ├── web.php                                [All web routes]
│   ├── api.php
│   └── console.php
│
├── storage/
│   ├── app/                                   [File uploads]
│   ├── framework/
│   │   ├── cache/
│   │   ├── sessions/
│   │   └── views/
│   └── logs/
│       └── laravel.log
│
├── stubs/
│   ├── export.model.stub                      [Export template]
│   └── import.collection.stub                 [Import template]
│
├── tests/
│   ├── TestCase.php
│   ├── Feature/
│   └── Unit/
│
├── vendor/                                    [External packages]
│   ├── laravel/
│   ├── livewire/
│   ├── maatwebsite/
│   ├── barryvdh/
│   ├── spatie/
│   └── [100+ More packages]
│
├── .env                                       [Environment variables]
├── .env.example                               [Template]
├── composer.json                              [PHP dependencies]
├── composer.lock                              [Lock file]
├── package.json                               [Node dependencies]
├── vite.config.js                             [Build tool config]
├── phpunit.xml                                [Test config]
├── artisan                                    [CLI tool]
└── README.md

```

---

## 🗄️ DATABASE SCHEMA

### **Core Tables**

#### **1. companies** (Suppliers/Buyers)
```sql
CREATE TABLE companies (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    company_name VARCHAR(255) NOT NULL,
    address TEXT,
    email VARCHAR(255),
    mobile VARCHAR(20),
    custom_due_date INT DEFAULT 0,
    type ENUM('supplier','buyer','both') DEFAULT 'supplier',
    virtual_store BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    INDEX (type),
    INDEX (created_at)
);
```

#### **2. purchases** (Purchase Orders)
```sql
CREATE TABLE purchases (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    company_id BIGINT NOT NULL,
    po_number VARCHAR(50) UNIQUE NOT NULL,
    po_date DATE NOT NULL,
    due_date DATE,
    status ENUM('OPEN','PARTIAL','RECEIVED','CLOSED','CANCELLED') DEFAULT 'OPEN',
    total_amount DECIMAL(15,2),
    notes TEXT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (company_id) REFERENCES companies(id),
    INDEX (status),
    INDEX (po_date)
);
```

#### **3. purchase_items** (PO Lines)
```sql
CREATE TABLE purchase_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    purchase_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    ordered_qty DECIMAL(12,3) NOT NULL,
    received_qty DECIMAL(12,3) DEFAULT 0,
    pending_qty DECIMAL(12,3),
    rate DECIMAL(10,2) NOT NULL,
    amount DECIMAL(15,2),
    created_at TIMESTAMP,
    
    FOREIGN KEY (purchase_id) REFERENCES purchases(id),
    FOREIGN KEY (product_id) REFERENCES sub_categories(id),
    INDEX (purchase_id)
);
```

#### **4. sales** (Sales Orders)
```sql
CREATE TABLE sales (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    company_id BIGINT NOT NULL,
    so_number VARCHAR(50) UNIQUE NOT NULL,
    so_date DATE NOT NULL,
    delivery_date DATE,
    status ENUM('OPEN','PARTIAL','COMPLETED','CANCELLED') DEFAULT 'OPEN',
    total_amount DECIMAL(15,2),
    gst_amount DECIMAL(15,2),
    notes TEXT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (company_id) REFERENCES companies(id),
    INDEX (status),
    INDEX (so_date)
);
```

#### **5. warehouses** (Storage Locations)
```sql
CREATE TABLE warehouses (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    warehouse_name VARCHAR(255) NOT NULL,
    address TEXT,
    city_id BIGINT,
    state_id BIGINT,
    pincode VARCHAR(10),
    capacity DECIMAL(12,3),
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (city_id) REFERENCES cities(id),
    FOREIGN KEY (state_id) REFERENCES states(id),
    INDEX (warehouse_name)
);
```

#### **6. stock** (Current Inventory)
```sql
CREATE TABLE stock (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    warehouse_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    current_qty DECIMAL(12,3) DEFAULT 0,
    reserved_qty DECIMAL(12,3) DEFAULT 0,
    available_qty DECIMAL(12,3),
    updated_at TIMESTAMP,
    
    FOREIGN KEY (warehouse_id) REFERENCES warehouses(id),
    FOREIGN KEY (product_id) REFERENCES sub_categories(id),
    UNIQUE KEY unique_warehouse_product (warehouse_id, product_id),
    INDEX (product_id)
);
```

#### **7. inventory_transactions** (All Stock Movements)
```sql
CREATE TABLE inventory_transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_id BIGINT NOT NULL,
    warehouse_id BIGINT NOT NULL,
    transaction_type ENUM('INWARD','OUTWARD','ADJUSTMENT','SCRAP') NOT NULL,
    quantity DECIMAL(12,3) NOT NULL,
    rate DECIMAL(10,2),
    reference_id BIGINT,                         -- PO/SO/Adjustment ID
    reference_type VARCHAR(50),                  -- 'Purchase'/'Sales'
    transaction_date DATETIME NOT NULL,
    notes TEXT,
    created_at TIMESTAMP,
    
    FOREIGN KEY (product_id) REFERENCES sub_categories(id),
    FOREIGN KEY (warehouse_id) REFERENCES warehouses(id),
    INDEX (product_id, warehouse_id),
    INDEX (transaction_type),
    INDEX (transaction_date)
);
```

#### **8. fifo_transactions** (FIFO Valuation)
```sql
CREATE TABLE fifo_transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_id BIGINT NOT NULL,
    warehouse_id BIGINT NOT NULL,
    inward_qty DECIMAL(12,3),
    outward_qty DECIMAL(12,3) DEFAULT 0,
    remaining_qty DECIMAL(12,3),
    rate DECIMAL(10,2),
    stack_id BIGINT,
    created_at TIMESTAMP,
    
    FOREIGN KEY (product_id) REFERENCES sub_categories(id),
    INDEX (product_id, remaining_qty)
);
```

#### **9. lifo_transactions** (LIFO Valuation)
```sql
CREATE TABLE lifo_transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_id BIGINT NOT NULL,
    inward_qty DECIMAL(12,3),
    outward_qty DECIMAL(12,3) DEFAULT 0,
    rate DECIMAL(10,2),
    created_at TIMESTAMP,
    
    FOREIGN KEY (product_id) REFERENCES sub_categories(id)
);
```

#### **10. ageing** (Stock Age Tracking)
```sql
CREATE TABLE ageing (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_id BIGINT NOT NULL,
    warehouse_id BIGINT NOT NULL,
    age_days INT,
    quantity DECIMAL(12,3),
    value DECIMAL(15,2),
    age_bracket VARCHAR(50),                    -- '0-30','30-60','60-90','90+'
    calculated_at TIMESTAMP,
    
    FOREIGN KEY (product_id) REFERENCES sub_categories(id),
    INDEX (age_days, age_bracket)
);
```

#### **11. categories** (Product Categories)
```sql
CREATE TABLE categories (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(255) NOT NULL,
    description TEXT,
    created_at TIMESTAMP
);
```

#### **12. sub_categories** (Products/Sub-categories)
```sql
CREATE TABLE sub_categories (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    category_id BIGINT NOT NULL,
    sub_category_name VARCHAR(255) NOT NULL,
    hsn_code VARCHAR(20),
    description TEXT,
    created_at TIMESTAMP,
    
    FOREIGN KEY (category_id) REFERENCES categories(id),
    INDEX (category_id)
);
```

#### **13. users** (System Users)
```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255),
    role_id BIGINT,
    is_active BOOLEAN DEFAULT TRUE,
    last_login TIMESTAMP NULL,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (role_id) REFERENCES roles(id),
    INDEX (email)
);
```

#### **14. roles** (Spatie Permission)
```sql
CREATE TABLE roles (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(125) NOT NULL,
    guard_name VARCHAR(125),
    created_at TIMESTAMP
);
```

#### **15. company_settings** (Global Settings)
```sql
CREATE TABLE company_settings (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    company_name VARCHAR(255),
    address TEXT,
    tax_id VARCHAR(50),
    phone VARCHAR(20),
    email VARCHAR(255),
    website VARCHAR(255),
    created_at TIMESTAMP
);
```

---

## 🔗 CORE MODELS & RELATIONSHIPS

### **Entity Relationship Diagram**

```
┌──────────────┐
│   Company    │
│ (Suppliers)  │
└──────┬───────┘
       │ 1:N
       ├─→ Purchase (1:Many)
       └─→ Sales (1:Many)

┌──────────────┐
│  Purchase    │◄─────┐
│   (PO)       │      │ 1:N
└──────┬───────┘      │
       │              │
       │ 1:N          │
       ├─→ PurchaseItem
       │              │
       │ 1:N          │
       └─→ InventoryTransaction (INWARD)
                      │
                      │
┌──────────────┐      │ 1:N
│   Warehouse  │◄─────┘
└──────┬───────┘
       │ 1:N
       └─→ Stock

┌──────────────┐
│    Stock     │◄─┐ 1:N
│ (Inventory)  │  │ From: PurchaseItem + InventoryTransaction
└──────┬───────┘  │
       │          │
       │ 1:N      │
       └─→ InventoryTransaction

┌────────────────────┐
│InventoryTxn (Main) │
│ INWARD/OUTWARD/    │
│ ADJUSTMENT/SCRAP   │
└────────┬───────────┘
         │ 1:N (based on type)
         ├─→ FifoTransaction (if FIFO valuation)
         ├─→ LifoTransaction (if LIFO valuation)
         ├─→ AverageTransaction (if AVG valuation)
         └─→ Ageing (calculate stock age)

┌──────────────┐
│     Sales    │◄─────┐
│    (SO)      │      │ 1:N
└──────┬───────┘      │
       │              │
       │ 1:N          │
       ├─→ SalesItem  │
       │              │
       │ 1:N          │
       └─→ Dispatch (OUTWARD)
```

### **Model Code Examples**

#### **Company Model**
```php
class Company extends Model {
    public function purchases() {
        return $this->hasMany(Purchase::class);
    }
    
    public function sales() {
        return $this->hasMany(Sales::class);
    }
}
```

#### **Purchase Model**
```php
class Purchase extends Model {
    public function company() {
        return $this->belongsTo(Company::class);
    }
    
    public function items() {
        return $this->hasMany(PurchaseItem::class);
    }
    
    public function transactions() {
        return $this->hasMany(InventoryTransaction::class, 'reference_id')
                    ->where('reference_type', 'Purchase');
    }
}
```

#### **Stock Model**
```php
class Stock extends Model {
    public function warehouse() {
        return $this->belongsTo(Warehouse::class);
    }
    
    public function product() {
        return $this->belongsTo(SubCategory::class, 'product_id');
    }
}
```

#### **InventoryTransaction Model**
```php
class InventoryTransaction extends Model {
    public function product() {
        return $this->belongsTo(SubCategory::class);
    }
    
    public function warehouse() {
        return $this->belongsTo(Warehouse::class);
    }
    
    public function scopeInward($query) {
        return $query->where('transaction_type', 'INWARD');
    }
    
    public function scopeOutward($query) {
        return $query->where('transaction_type', 'OUTWARD');
    }
}
```

---

## 🎮 CONTROLLERS & METHODS

### **PurchaseController - Key Methods**

```php
class PurchaseController extends Controller {
    
    // GET - List all POs
    public function index() {
        $purchases = Purchase::with('company', 'items')->paginate(15);
        return view('purchase.index', compact('purchases'));
    }
    
    // GET - Create PO form
    public function create($id) {
        $company = Company::findOrFail($id);
        $categories = Category::all();
        return view('purchase.create', compact('company', 'categories'));
    }
    
    // POST - Save new PO
    public function store(Request $request) {
        $validated = $request->validate([
            'company_id' => 'required|exists:companies',
            'po_date' => 'required|date',
            'items' => 'required|array'
        ]);
        
        $po = Purchase::create($validated);
        
        foreach($request->items as $item) {
            PurchaseItem::create([
                'purchase_id' => $po->id,
                'product_id' => $item['product_id'],
                'ordered_qty' => $item['qty'],
                'rate' => $item['rate']
            ]);
        }
        
        return redirect("/purchase-show/{$po->id}");
    }
    
    // GET - Show PO details
    public function show($id) {
        $po = Purchase::with('company', 'items')->findOrFail($id);
        return view('purchase.show', compact('po'));
    }
    
    // POST - Receive goods (Partial/Full)
    public function partial_receive_save(Request $request) {
        $poItem = PurchaseItem::findOrFail($request->item_id);
        
        InventoryTransaction::create([
            'product_id' => $poItem->product_id,
            'warehouse_id' => $request->warehouse_id,
            'transaction_type' => 'INWARD',
            'quantity' => $request->received_qty,
            'rate' => $poItem->rate,
            'reference_id' => $poItem->purchase_id,
            'reference_type' => 'Purchase'
        ]);
        
        // Update Stock
        Stock::updateOrCreate(
            ['warehouse_id' => $request->warehouse_id, 'product_id' => $poItem->product_id],
            ['current_qty' => DB::raw("current_qty + {$request->received_qty}")]
        );
        
        // Update PurchaseItem
        $poItem->update([
            'received_qty' => $poItem->received_qty + $request->received_qty,
            'pending_qty' => $poItem->ordered_qty - ($poItem->received_qty + $request->received_qty)
        ]);
        
        return response()->json(['success' => true]);
    }
}
```

### **SalesController - Key Methods**

```php
class SalesController extends Controller {
    
    // POST - Create Sales Order
    public function store(Request $request) {
        $so = Sales::create($request->validated());
        
        foreach($request->items as $item) {
            SalesItem::create([
                'sales_id' => $so->id,
                'product_id' => $item['product_id'],
                'qty' => $item['qty'],
                'rate' => $item['rate']
            ]);
            
            // Reserve stock
            Stock::where('product_id', $item['product_id'])
                 ->increment('reserved_qty', $item['qty']);
        }
        
        return redirect("/sales-show/{$so->id}");
    }
    
    // POST - Dispatch goods
    public function dispatch(Request $request) {
        $so = Sales::findOrFail($request->so_id);
        
        foreach($so->items as $item) {
            InventoryTransaction::create([
                'product_id' => $item->product_id,
                'warehouse_id' => $request->warehouse_id,
                'transaction_type' => 'OUTWARD',
                'quantity' => $item->qty,
                'reference_id' => $so->id,
                'reference_type' => 'Sales'
            ]);
            
            // Update stock
            Stock::where(['warehouse_id' => $request->warehouse_id, 
                         'product_id' => $item->product_id])
                 ->decrement('current_qty', $item->qty)
                 ->decrement('reserved_qty', $item->qty);
        }
        
        $so->update(['status' => 'DISPATCHED']);
        
        return response()->json(['success' => true]);
    }
}
```

### **ReportController - Key Methods**

```php
class ReportController extends Controller {
    
    // GET - Stock Aging Report
    public function ageing() {
        $ageing = Ageing::query()
            ->selectRaw('age_bracket, SUM(quantity) as total_qty, SUM(value) as total_value')
            ->groupBy('age_bracket')
            ->get();
        
        return view('reports.ageing', compact('ageing'));
    }
    
    // GET - Stock Valuation Report
    public function valuation($method = 'FIFO') {
        if($method === 'FIFO') {
            $valuations = DB::table('fifo_transactions')
                ->groupBy('product_id')
                ->selectRaw('product_id, SUM(remaining_qty * rate) as total_value')
                ->get();
        }
        
        return view('reports.valuation', compact('valuations'));
    }
}
```

---

## 🛣️ API ROUTES & ENDPOINTS

### **Authentication Routes**
```php
GET  /                           → Login page
POST /login                      → User authentication
GET  /logout                     → Logout user
```

### **Company/Buyer Routes**
```php
GET    /buyers                   → List all buyers/suppliers
GET    /buyers_create            → Create form
POST   /buyers_store             → Save new buyer
GET    /buyers_edit/{id}         → Edit form
POST   /buyers_update/{id}       → Update buyer
GET    /buyers_show/{id}         → View buyer details
DELETE /buyers_delete/{id}       → Delete buyer
POST   /get_check_buyer_supplier_name  → Validation
POST   /get_buyer_supplier_name_edit   → Get details
```

### **Purchase Order Routes**
```php
GET    /purchase                          → List all POs
GET    /purchase-create/{id}              → PO creation form
POST   /save-purchase-order               → Save PO
GET    /purchase-edit/{id}                → Edit PO
POST   /purchase-update/{id}              → Update PO
GET    /purchase-show/{id}                → View PO details
GET    /purchase-delete/{id}              → Delete PO
POST   /po-partial-received-save          → Record receipt
POST   /po-partial-closed-save            → Mark partial closed
POST   /total-closed                      → Close PO
POST   /get_received_quantity             → Get received qty
POST   /update-partial-received-quantity  → Update qty
POST   /po_pre_close_save                 → Pre-close PO
GET    /po_pre_close_report/{id}          → Pre-close report
```

### **Sales Order Routes**
```php
GET    /sales                   → List all SOs
GET    /sales-create/{id}       → SO creation form
POST   /save-sales-order        → Save SO
GET    /sales-edit/{id}         → Edit SO
POST   /sales-update/{id}       → Update SO
GET    /sales-show/{id}         → View SO details
GET    /sales-delete/{id}       → Delete SO
POST   /get_received_qty_so     → Get qty data
```

### **Warehouse Routes**
```php
GET    /warehouse               → List warehouses
GET    /warehouse-create        → Create form
POST   /warehouse-store         → Save warehouse
GET    /warehouse-edit/{id}     → Edit form
POST   /warehouse-update/{id}   → Update warehouse
GET    /warehouse-show/{id}     → View details
DELETE /warehouse-delete/{id}   → Delete warehouse
POST   /get_city_list           → Get city dropdown
```

### **Settings Routes**
```php
GET    /company-setting         → Company settings
POST   /company-edit            → Update settings
GET    /email                   → Email configuration
POST   /emails-edit             → Save email settings
GET    /gst-setting             → GST settings
POST   /gst-setting-store       → Add GST
POST   /gst-setting-update      → Update GST
GET    /gst-setting-delete/{id} → Delete GST
GET    /shortage-setting        → Shortage rules
POST   /shortage-edit           → Save shortage rules
```

### **Report Routes**
```php
GET    /reports                 → Reports dashboard
GET    /reports/ageing          → Stock aging report
GET    /reports/valuation       → Stock valuation
GET    /reports/movement        → Stock movement
POST   /export-report           → Export to Excel/PDF
```

### **User & Profile Routes**
```php
GET    /dashboard               → Home dashboard
GET    /users_profile/{user_id} → User profile
POST   /profile-update/{user_id}        → Update profile
POST   /password-update/{user_id}       → Change password
GET    /users                   → User list (Admin)
GET    /users/{id}              → User details
POST   /users                   → Create user (Admin)
POST   /users/{id}              → Update user (Admin)
DELETE /users/{id}              → Delete user (Admin)
GET    /roles                   → Role management
POST   /roles                   → Create role
```

---

## ⚡ LIVEWIRE COMPONENTS

### **Livewire Components Purpose**

Livewire components provide **real-time, interactive UI** without page reloads.

#### **1. Category Component**
```php
// app/Livewire/Category.php
class Category extends Component {
    public $selectedCategory = null;
    public $subCategories = [];
    
    #[On('category-changed')]
    public function updateSubCategories() {
        if($this->selectedCategory) {
            $this->subCategories = SubCategory::where(
                'category_id', $this->selectedCategory
            )->get();
        }
    }
    
    public function render() {
        return view('livewire.category');
    }
}
```

#### **2. City Component**
```php
// app/Livewire/City.php
class City extends Component {
    public $selectedCity = null;
    public $state = null;
    
    public function updatedSelectedCity() {
        $city = CityState::find($this->selectedCity);
        $this->state = $city?->state_id;
    }
    
    public function render() {
        return view('livewire.city');
    }
}
```

**Key Livewire Features Used:**
- `#[On(...)]` - Listen to events
- `updatedProperty()` - React to property changes
- `dispatch()` - Emit events to parent
- Real-time validation
- Server-side state management

---

## 🔧 HELPER FUNCTIONS & UTILITIES

### **Common Helper Functions**

```php
// Stock calculation
function getAvailableStock($productId, $warehouseId) {
    return Stock::where([
        'product_id' => $productId,
        'warehouse_id' => $warehouseId
    ])->value('current_qty') - reserved_qty;
}

// FIFO calculation
function getFifoValue($productId) {
    return FifoTransaction::where('product_id', $productId)
        ->where('remaining_qty', '>', 0)
        ->sum(DB::raw('remaining_qty * rate'));
}

// Generate PO number
function generatePoNumber() {
    $lastPo = Purchase::orderBy('id', 'desc')->first();
    $number = ($lastPo?->id ?? 0) + 1;
    return 'PO-' . date('Y') . '-' . str_pad($number, 5, '0', STR_PAD_LEFT);
}

// Calculate aging
function calculateAging($productId, $warehouseId) {
    $transaction = InventoryTransaction::where([
        'product_id' => $productId,
        'warehouse_id' => $warehouseId,
        'transaction_type' => 'INWARD'
    ])->orderBy('transaction_date')->first();
    
    return $transaction ? now()->diffInDays($transaction->transaction_date) : 0;
}
```

---

## ⚙️ CONFIGURATION FILES

### **.env File Structure**
```env
APP_NAME="Saraswati Global"
APP_ENV=production
APP_DEBUG=false
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=saraswati_global
DB_USERNAME=root
DB_PASSWORD=

MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password

CACHE_DRIVER=file
SESSION_DRIVER=file
QUEUE_CONNECTION=sync
```

### **Key Config Files**

**config/permission.php**
- Spatie permission configuration
- Role/Permission models
- Cache settings

**config/livewire.php**
- Livewire polling intervals
- Asset URL
- Script placement

**config/excel.php**
- Maatwebsite Excel settings
- Import/Export defaults
- Sheet mapping

**config/dompdf.php**
- PDF generation settings
- Font paths
- Paper sizes

---

## 🚀 COMMAND LINE COMMANDS

### **Useful Artisan Commands**

```bash
# Database
php artisan migrate                    # Run migrations
php artisan migrate:rollback          # Rollback migrations
php artisan db:seed                   # Seed database
php artisan tinker                    # Interactive shell

# Code Generation
php artisan make:controller {name}    # Generate controller
php artisan make:model {name}         # Generate model
php artisan make:livewire {name}      # Generate Livewire component

# Cache & Optimization
php artisan cache:clear               # Clear cache
php artisan view:clear                # Clear views
php artisan route:cache               # Cache routes

# Development
php artisan serve                     # Start dev server (port 8000)
php artisan tinker                    # Debug console
```

---

## 📝 BEST PRACTICES

1. **Always validate input** - Use Request validation classes
2. **Use Transactions** - DB::transaction() for multi-step operations
3. **Index frequently queried columns** - Improve performance
4. **Use relationships** - Don't use raw queries
5. **Cache expensive operations** - Use Laravel cache
6. **Log important events** - Use Log facade
7. **Soft delete sensitive data** - Use SoftDeletes trait
8. **Write tests** - Use PHPUnit for critical functions
9. **Follow PSR-4** - Standard PHP naming conventions
10. **Use Livewire for real-time** - Not AJAX for every interaction

---

## 🔒 SECURITY CONSIDERATIONS

- ✅ Use Laravel's built-in CSRF protection
- ✅ Validate & sanitize all inputs
- ✅ Use prepared statements (Eloquent does this)
- ✅ Hash passwords with bcrypt
- ✅ Use Spatie permissions for RBAC
- ✅ Log all critical operations
- ✅ Keep dependencies updated
- ✅ Use HTTPS in production
- ✅ Rate limit API endpoints
- ✅ Encrypt sensitive data at rest

---

**Ab aapko complete technical documentation mil gya! Kya aur chahiye?** 🎯

