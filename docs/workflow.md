# 📋 SARASWATI GLOBAL - WORKFLOWS & WORKING GUIDE

---

## 🎯 PROJECT OBJECTIVE

**Saraswati Global** ek complete inventory management system hai jo companies ke liye banaya gaya hai। Is system se aap:
- Suppliers/Buyers ke sath transactions manage kar sakte ho
- Purchase Orders (PO) create aur track kar sakte ho
- Sales Orders (SO) handle kar sakte ho
- Warehouse inventory maintain kar sakte ho
- Stock transactions record kar sakte ho
- Reports generate kar sakte ho

---

## 🔄 MAIN WORKFLOWS

### **WORKFLOW 1: SUPPLIER/BUYER MANAGEMENT**

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  Home/Dashboard                                             │
│         ↓                                                   │
│  "/buyers" → View all suppliers/buyers                      │
│         ↓                                                   │
│  "/buyers_create" → Create New Company                      │
│         ├─ Company Name                                     │
│         ├─ Address                                          │
│         ├─ Email                                            │
│         ├─ Mobile                                           │
│         ├─ Type (Supplier/Buyer)                            │
│         └─ Virtual Store (Y/N)                              │
│         ↓                                                   │
│  POST "/buyers_store" → Database mein save                  │
│         ↓                                                   │
│  "/buyers" → List updated, New company visible              │
│         ↓                                                   │
│  "/buyers_edit/{id}" → Edit karna ho to edit               │
│         ↓                                                   │
│  "/buyers_show/{id}" → Company details dekho               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Model Involved**: `Company.php`

**Database Table**: `companies`
```
- id
- company_name
- address
- email
- mobile
- custom_due_date
- type (supplier/buyer)
- virtual_store
- created_at, updated_at
```

---

### **WORKFLOW 2: PURCHASE ORDER (PO) - BUYING GOODS**

```
┌──────────────────────────────────────────────────────────────────────┐
│                                                                      │
│  STEP 1: View All POs                                                │
│  "/purchase" → List of all purchase orders                           │
│         ↓                                                             │
│  STEP 2: Select Supplier aur Create PO                               │
│  "/buyers" → Select supplier → Button "Create PO"                    │
│         ↓                                                             │
│  "/purchase-create/{supplier_id}" → PO Creation Form                 │
│         ├─ Supplier Name (auto-filled)                               │
│         ├─ PO Date                                                   │
│         ├─ Due Date                                                  │
│         ├─ Add Items (Product + Quantity + Rate)                     │
│         │  ├─ Category select → Sub-Category select → Product        │
│         │  ├─ Quantity (kitna mangwana hai)                          │
│         │  ├─ Rate per unit                                          │
│         │  └─ Add More Items button                                  │
│         └─ Total Amount (auto-calculated)                            │
│         ↓                                                             │
│  STEP 3: Save PO                                                     │
│  POST "/save-purchase-order" → Database mein save                    │
│         ↓                                                             │
│  Status: "OPEN" (Pending receipt)                                    │
│         ↓                                                             │
│  STEP 4: Receive Goods (Partial/Full)                                │
│  "/purchase-show/{id}" → PO details dekho                            │
│         ├─ Button: "Receive Goods"                                   │
│         ↓                                                             │
│  Modal/Form: Receive Quantity                                        │
│         ├─ For each item: Current Qty → Received Qty enter           │
│         ├─ QC Status (Pass/Reject)                                   │
│         └─ Warehouse Location select                                 │
│         ↓                                                             │
│  POST "/po-partial-received-save" → Receipt save                     │
│         ├─ Stock update in warehouse                                 │
│         ├─ Transaction record (INWARD)                               │
│         └─ Create InventoryTransaction entry                         │
│         ↓                                                             │
│  STEP 5: Check Status                                                │
│         ├─ If all items received → Status: "RECEIVED" (Complete)    │
│         ├─ If partial received → Status: "PARTIAL" (Awaiting more)  │
│         └─ Show pending quantities                                   │
│         ↓                                                             │
│  STEP 6: Close PO (Optional)                                         │
│  "/purchase-show/{id}" → Button "Close PO"                           │
│         ├─ Mark remaining items as "Will not receive"                │
│         └─ Status: "CLOSED"                                          │
│         ↓                                                             │
│  STEP 7: Invoice & Payment                                           │
│  Generate PDF invoice                                                │
│  Record payment                                                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

**Models Involved**: 
- `Purchase.php` (PO header)
- `PurchaseItem.php` (PO line items)
- `Stock.php` (Warehouse stock)
- `InventoryTransaction.php` (FIFO/LIFO tracking)

**Database Tables**:
```
purchases
├─ id
├─ company_id (Supplier)
├─ po_number
├─ po_date
├─ due_date
├─ status (OPEN, PARTIAL, RECEIVED, CLOSED)
├─ total_amount
└─ created_at

