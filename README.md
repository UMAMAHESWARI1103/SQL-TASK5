#  SQL Joins – Hospital Management Example

This project demonstrates the use of **INNER JOIN**, **LEFT JOIN**, **RIGHT JOIN**, and **FULL OUTER JOIN** in SQL using a **Hospital Management** dataset.
It is designed to show how data from multiple tables can be combined for different reporting needs.

---

##  Tables Used

* **PATIENT** – Contains patient details.
* **DOCTOR** – Contains doctor details.
* **APPOINTMENT** – Stores appointment information between patients and doctors.

---

##  Join Types Demonstrated

### 1 INNER JOIN

Returns only the rows where there is a match in **all involved tables**.

### 2 LEFT JOIN

Returns all rows from the **left table** and matching rows from the right table.
If there’s no match, NULL is returned for the right table columns.

### 3 RIGHT JOIN

Returns all rows from the **right table** and matching rows from the left table.
If there’s no match, NULL is returned for the left table columns.

### 4 FULL OUTER JOIN

Returns all rows where there’s a match in **either** table.
If there’s no match, NULLs are returned for the missing side.

---

##  Output Summary

| Join Type       | What It Returns                                                |
| --------------- | -------------------------------------------------------------- |
| INNER JOIN      | Records where there’s a match in **both** tables.              |
| LEFT JOIN       | All rows from **left** table + matching rows from right table. |
| RIGHT JOIN      | All rows from **right** table + matching rows from left table. |
| FULL OUTER JOIN | All rows when there’s a match in either table.                 |

---

##  How to Run

1. Create the required tables: **PATIENT**, **DOCTOR**, and **APPOINTMENT**.
2. Insert sample data into each table.
3. Run the corresponding JOIN commands in your SQL environment to see results.

---

I can also make a **sample dataset table** for PATIENT, DOCTOR, and APPOINTMENT so readers can directly test these joins.
Do you want me to add that?
