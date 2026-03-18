# POS - Point of Sale System

A Java Swing desktop application for managing a convenience store's point-of-sale operations including sales processing, cashier management, inventory tracking, and reporting.

## Prerequisites

- **Java JDK 8+** (tested with Java 17)

The project includes the `LGoodDatePicker-11.2.1.jar` library for date picker UI components.

## Project Structure

```
POS/
├── src/
│   ├── POSDM/                  # Data Management
│   │   └── DataManagement.java     # Loads store data from CSV
│   ├── POSPD/                  # Problem Domain (Model)
│   │   ├── Store.java              # Central store with cashiers, registers, items
│   │   ├── Cashier.java            # Employee who operates a register
│   │   ├── Person.java             # Personal information for a cashier
│   │   ├── Register.java           # Cash register
│   │   ├── CashDrawer.java         # Cash drawer within a register
│   │   ├── Session.java            # Cashier work session on a register
│   │   ├── Sale.java               # A customer transaction
│   │   ├── SaleLineItem.java       # Individual item in a sale
│   │   ├── Item.java               # Product sold by the store
│   │   ├── UPC.java                # Universal Product Code for an item
│   │   ├── Price.java              # Regular price for an item
│   │   ├── PromoPrice.java         # Promotional price with an end date
│   │   ├── TaxCategory.java        # Tax classification (e.g. Food, Beverage)
│   │   ├── TaxRate.java            # Tax rate effective from a given date
│   │   ├── Payment.java            # Abstract base payment
│   │   ├── AuthorizedPayment.java  # Abstract authorized payment
│   │   ├── Cash.java               # Cash payment
│   │   ├── Credit.java             # Credit card payment
│   │   └── Check.java              # Check payment
│   ├── POSUI/                  # User Interface (Swing)
│   │   ├── Start.java              # Main entry point
│   │   ├── POSFrame.java           # Main window with menu bar
│   │   ├── POSHome.java            # Home screen
│   │   ├── POSLogin.java           # Cashier login
│   │   ├── POSSale.java            # Sale processing screen
│   │   ├── POSPayment.java         # Payment entry screen
│   │   ├── POSEndSessionPanel.java # End-of-session summary
│   │   ├── CashPanel.java          # Cash payment entry
│   │   ├── CreditPanel.java        # Credit card payment entry
│   │   ├── CheckPanel.java         # Check payment entry
│   │   ├── StoreEditPanel.java     # Edit store details
│   │   ├── CashierListPanel.java   # List/manage cashiers
│   │   ├── CashierEditPanel.java   # Add/edit a cashier
│   │   ├── RegisterListPanel.java  # List/manage registers
│   │   ├── RegisterEditPanel.java  # Add/edit a register
│   │   ├── ItemListPanel.java      # List/manage items
│   │   ├── ItemEditPanel.java      # Add/edit an item
│   │   ├── UpcEditPanel.java       # Add/edit a UPC
│   │   ├── PriceEditPanel.java     # Add/edit a price
│   │   ├── TaxCategoryListPanel.java   # List/manage tax categories
│   │   ├── TaxCategoryEditPanel.java   # Add/edit a tax category
│   │   ├── TaxRateEditPanel.java       # Add/edit a tax rate
│   │   ├── CashierReport.java      # Cashier sales report by date
│   │   ├── DailySalesReport.java   # Daily sales summary report
│   │   └── ItemReport.java         # Item sales report
│   └── POSTests/               # Acceptance Tests
│       ├── AC1_Test.java           # Store, items, UPCs, prices
│       ├── AC2_Test.java           # Cashiers, persons
│       ├── AC3_Test.java           # Registers, cash drawers
│       ├── AC4_Test.java           # Sessions, sales, payments
│       └── AC5_Test.java           # CSV data loading
├── StoreData_v2024FA.csv       # Sample store data
├── LGoodDatePicker-11.2.1.jar  # Date picker library
├── .classpath                  # Eclipse classpath config
├── .project                    # Eclipse project config
└── bin/                        # Compiled output
```

## Building and Running

### From the command line

Compile:

```bash
javac -cp "LGoodDatePicker-11.2.1.jar" -d bin -sourcepath src src/POSUI/Start.java
```

Copy data files into the classpath:

```bash
# Windows
copy StoreData_v2024FA.csv bin\lib\StoreData_v2024FA.csv

# Linux/macOS
cp StoreData_v2024FA.csv bin/lib/StoreData_v2024FA.csv
```

Run:

```bash
java -cp "bin;LGoodDatePicker-11.2.1.jar" POSUI.Start
```

On Linux/macOS, use `:` instead of `;` as the classpath separator:

```bash
java -cp "bin:LGoodDatePicker-11.2.1.jar" POSUI.Start
```

### From Eclipse

1. Import the project: **File > Import > Existing Projects into Workspace**
2. Ensure `LGoodDatePicker-11.2.1.jar` is in the project root
3. Run `POSUI.Start` as a Java Application

## Usage

### Menu Structure

- **Maintain** -- manage store data
  - **Store** -- edit the store name
  - **TaxCategories** -- manage tax categories and their rates
  - **Registers** -- add/edit/remove registers
  - **Cashiers** -- add/edit/remove cashiers
  - **Items** -- manage items, UPCs, and prices (regular and promotional)
- **POS** -- point of sale operations
  - **Login** -- select a register and cashier, enter password and starting cash
- **Reports** -- generate reports by date
  - **Cashier Report** -- sales totals per cashier
  - **Item Report** -- quantities sold per item
  - **Daily Sales Report** -- daily totals broken down by payment type

### Processing a Sale

1. Go to **POS > Login**, select a register and cashier, enter the starting cash amount and password, then click **Login**
2. On the Sale screen, scan or type a UPC into the Item field and press Enter
3. Adjust quantity if needed before scanning
4. Click **Payments** to enter one or more payments (Cash, Check, or Credit)
5. Once the total tendered meets or exceeds the sale total, click **Complete Payment** to return to the sale screen
6. Click **Complete Sale** to finalize and start a new sale
7. Click **End Session** when done to see the session summary

## Data Format

The application loads initial data from `StoreData_v2024FA.csv`. Each line is a comma-separated record with the record type in the first field:

| Record Type   | Format |
|---------------|--------|
| Store         | `Store,<name>` |
| TaxCategory   | `TaxCategory,<category>,<rate>,<effectiveDate>` |
| Cashier       | `Cashier,<id>,<name>,<ssn>,<address>,<city>,<state>,<zip>,<phone>,<password>` |
| Item          | `Item,<number>,<upc>,<description>,<taxCategory>,<price>,<effectiveDate>[,<promoPrice>,<promoStart>,<promoEnd>]` |
| Register      | `Register,<number>` |
| Session       | `Session,<cashierNumber>,<registerNumber>` |
| Sale          | `Sale,<taxFree Y/N>` |
| SaleLineItem  | `SaleLineItem,<itemNumber>,<quantity>` |
| Payment(Cash) | `Payment,Cash,<amount>,<amtTendered>` |
| Payment(Credit) | `Payment,Credit,<amount>,<amtTendered>,<cardType>,<acctNumber>,<expireDate>` |
| Payment(Check) | `Payment,Check,<amount>,<amtTendered>,<routingNumber>,<accountNumber>,<checkNumber>` |

Dates use `M/d/yy` format (e.g. `1/1/24`) except for credit card expiration dates which use `M/d/yyyy` (e.g. `10/1/2025`).