purchase_items
├─ id
├─ purchase_id
├─ product_id
├─ ordered_qty
├─ received_qty
├─ pending_qty
├─ rate
└─ amount

stock
├─ id
├─ warehouse_id
├─ product_id
├─ current_qty
├─ reserved_qty
└─ updated_at
```

---

### **WORKFLOW 3: SALES ORDER (SO) - SELLING GOODS**

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  STEP 1: Create Sales Order                                      │
│  "/sales" → View all sales orders                                │
│         ↓                                                         │
│  "/buyers" → Select customer → Button "Create SO"                │
│         ↓                                                         │
│  "/sales-create/{customer_id}" → SO Creation Form                │
│         ├─ Customer Name (auto-filled)                           │
│         ├─ SO Date                                               │
│         ├─ Delivery Date                                         │
│         ├─ Add Items                                             │
│         │  ├─ Category → Sub-Category → Product                  │
│         │  ├─ Quantity (kitna bechna hai - stock se)             │
│         │  ├─ Rate per unit                                      │
│         │  ├─ Discount (if any)                                  │
│         │  ├─ GST%                                               │
│         │  └─ Add More Items                                     │
│         └─ Total Amount (auto-calculated with GST)               │
│         ↓                                                         │
│  STEP 2: Save SO                                                 │
│  POST "/save-sales-order" → Database mein save                   │
│         ├─ Check stock availability                              │
│         ├─ Reserve qty from warehouse                            │
│         └─ Status: "OPEN"                                        │
│         ↓                                                         │
│  STEP 3: Pick Items from Warehouse                               │
│  "/sales-show/{id}" → SO details                                 │
│         ├─ Button: "Pick Items"                                  │
│         ↓                                                         │
│  Modal: Select Warehouse Locations                               │
│         ├─ For each item: Pick from which location               │
│         └─ Verify quantity available                             │
│         ↓                                                         │
│  STEP 4: Generate Dispatch/Invoice                               │
│         ├─ Create Dispatch record                                │
│         ├─ Generate PDF Invoice                                  │
│         ├─ Print Shipping Label                                  │
│         └─ Create LR (Lorry Receipt)                             │
│         ↓                                                         │
│  STEP 5: Dispatch Goods                                          │
│  Status: "DISPATCHED"                                            │
│         ├─ Goods removed from warehouse stock                    │
│         ├─ Outward Transaction created                           │
│         └─ Update InventoryTransaction (FIFO/LIFO)               │
│         ↓                                                         │
│  STEP 6: Delivery Confirmation                                   │
│  Customer receives goods                                         │
│         ├─ Mark as "DELIVERED"                                   │
│         └─ Generate final invoice with delivery proof            │
│         ↓                                                         │
│  STEP 7: Payment Collection                                      │
│  Record payment received                                         │
│  Status: "COMPLETED"                                             │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**Models Involved**:
- `Sales.php` (SO header)
- `SalesItem.php` (SO line items)
- `Dispatch.php` (Shipment tracking)
- `InventoryTransaction.php`

---

### **WORKFLOW 4: WAREHOUSE MANAGEMENT**

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  STEP 1: Create Warehouse                               │
│  "/warehouse" → View all warehouses                     │
│         ↓                                                │
│  "/warehouse-create" → Warehouse Form                   │
│         ├─ Warehouse Name                               │
│         ├─ Address                                      │
│         ├─ City (Livewire dropdown - live update)       │
│         ├─ State (Auto-selected from city)              │
│         ├─ Pincode                                      │
│         └─ Capacity                                     │
│         ↓                                                │
│  STEP 2: Save Warehouse                                 │
│  POST "/warehouse-store" → Database mein save           │
│         ↓                                                │
│  STEP 3: Manage Warehouse                               │
│  "/warehouse-show/{id}" → Warehouse details             │
│         ├─ Current stock level                          │
│         ├─ Capacity utilization %                       │
│         ├─ Recent transactions                          │
│         └─ Edit/Delete options                          │
│         ↓                                                │
│  STEP 4: View Stock in Warehouse                        │
│  By warehouse wise view                                 │
│         ├─ Product wise stock                           │
│         ├─ Location wise binning                        │
│         └─ Reserved vs Available qty                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Models Involved**:
- `Warehouse.php`
- `Stock.php` (warehouse_id relation)
- `CityState.php` (City/State master)

---

### **WORKFLOW 5: STOCK VALUATION & REPORTING**

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  STEP 1: Track Stock Movements                               │
│  InventoryTransaction records every movement                 │
│         ├─ Type: INWARD (goods received)                     │
│         ├─ Type: OUTWARD (goods dispatched)                  │
│         ├─ Type: ADJUSTMENT (stock correction)               │
│         └─ Type: SCRAP (write-off)                           │
│         ↓                                                     │
│  STEP 2: Calculate Cost (Choose Method)                      │
│                                                              │
│  ┌─ FIFO METHOD (First In First Out)                         │
│  │  ├─ Oldest purchase price use hota hai                    │
│  │  ├─ Table: fifo_transactions                              │
│  │  └─ Acha for: Perishable goods                            │
│  │                                                            │
│  ├─ LIFO METHOD (Last In First Out)                          │
│  │  ├─ Newest purchase price use hota hai                    │
│  │  ├─ Table: lifo_transactions                              │
│  │  └─ Acha for: Stackable goods                             │
│  │                                                            │
│  └─ WEIGHTED AVERAGE                                         │
│     ├─ Average cost use hota hai                             │
│     ├─ Table: average_transaction                            │
│     └─ Most accurate method                                  │
│         ↓                                                     │
│  STEP 3: Generate Aging Report                               │
│  "/reports" → Stock Aging                                    │
│         ├─ How long goods in warehouse (age)                 │
│         ├─ 0-30 days old                                     │
│         ├─ 30-60 days old                                    │
│         ├─ 60-90 days old                                    │
│         ├─ 90+ days old (Dead stock)                         │
│         ├─ Current Value per aging bracket                   │
│         └─ Generate PDF report                               │
│         ↓                                                     │
│  STEP 4: Generate Valuation Report                           │
│  "/reports" → Stock Valuation                                │
│         ├─ Total stock quantity                              │
│         ├─ Cost per unit (based on method)                   │
│         ├─ Total value = Qty × Cost                          │
│         ├─ By warehouse                                      │
│         ├─ By category                                       │
│         └─ Export to Excel/PDF                               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**Models Involved**:
- `InventoryTransaction.php` (Main transaction log)
- `FifoTransaction.php` / `FifoTransactionStack.php`
- `LifoTransaction.php` / `LifoTransactionStack.php`
- `AverageTransaction.php` / `AverageTransactionStack.php`
- `Ageing.php` (Aging calculation)

---

### **WORKFLOW 6: DISPATCH & OUTWARD**

```
┌────────────────────────────────────────────────┐
│                                                │
│  STEP 1: SO mein Pick & Pack                   │
│  Items warehouse se nikal lo                   │
│         ↓                                       │
│  STEP 2: Create Dispatch                       │
│  "/dispatch-create" → Dispatch Form            │
│         ├─ Sales Order select                  │
│         ├─ Items to dispatch                   │
│         ├─ Packing details                     │
│         └─ Freight Rate select                 │
│         ↓                                       │
│  STEP 3: Generate LR (Lorry Receipt)           │
│  PDF with all shipment details                 │
│         ├─ Items list                          │
│         ├─ Quantity & weight                   │
│         ├─ Freight charges                     │
│         ├─ Destination address                 │
│         └─ Driver details (if any)             │
│         ↓                                       │
│  STEP 4: Update Stock                          │
│  Goods removed from warehouse                  │
│         ├─ Stock decreased                     │
│         ├─ Transaction recorded                │
│         └─ Status: "OUT"                       │
│         ↓                                       │
│  STEP 5: Track Delivery                        │
│  "/dispatch-show/{id}" → Tracking              │
│         ├─ Status: In Transit                  │
│         ├─ Proof of Delivery (POD)             │
│         └─ Mark Delivered                      │
│                                                │
└────────────────────────────────────────────────┘
```

**Models Involved**:
- `Dispatch.php`
- `Outward.php`
- `FreightRate.php`

---

### **WORKFLOW 7: SETTINGS & CONFIGURATION**

```
┌─────────────────────────────────────────────────┐
│                                                 │
│  COMPANY SETTINGS                               │
│  "/company-setting" → Company info              │
│         ├─ Company name                         │
│         ├─ Address                              │
│         ├─ Tax ID (GSTIN)                       │
│         └─ Contact details                      │
│         ↓                                        │
│  EMAIL SETTINGS                                 │
│  "/email" → Email Configuration                 │
│         ├─ SMTP Server                          │
│         ├─ Port                                 │
│         ├─ From Email                           │
│         └─ Auto-send notifications              │
│         ↓                                        │
│  GST SETTINGS                                   │
│  "/gst-setting" → Tax Rates                     │
│         ├─ Add GST%                             │
│         ├─ Product wise GST                     │
│         └─ Calculate on PO/SO                   │
│         ↓                                        │
│  SHORTAGE SETTINGS                              │
│  "/shortage-setting" → Shortage Rules           │
│         ├─ Default shortage% allowed            │
│         └─ Tolerance level                      │
│                                                 │
└─────────────────────────────────────────────────┘
```

**Models Involved**:
- `CompanySetting.php`
- `EmailSetting.php`
- `GstSetting.php`

---

### **WORKFLOW 8: USER MANAGEMENT & ROLES**

```
┌───────────────────────────────────────────────┐
│                                               │
│  ROLES & PERMISSIONS (Spatie)                 │
│  "/roles" → Role Management                   │
│         ├─ Create Role (Admin, Manager, User) │
│         ├─ Assign Permissions                 │
│         └─ Delete Role                        │
│         ↓                                      │
│  USER MANAGEMENT                              │
│  "/users" → User List                         │
│         ├─ Create User                        │
│         ├─ Assign Roles                       │
│         ├─ Assign Permissions                 │
│         └─ Deactivate User                    │
│         ↓                                      │
│  PROFILE MANAGEMENT                           │
│  "/users_profile/{user_id}"                   │
│         ├─ Update profile info                │
│         └─ Change password                    │
│                                               │
└───────────────────────────────────────────────┘
```

**Models Involved**:
- `User.php`
- Spatie `Role` & `Permission`

---

## 🔑 KEY PAGES & ROUTES

| Page | Route | Function |
|------|-------|----------|
| Dashboard | `/dashboard` | Home - summary, notes, base prices |
| Buyers List | `/buyers` | View all suppliers/buyers |
| Create Buyer | `/buyers_create` | Add new supplier |
| Edit Buyer | `/buyers_edit/{id}` | Update supplier info |
| Purchase Orders | `/purchase` | View all POs |
| Create PO | `/purchase-create/{id}` | New PO |
| View PO | `/purchase-show/{id}` | PO details & receive goods |
| Sales Orders | `/sales` | View all SOs |
| Create SO | `/sales-create/{id}` | New SO |
| View SO | `/sales-show/{id}` | SO details & dispatch |
| Warehouse | `/warehouse` | Warehouse management |
| Stock View | `/stock` | Current inventory |
| Reports | `/reports` | Aging, valuations |
| Settings | `/company-setting` | Config |

---

## 📊 DATA FLOW DIAGRAM

```
┌──────────────┐
│  SUPPLIER    │
└──────┬───────┘
       │ (Purchase Order)
       ↓
