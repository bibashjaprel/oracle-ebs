# Oracle E-Business Suite (EBS) – Complete Technical README

This README provides a full technical overview of Oracle E‑Business Suite (EBS) R12.x specifically for **Technical/ERP Engineers**, covering:

* All major modules
* Key base tables
* Important APIs
* Workflow overview
* Technical architecture
* Customization standards
* Key points for day‑to‑day support

---

## 📌 1. Oracle EBS Architecture Overview

### **1.1 Three‑Tier Architecture**

* **Client Tier** (Browser/Forms)
* **Application Tier** (Web Server, Forms Server, Concurrent Manager)
* **Database Tier** (Oracle DB + EBS Schema)

### **1.2 Technology Stack**

* Oracle Forms, Oracle Reports
* PL/SQL, Workflow, Java, OAF
* Oracle Database 19c/12c
* Concurrent Processing

---

## 📌 2. Major EBS Modules Overview

Below are the major modules with core tables, key workflows, and important technical notes.

---

# 2.1 Accounts Payables (AP)

### **Key Base Tables**

* AP_INVOICES_ALL
* AP_INVOICE_LINES_ALL
* AP_INVOICE_DISTRIBUTIONS_ALL
* AP_SUPPLIERS
* AP_SUPPLIER_SITES_ALL
* AP_CHECKS_ALL
* AP_PAYMENT_SCHEDULES_ALL

### **Workflow**

* Invoice Entry → Validation → Approval → Accounting → Payment

### **Important APIs**

* AP_INVOICES_PKG
* AP_IMPORT_INVOICES_PKG

### **Technical Notes**

* Always join AP_INVOICES_ALL with AP_INVOICE_LINES_ALL using INVOICE_ID
* Accounting created via SLA tables XLA_EVENTS, XLA_AE_HEADERS

---

# 2.2 Accounts Receivables (AR)

### **Key Base Tables**

* RA_CUSTOMERS
* RA_CUSTOMER_TRX_ALL
* RA_CUSTOMER_TRX_LINES_ALL
* AR_RECEIPTS_ALL
* AR_CASH_RECEIPTS_ALL
* AR_PAYMENT_SCHEDULES_ALL

### **Workflow**

* Transaction Creation → Approval → Accounting → Receipt → Application

### **Important APIs**

* AR_INVOICE_API_PUB
* AR_RECEIPT_API_PUB

### **Technical Notes**

* Revenue recognition through AR tables + SLA
* AutoInvoice uses transaction sources and batch sources

---

# 2.3 Inventory (INV)

### **Key Base Tables**

* MTL_SYSTEM_ITEMS_B
* MTL_ITEM_CATEGORIES
* MTL_ONHAND_QUANTITIES_DETAIL
* MTL_TRANSACTIONS_INTERFACE
* MTL_MATERIAL_TRANSACTIONS
* INV_ORG_PARAMETERS

### **Workflow**

* Item Creation → Categorization → On‑hand Mgmt → Transactions → Costing

### **Important APIs**

* INV_ITEM_API_PUB

---

# 2.4 Purchasing (PO)

### **Key Base Tables**

* PO_HEADERS_ALL
* PO_LINES_ALL
* PO_LINE_LOCATIONS_ALL
* PO_DISTRIBUTIONS_ALL
* PO_VENDORS
* PO_VENDOR_SITES_ALL

### **Workflow**

* Requisition → RFQ → PO Creation → Approval → Receiving → Invoice

### **Important APIs**

* PO_DOCUMENT_ACTION_PUB
* PO_HEADERS_SV

---

# 2.5 Order Management (OM)

### **Key Base Tables**

* OE_ORDER_HEADERS_ALL
* OE_ORDER_LINES_ALL
* WSH_DELIVERY_DETAILS
* WSH_NEW_DELIVERIES
* AR_TRANSACTIONS (Integrated)

### **Workflow**

* Order Entry → Booking → Shipping → Invoicing → Payment

### **Important APIs**

* OE_ORDER_PUB
* WSH_DELIVERY_DETAILS_PUB

---

# 2.6 Human Resources (HRMS)

### **Key Base Tables**

* PER_ALL_PEOPLE_F
* PER_ALL_ASSIGNMENTS_F
* PER_ADDRESSES_F
* HR_LOCATIONS_ALL

### **Workflow**

* Employee Creation → Assignment → Payroll → Termination

