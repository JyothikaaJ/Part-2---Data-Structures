# 🍽️ Restaurant Order Management System

## 📌 Description
This project is a simple Restaurant Order Management System built using Python.  
It uses core data structures like **lists, dictionaries, and nested dictionaries** to manage menu items, customer orders, inventory, and sales data.

The program simulates real-world restaurant operations such as displaying a menu, placing orders, calculating bills, tracking inventory, and analyzing sales.

---

## 🚀 Features

### 🔹 Menu Management
- Displays menu grouped by category (Starters, Mains, Desserts)
- Shows price and availability of each item
- Finds:
  - Total number of items
  - Available items
  - Most expensive item
  - Items under ₹150

### 🔹 Cart Operations
- Add items to cart
- Update quantity if item already exists
- Remove items from cart
- Prevent adding unavailable or invalid items

### 🔹 Billing System
- Calculates subtotal
- Adds 5% GST
- Displays final payable amount

### 🔹 Inventory Management
- Uses **deep copy** to create backup
- Updates stock after order
- Displays reorder alerts when stock is low

### 🔹 Sales Analysis
- Calculates revenue per day
- Finds best-performing day
- Identifies most ordered item
- Displays all orders using enumeration

---

## 🧠 Concepts Used
- Lists and list operations
- Dictionaries and nested dictionaries
- Loops and conditional statements
- Functions
- `copy.deepcopy()` for safe data handling
- `max()`, `sum()`, `enumerate()`

---