┌──────────────────────┐
│  INWARD GOODS        │
│ (Receive + Store)    │
└──────┬───────────────┘
       │
       ↓
┌──────────────────────┐     ┌──────────────────┐
│  WAREHOUSE/STOCK     │────→│  STOCK VALUATION │
│ (Track Inventory)    │     │ (FIFO/LIFO/AVG)  │
└──────┬───────────────┘     └──────────────────┘
       │
       │ (Sales Order)
       ↓
┌──────────────────────┐
│  OUTWARD GOODS       │
│ (Pick + Dispatch)    │
└──────┬───────────────┘
       │
       ↓
┌──────────────────────┐
│  CUSTOMER/BUYER      │
└──────────────────────┘

PARALLEL: Reports → Aging, Valuations, Movement
```

---

## 💾 TRANSACTION TYPES

```
INWARD (Goods Received)
├─ Source: PO receive
├─ Action: Stock +
└─ Record: InventoryTransaction

OUTWARD (Goods Shipped)
├─ Source: SO dispatch
├─ Action: Stock -
└─ Record: InventoryTransaction

ADJUSTMENT (Stock Correction)
├─ Source: Manual correction
├─ Action: Stock +/- (as needed)
└─ Record: InventoryTransaction

SCRAP/WRITE-OFF (Damaged/Lost)
├─ Source: Manual
├─ Action: Stock -
└─ Record: InventoryTransaction
```

---

## 🎯 COMMON USE CASES

### **Use Case 1: Buy Goods from Supplier**
1. Add supplier in `/buyers_create`
2. Create PO in `/purchase-create/{supplier_id}`
3. Add items with quantity & rate
4. Receive goods in warehouse
5. Track stock location
6. Generate invoice

### **Use Case 2: Sell Goods to Customer**
1. Create SO in `/sales-create/{customer_id}`
2. Add items (check stock availability)
3. Pick items from warehouse
4. Generate dispatch & invoice
5. Send to customer
6. Confirm delivery

### **Use Case 3: Check Stock Value**
1. Go to `/reports`
2. Select valuation method (FIFO/LIFO/AVG)
3. Generate report
4. View by warehouse/category
5. Export to PDF/Excel

### **Use Case 4: Find Dead Stock**
1. Go to `/reports` → Aging
2. View 90+ days old items
3. Decide to: Discount or Write-off
4. Generate adjustment transaction
5. Remove from stock

---

## ⚠️ IMPORTANT BUSINESS RULES

1. **Stock Reserve**: When SO created, qty reserved (not available for other SO)
2. **Partial Receive**: PO can receive goods in multiple batches
3. **Stock FIFO**: Oldest goods should be used first (for perishables)
4. **Warehouse Limit**: Cannot exceed warehouse capacity
5. **GST Tax**: Automatic added on all transactions
6. **Shortage Tolerance**: If received qty less, mark as shortage
7. **Dead Stock**: Items >90 days should be written off

---

**Ab apko sab samjh gaya? Aur kuch doubt ho to batao!** 🚀
