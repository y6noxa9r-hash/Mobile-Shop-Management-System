# Mobile Shop Management System — Data Flow Diagram (DFD)

## 1. Introduction
This document presents the DFDs for the Mobile Shop Management System, showing how product, inventory, sales, purchasing, and reporting information enters the system, is processed, stored, and delivered.

## 2. External Entities
| External Entity | Role in the System |
|---|---|
| Customer | Provides product inquiries and order details; submits payment details; receives sale confirmation and receipts. |
| Sales Staff | Enters sales and product inquiries; receives availability, sale results, and receipts. |
| Supplier | Provides supplier details, product delivery information, and invoices; receives purchase orders. |
| Shop Manager | Updates product information and purchase requirements; receives sales, stock, and purchase reports. |

## 3. Data Stores
| Reference | Data Store |
|---|---|
| D1 | Product File — product names, categories, models, prices, and reorder levels. |
| D2 | Sales File — sale number, sold items, quantities, totals, payment details, and sale date. |
| D3 | Supplier & Purchase File — supplier information, purchase orders, invoices, and delivery records. |
| D4 | Inventory Transactions — stock received, stock reduced, and inventory movement records. |

## 4. DFD Notation
- **External Entity:** A person or organization outside the system that sends or receives data.
- **Process:** An activity that transforms incoming data into useful output. Each process is numbered.
- **Data Store:** A place where data is retained for later use.
- **Data Flow:** An arrow showing the direction in which data moves; each arrow is labelled with the data transferred.

## 5. Context Level DFD
The Context Diagram represents the entire system as process 0. External entities are Customer, Supplier, Sales Staff, and Shop Manager. No data stores are shown at this level.

## 6. Diagram 0
Diagram 0 expands process 0 into four processes:
1. Manage Products & Inventory
2. Process Sales
3. Manage Purchases & Suppliers
4. Generate Reports

Data stores: D1 Product File, D2 Sales File, D3 Supplier & Purchase File, D4 Inventory Transactions.

## 7. Child Diagram — Process 1: Manage Products & Inventory
1.1 Receive Product Details; 1.2 Validate Product Data; 1.3 Create / Update Product; 1.4 Check Stock Availability.

## 8. Child Diagram — Process 2: Process Sales
2.1 Receive Sale Details; 2.2 Check Product & Stock; 2.3 Calculate Total & Payment; 2.4 Record Sale & Update Stock; 2.5 Issue Receipt.

## 9. Child Diagram — Process 3: Manage Purchases & Suppliers
3.1 Receive Purchase Request; 3.2 Prepare Purchase Order; 3.3 Record Supplier Delivery; 3.4 Update Purchase & Stock Records.

## 10. DFD Consistency Notes
- The Context Diagram contains one process (0) and no data stores.
- Diagram 0 decomposes process 0 into four numbered processes.
- Child diagrams use the parent process number followed by a decimal number.
- Data stores connect to processes, not directly to external entities.
- Data flows are labelled with names of data.
- Child diagrams preserve the major inputs and outputs of their parent processes (balancing).
