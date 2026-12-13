# Stalk Inventory Management System

Stalk is a desktop inventory management application built with **Python**, **Tkinter**, and **SQLite**. It is designed for wholesalers and distributors to manage inventory, shipments, invoices, customer accounts, and business reporting from a single application.

---

## Features

### Inventory Management

* Track inventory with SKU, weight, pricing, and stock levels.
* Support for both **box** and **individual unit** inventory.
* Automatic inventory valuation.
* Intelligent **Days on Hand (DOH)** inventory monitoring.
* Temporary product surcharges for tariffs, freight, or demurrage costs.

### Shipment Management

* Multi-line shipment entry.
* Receive inventory as boxes or individual units.
* Automatic inventory updates.
* Shipment history tracking.

### Shipment Planner

* Generates a suggested order list from **Days on Hand**: every item below the target (default 60 days, matching a 2–3 month lead time) is listed with the full boxes needed to reach it.
* Add or remove items and change box counts (double-click a row to edit). Orders are always in full boxes.
* Save the list as a **Pending** shipment order. Pending orders can be reopened and edited (items not delivered, extras added) and do not change stock.
* When the shipment arrives, **Received → Send to Add Shipment** loads the order into Add Shipment for a final check; saving it there adds the stock and marks the order **Received**. Orders can also be cancelled.
* Export an order to Excel (`.xlsx`) for the supplier: item name, SKU, size/weight, units per box, boxes and total units only. No prices, stock levels or sales figures.

### Invoice Management

* Create professional printable invoices.
* Multi-line invoice support.
* Automatic inventory deduction.
* Customer-specific pricing.
* Discounts, customer credits, and invoice notes.
* Box and unit sales.

### Customer Management

* Customer database with autocomplete.
* Store contact information.
* Customer account credits.
* Customer-specific product pricing.
* Purchase history.

### Transactions

* Automatic transaction records for every invoice.
* Open, Closed, and Void statuses.
* Payment method tracking:

  * Cash
  * Check
  * Zelle
  * Credit
  * Other

### Refund Management

* Refund inventory back into stock.
* Issue refunds as:

  * Store Credit
  * Cash
  * Original Payment Method
* Maintain complete refund history.

### Reporting

* Monthly business statements.
* Yearly summaries.
* CSV export for inventory, customers, and transactions.

### Application Updates

* Built-in version tracking.
* Manual **Check for Updates**.
* Background update notifications.
* One-click **Install Update**: downloads the new version from GitHub, backs up the database, and restarts Stalk.

---

## Technology Stack

* Python 3
* Tkinter
* SQLite
* PyInstaller
* openpyxl (Excel export)
* Git & GitHub

---

## Installation

Download the latest build from the [Releases page](https://github.com/LimEddie19/InventoryManagementApp/releases/latest).

### Windows

1. Download `Stalk.exe`.
2. Put it in its own folder that you can edit, for example `Documents\Stalk`. Avoid `Program Files`, because Stalk saves its database, invoices and statements next to the program.
3. Double-click `Stalk.exe` to start it.

### Linux / Chromebook

Download `Stalk-linux` into its own folder, then run:

```
chmod +x Stalk-linux
./Stalk-linux
```

### Updating

Stalk checks GitHub for a new version when it starts (and from **Help > Check for Updates**). When one is available, click **Install Update**. Stalk downloads it, saves a backup of `inventory.db` (`inventory.db.before_update_<version>_<date>.bak`), closes, and reopens on the new version. Your data stays in the same folder.

When running from the `.py` source file instead of the built program, the update button opens the GitHub release page instead.

---

## Building from Source

Install dependencies and build using PyInstaller:

```
pip install pyinstaller openpyxl
```

```
pyinstaller --onefile --windowed --name Stalk Stalk.py
```

The executable will be created in the `dist/` directory.

---

## Publishing a New Version

GitHub builds and publishes the program automatically (`.github/workflows/build-release.yml`):

1. Change `APP_VERSION` in the `Stalk*.py` file, for example to `"1.5.0"`.
2. Change `"version"` in `version.json` to the same number and update `"notes"`.
3. Commit and push to `main`.

A few minutes later, release `v1.5.0` appears with `Stalk.exe` and `Stalk-linux` attached, and users' copies of Stalk offer the update. The build stops with an error if the two version numbers do not match. Progress is shown in the repository's **Actions** tab.

Keep exactly one `Stalk*.py` file in the repository; the build uses it.

---

## Versioning

Stalk follows **Semantic Versioning**.

* **Major** – Breaking changes
* **Minor** – New features
* **Patch** – Bug fixes

Current Release: see `version.json`

---

## License

This project is intended for internal business use unless otherwise specified.
