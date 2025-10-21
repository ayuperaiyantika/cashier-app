# 🧾 Cashier App Sederhana | Simple Cashier Application

---

## 🎯 Background Project | Latar Belakang Proyek

**🇬🇧 English:**
Andi is the owner of a large supermarket in one of Indonesia's cities. He plans to improve his business process by creating a self-service cashier system in his supermarket. This system allows customers to directly input purchased items, quantities, prices, and other features. With this cashier system, customers can easily add products to their shopping list, make changes, and perform other transaction-related activities independently.

**🇮🇩 Bahasa Indonesia:**
Andi merupakan pemilik supermarket besar di salah satu kota di Indonesia. Ia berencana melakukan perbaikan proses bisnis dengan membuat sistem kasir *self-service* di supermarket miliknya. Sistem ini memungkinkan pelanggan untuk langsung memasukkan item yang dibeli, jumlah item, dan harga barang serta fitur lainnya. Dengan adanya sistem kasir ini, pelanggan dapat dengan mudah menambahkan produk dalam daftar belanja, melakukan perubahan, dan aktivitas transaksi lainnya secara mandiri.

---

## 🎯 Objective & Requirements | Tujuan & Kebutuhan

### 🧭 Objective | Tujuan

**🇬🇧 English:**
To develop a self-service cashier system for Andi’s supermarket that helps customers independently perform shopping transactions using the provided application.

**🇮🇩 Bahasa Indonesia:**
Membuat sistem kasir berbasis *self-service* untuk supermarket Andi agar memudahkan pelanggan melakukan transaksi belanja secara mandiri melalui aplikasi yang disediakan.

---

### ⚙️ Requirements | Kebutuhan Sistem

**🇬🇧 Features Included:**

1. Create Order
2. Delete Order
3. Update Order Name
4. Update Order Quantity
5. Update Order Price
6. Check Order List
7. Reset Transaction
8. Calculate Total Payment

**🇮🇩 Fitur yang Tersedia:**

1. Membuat pesanan
2. Menghapus pesanan
3. Mengubah nama pesanan
4. Mengubah jumlah pesanan
5. Mengubah harga pesanan
6. Melihat daftar pesanan
7. Mereset transaksi
8. Menghitung total pembayaran

---

## 💻 Code Explanation | Penjelasan Kode Program

| Method / Class            | Description (English)                                           | Penjelasan (Indonesia)                                                   |
| ------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `Transaction`             | Class that stores all methods to run transaction processes.     | Class untuk menyimpan seluruh method dalam menjalankan proses transaksi. |
| `add_item()`              | Adds a new item name, quantity, and price to the shopping list. | Menambahkan nama item, jumlah, dan harga ke dalam daftar belanja.        |
| `remove_item()`           | Removes a specific item from the shopping list.                 | Menghapus item tertentu dari daftar belanja.                             |
| `update_item_name()`      | Updates or changes the name of an existing item.                | Mengubah nama item yang telah dimasukkan.                                |
| `update_item_qty()`       | Updates the quantity of an existing item.                       | Mengubah jumlah item yang telah dimasukkan.                              |
| `update_item_price()`     | Updates the price of an existing item.                          | Mengubah harga item yang telah dimasukkan.                               |
| `reset_transaction()`     | Clears all items in the shopping list.                          | Mengosongkan seluruh daftar belanja.                                     |
| `list_item()`             | Displays the list of all items.                                 | Menampilkan daftar item yang ada.                                        |
| `check_order()`           | Displays the list of orders.                                    | Menampilkan daftar pesanan.                                              |
| `total_price_calculate()` | Calculates the total amount from all ordered items.             | Menghitung total harga seluruh item yang dipesan.                        |
| `total_price()`           | Displays the final total purchase.                              | Menampilkan total akhir pembelian.                                       |

---

## 🔄 Program Flow | Alur Program

**🇬🇧 English:**

1. Customer enters the system and creates an order.
2. Select **“1. Add Order”** to input item names, quantities, and prices.
3. If data is entered incorrectly, the customer can:

   * Choose **“2. Update Order Name”** to rename an item.
   * Choose **“3. Update Order Quantity”** to change item quantity.
   * Choose **“4. Update Order Price”** to change item price.