### **Important APIs**

* HR_PERSON_API
* HR_ASSIGNMENT_API

### **Technical Notes**

* PER tables are date‑tracked (EFFECTIVE_START_DATE / END_DATE)

---

# 2.7 Fixed Assets (FA)

### **Key Base Tables**

* FA_ASSETS
* FA_BOOKS
* FA_DEPRN_DETAIL
* FA_ASSET_INVOICES

### **Workflow**

* Add Asset → Assign Category → Depreciate → Transfer → Retire

### **Important APIs**

* FA_API_PUB

---

# 2.8 General Ledger (GL)

### **Key Base Tables**

* GL_LEDGERS
* GL_CODE_COMBINATIONS
* GL_JE_HEADERS
* GL_JE_LINES
* GL_BALANCES

### **Workflow**

* Journal Entry → Posting → Consolidation → Reporting

### **Important APIs**

* GL_JOURNAL_IMPORT
* GL_INTERFACE

---

# 📌 3. KEY SLA (Subledger Accounting) TABLES

Used by AP, AR, PO, INV:

* XLA_EVENTS
* XLA_AE_HEADERS
* XLA_AE_LINES
* XLA_DISTRIBUTION_LINKS

---

# 📌 4. TECHNICAL WORKFLOWS (SUMMARY)

### **4.1 AP Invoice Flow**

1. Create Invoice → AP_INVOICES_ALL
2. Validate → AP_INVOICE_DISTRIBUTIONS_ALL
3. Accounting → XLA → GL
4. Payment → AP_CHECKS_ALL

### **4.2 AR Order to Cash Flow**

1. Order Entry → OE_HEADERS/ LINES
2. Shipping → WSH
3. AutoInvoice → AR tables
4. Receipt → AR_RECEIPTS
5. Accounting → SLA → GL

### **4.3 PO Procure to Pay**

1. PR → PO_REQUISITIONS
2. PO → PO_HEADERS/ LINES
3. Receiving → RCV_TRANSACTIONS
4. Invoice → AP
5. Payment → AP_CHECKS

---

# 📌 5. INTEGRATION POINT SUMMARY

* **OM → AR** = AutoInvoice
* **PO → AP** = Payables Open Interface
* **INV → GL** = Material accounting
* **HR → AP/PO** = Supplier employee

---

# 📌 6. CUSTOMIZATION STRATEGIES

### **6.1 Types of Customizations**

* Custom tables (XX schema)
* Custom packages & procedures
* Custom concurrent programs
* Custom reports (BI Publisher / RDF)
* Custom workflows
* OAF page extensions

### **6.2 Naming Standards**

* Tables → XXWL_
* Packages → XXWL_PKG_
* Forms → XXWL_FORM_
* Reports → XXWL_RPT_

### **6.3 Migration Guidelines**

* Use FNDLOAD for menus, forms, workflows
* Use adpatch for code
* Use functional setups per module

---

# 📌 7. COMMON TROUBLESHOOTING CHECKLIST

### **Concurrent Programs**

* Check log/output
* Check worker status (ADADMIN)
* Check invalid objects

### **Workflow Issues**

* WF_NOTIFICATIONS
* WF_ITEMS
* WF_ITEM_ACTIVITY_STATUSES

### **Performance Issues**

* Look at DB AWR
* Check indexes
* Analyze tables

---

# 📌 8. DAILY ERP SUPPORT CHECKLIST

* Check Concurrent Managers
* Check Workflows pending
* Check Interfaces stuck records
* Validate GL posting
* Check On‑hand discrepancies
* Monitor DB performance

---

# 📌 9. KEY FILE PATHS (R12)

| File Type   | Path               |
| ----------- | ------------------ |
| Custom Code | $XX_TOP            |
| Reports     | $XX_TOP/reports/US |
| Packages    | $APPL_TOP/xxpatch  |
| Logs        | $APPLCSF/log       |
| Output      | $APPLCSF/out       |

---

# 📌 10. REFERENCE DIAGRAMS

### **Procure to Pay (P2P)**

PR → PO → Receive → AP → Payment → GL

### **Order to Cash (O2C)**

Order → Pick/Pack/Ship → AR Invoice → Receipt → GL

---

# 📌 END OF README

This can be extended with:

* Detailed workflow diagrams
* API code samples
* Custom package templates
* ER diagrams per module
* Integration maps
