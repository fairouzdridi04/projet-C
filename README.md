# 🏢 Salle Reservation System in C

A **C-based reservation management system** for rooms (`salles`). This program allows administrators and users to **manage reservations, cancellations, and view statistics**. It handles **room capacities, overlapping reservations, waiting lists, billing, and usage statistics**.

---

## 📌 Features

* **Admin Mode**

  * Create and manage rooms (`salles`)
  * View reservation statistics
  * Display waiting list and cancellation history
  * Save and load reservations to/from a file

* **User Mode**

  * Make reservations for available rooms
  * Cancel existing reservations
  * Automatic handling of **waiting list** for full rooms
  * Generates **invoice files** for confirmed reservations

* **Reservation Validation**

  * Checks room capacity
  * Avoids overlapping time slots
  * Validates dates and time formats
  * Ensures valid phone numbers

* **Billing**

  * Calculates total cost based on:

    * Hourly rate of the room
    * Duration of reservation
    * Equipment level (standard/premium)
  * Generates text-based invoices

* **Statistics**

  * Total revenue
  * Revenue and number of reservations per room
  * Most popular rooms
  * Reservations per month

---

## 🧰 Technologies Used

* **Language:** C
* **Libraries:**

  * `stdio.h` (input/output)
  * `stdlib.h` (dynamic memory management)
  * `stdbool.h` (boolean type)
  * `string.h` (string manipulation)

---

## 📋 How to Run

1. Clone the repository:

```bash
git clone https://github.com/fairouzxdridi04/Projet-C.git
```

2. Compile the program:

```bash
gcc -o reservation reservation.c
```

3. Run the program:

```bash
./reservation
```

---

## 📝 Usage

### Admin Mode

* First, create the rooms (`salles`) with their ID, name, capacity, and hourly rate.
* View statistics or lists of reservations.
* Save or load reservations to/from a file.

### User Mode

* Enter client information, number of guests, and preferred time slot.
* The system automatically confirms or puts the reservation in a **waiting list**.
* Cancel reservations if needed.
* An invoice is automatically generated for confirmed bookings.

---

## 🔒 Data Validation

* **Time format:** `HH:MM` (24-hour format)
* **Phone numbers:** 8-digit numbers
* **Capacity:** Reservation cannot exceed room capacity
* **Overlap checking:** No double bookings for the same room and time

---

## 💾 Files Generated

* **Invoice files:** `facture_<client_id>.txt` for each confirmed reservation
* **Reservation file:** `reservations.txt` stores all saved reservations

---

## 📈 Statistics

* Total revenue for all rooms
* Revenue per room and number of reservations
* Monthly reservation counts
* Most popular rooms by revenue

---

## 👤 Author

**Fairouz Dridi**

**Khouloud Boudhiba**

**Ranim Grassi**

Computer Science / Engineering Students




---

If you want, I can also make a **shorter, GitHub “About” version** for the repo that’s just a few lines and looks really professional.

Do you want me to do that?