4. To delete an item, select **“5. Delete Order”**.
5. To view the shopping list, select **“6. Check Order”**.
6. To reset and clear all orders, select **“7. Reset Order”**.
7. To calculate the total, select **“8. Total Order Price”**.
8. To exit the app, choose **“9. Exit Application”**.

**🇮🇩 Bahasa Indonesia:**

1. Customer masuk ke sistem dan membuat pesanan.
2. Pilih **“1. Tambah Pesanan”** untuk memasukkan nama item, jumlah, dan harga.
3. Jika terjadi kesalahan input, Customer dapat:

   * Memilih **“2. Update Nama Pesanan”** untuk mengganti nama item.
   * Memilih **“3. Update Jumlah Pesanan”** untuk mengganti jumlah item.
   * Memilih **“4. Update Harga Pesanan”** untuk mengganti harga item.
4. Untuk menghapus item, pilih **“5. Hapus Pesanan”**.
5. Untuk melihat daftar belanja, pilih **“6. Periksa Pesanan”**.
6. Untuk mengosongkan semua pesanan, pilih **“7. Reset Pesanan”**.
7. Untuk menghitung total harga, pilih **“8. Total Harga Pesanan”**.
8. Untuk keluar aplikasi, pilih **“9. Keluar Aplikasi”**.

---

## 🧪 Test Cases | Pengujian

### 🧩 Test Case 1

**🇬🇧 Add 2 new items using `add_item()` method:**

* Item: Fried Chicken, Qty: 2, Price: 20000
* Item: Toothpaste, Qty: 3, Price: 15000

**🇮🇩 Customer menambahkan 2 item baru menggunakan method `add_item()`:**

* Item: Ayam Goreng, Jumlah: 2, Harga: 20000
* Item: Pasta Gigi, Jumlah: 3, Harga: 15000

![image](https://github.com/agungbesti/cashier-app/assets/35904444/13cb7cba-1642-4444-bad9-5016060e9b07)

---

### 🧩 Test Case 2

**🇬🇧 Delete an item using `delete_item()`:**
Customer deletes “Toothpaste” from the list.

**🇮🇩 Menghapus item dengan method `delete_item()`:**
Customer menghapus item “Pasta Gigi” dari daftar pesanan.

![image](https://github.com/agungbesti/cashier-app/assets/35904444/afb92681-2072-4621-8c10-36088f2a5a8b)

---

### 🧩 Test Case 3

**🇬🇧 Reset all transactions using `reset_transaction()`.**
**🇮🇩 Menghapus semua item menggunakan `reset_transaction()`.**

![image](https://github.com/agungbesti/cashier-app/assets/35904444/bebba733-5401-482e-bd95-a137b7a7f51d)

---

### 🧩 Test Case 4

**🇬🇧 Calculate total payment using `total_payment()`.**
**🇮🇩 Menghitung total belanja menggunakan `total_payment()`.**

![image](https://github.com/agungbesti/cashier-app/assets/35904444/3ef4b930-6eb4-41d4-a6f0-4b589d924bf2)

---

## 🧠 Conclusion | Kesimpulan

**🇬🇧 English:**
This Python project manages transaction processes in a supermarket using a `Transaction` class with methods such as `add_item()`, `update_item_name()`, `update_item_qty()`, `update_item_price()`, `delete_item()`, `reset_transaction()`, `check_order()`, and `total_payment()`. These methods handle item management, updates, order display, and total calculation.

**🇮🇩 Bahasa Indonesia:**
Project Python ini mengelola proses transaksi pembelian di supermarket menggunakan class `Transaction` dengan method seperti `add_item()`, `update_item_name()`, `update_item_qty()`, `update_item_price()`, `delete_item()`, `reset_transaction()`, `check_order()`, dan `total_payment()`. Method-method ini digunakan untuk menambah, memperbarui, menampilkan daftar, serta menghitung total pembayaran transaksi.

---
