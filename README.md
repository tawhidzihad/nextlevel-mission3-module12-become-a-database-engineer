# Mission 3 — Module 12: Normalization, Anomalies, and Getting Started with PostgreSQL

> Hand-written class & study notes compiled into Markdown (বাংলা + English mix).

---

## 📑 Table of Contents

- [1. Anomalies (অসঙ্গতি) & Types](#1-anomalies-অসঙ্গতি--types)
  - [Normalization দিয়ে Anomalies-এর সমাধান](#normalization-দিয়ে-anomalies-এর-সমাধান)
- [2. Normalization & Functional Dependency](#2-normalization--functional-dependency)
  - [Functional Dependency (FD)](#functional-dependency-fd)
- [3. Normal Forms (`0NF`, `1NF`, `2NF`, `3NF`)](#3-normal-forms-0nf-1nf-2nf-3nf)
  - [1NF (First Normal Form) Rules](#1nf-first-normal-form-rules)
  - [2NF (Second Normal Form) Rules](#2nf-second-normal-form-rules)
  - [Lossy vs Lossless Decomposition](#lossy-vs-lossless-decomposition)
  - [3NF (Third Normal Form) Rules](#3nf-third-normal-form-rules)
- [4. Database Design Core Requirements & Junction Table](#4-database-design-core-requirements--junction-table)
- [5. Getting Started with PostgreSQL](#5-getting-started-with-postgresql)
- [6. Basic `psql` Commands](#6-basic-psql-commands)

---

## 1. Anomalies (অসঙ্গতি) & Types

**Anomalies** বা **Anomaly** মানে হলো **অসঙ্গতি**!
Database-এর মধ্যে `Insert`, `Update`, বা `Delete` করতে গিয়ে যদি কোনো unexpected issue চলে আসে, সেটাকেই **Anomalies** বলা হয় — আর এটাই আমরা Database-এ রাখতে চাই না।

### Three Types of Anomaly

1. **Update Anomaly**
2. **Delete Anomaly**
3. **Insert Anomaly**

---

#### ① Update Anomaly
**Data duplication** একটা Anomaly। **Update Anomaly** হলো ছোট একটি information update করার জন্য অনেকগুলো Row-তে update করা। এবং কোনো জায়গায় ভুল হলে **Inconsistency** চলে আসবে।

#### ② Delete Anomaly
**Delete Anomaly** হলো একটা Data delete করতে গিয়ে তার সাথে অন্য Data-ও বিনা কারণে delete হয়ে যাওয়াই হলো **Delete Anomaly**।

#### ③ Insert Anomaly
**Insert Anomaly** হলো কোনো data insert-এর সময় যদি ভুল data insert হয়, তাহলে সেটা **Inconsistency** হবে। এবং যদি insert-এর সময় সব কটা Field fill up না হয়, তাহলে ফাঁকা জায়গা তৈরি হবে এবং `NULL` হবে বা জায়গা **waste** হবে — এটাকেই বলা হয় **Insert Anomaly**।

---

### Normalization দিয়ে Anomalies-এর সমাধান

এখন এটার সমাধান হলো, যেই field গুলো পরে নেওয়া যাবে বা বারবার repeat হচ্ছে, সেই field গুলো নিয়ে একটা নতুন Table create করে Relation তৈরি করতে পারি — এবং এটাকেই বলে **Normalization**!

#### `User` Table

| ID | name | b |
| :---: | :---: | :---: |
| 1 | A | 1 |
| 2 | B | 3 |
| 3 | C | 1 |

#### `Branch` Table

| ID | branch | Address |
| :---: | :---: | :---: |
| 1 | Dhaka | Mirpur |
| 2 | Comilla | Durgapur |
| 3 | Barisal | --- |

> 🔗 **Relation:** `User.b` (Foreign Key) ──▶ `Branch.ID` (Primary Key)  
> যেমন: `User` টেবিলের `ID = 1 (A)` এবং `ID = 3 (C)` উভয়ের `b = 1`, যা সরাসরি `Branch` টেবিলের `ID = 1 (Dhaka, Mirpur)` কে নির্দেশ করে।
>
> এটাই **Normalization**, কারণ এখানে **repetitive কাজ কমে গেছে**!

---

## 2. Normalization & Functional Dependency

**Normalization** হলো একটা process যার মাধ্যমে Database-এর **Anomalies** দূর করতে পারি।

### How Normalization Works
1. **Functional Dependency**
2. **Normal Forms**

---

### Functional Dependency (FD)

**Functional Dependency** হলো একটা বা একাধিক Attribute বা Column-এর Value যদি uniquely অন্য আরেকটা Attribute (বা Table-এর Attribute) কে **Determines** বা বোঝায়, তাহলে সেটাকেই **Functional Dependency** বলে।

#### Definition of Functional Dependency
- **`X Determines Y`** (`X → Y`): মানে `X`-এর প্রত্যেকটা Value-এর জন্য শুধু একটা Value `Y`-এর হতে হবে; বা এইভাবে — `X`-এর প্রত্যেকটা Value `→` `Y`-এর Unique Value একটাই।
- সহজ কথায়: একটা Value বলে দিলে যদি অন্য আরো একটা Unique Value পাওয়া যায়, তাহলে সেটাই **Functional Dependency**।

#### Functional Dependency Example Tables

##### Example 1 — Functional Dependency নাই (`Y → X`)

| X | Y |
| :---: | :---: |
| 1 | 0 |
| 2 | 3 |
| 3 | 5 |
| 4 | 7 |
| 5 | 3 |

- এখানে Functional Dependency **নাই**, কারণ `X`-এর opposite (`Y`)-এর Value দিয়ে `X` Determine করে না (`Y = 3` এর জন্য `X`-এর দুইটি মান `2` এবং `5` আছে)।

##### Example 2 — Functional Dependency আছে (`X → Y`)

| X | Y |
| :---: | :---: |
| 1 | 0 |
| 2 | 3 |
| 3 | 5 |
| 4 | 7 |
| 5 | 3 |

- এটা **Functional Dependency**, কারণ প্রতিটি `X`-এর বিপরীতে `Y`-এর একটিমাত্র unique value পাওয়া যায় (`X` Determine করে `Y` কে — যেমন `1 → 0`, `2 → 3`, `3 → 5`, `4 → 7`, `5 → 3`)।

> 💡 **Quick Check:**
> - `X → Y` ✅ **Valid Functional Dependency** — প্রতিটি `X` এর জন্য একটিমাত্র `Y` আছে।
> - `Y → X` ❌ **Not a Functional Dependency** — `Y = 3` এর জন্য `X` এর একাধিক value (`2` ও `5`) আছে।

---

## 3. Normal Forms (`0NF`, `1NF`, `2NF`, `3NF`)

**Normal Forms** is a set of Rules applied to our Database Table to reduce redundancy and avoid anomalies in data by organizing it properly.

> **বাংলায়:** Normal Forms হলো **Set of Rules**, যা আমরা Database-এর Table-এর মধ্যে Apply করতে পারি এবং Apply করে ডেটার **Duplication** ও **Redundancy** reduce করতে পারি, আর **Anomalies** ও **Inconsistency** দূর করে ডেটাগুলোকে **Properly Organized** করতে পারি।

### Normal Forms-এর প্রকার (Types)
1. **`0NF`** *(যদি কোনো Table `1NF`-এ না থাকে, তার মানে সেটা `0NF`)*
2. **`1NF`** *(First Normal Form — Rule)*
3. **`2NF`** *(Second Normal Form — Rule)*
4. **`3NF`** *(Third Normal Form — Rule)*

*(সবগুলোর কিছু নির্দিষ্ট Rules আছে।)*

---

### 1NF (First Normal Form) Rules

1. **Atomic Values**
2. **Unique Column Names**
3. **Positional Dependency of Data**
4. **Column should contain data that are of the same type**
5. **Determine Primary Key**

#### বিস্তারিত ব্যাখ্যা:
1. **Atomic Values:** Value যদি multiple হয়, তাহলে সেগুলোকে ভেঙে ছোটো ছোটো করাকে বলে **Atomic Values**।
2. **Unique Column Names:** যেই Column গুলো হবে, সেগুলো অবশ্যই **Unique** হতে হবে।
3. **Positional Dependency of Data:** Column/Data-এর Position টা যেকোনো জায়গায় হতে পারে, এতে Table-এর meaning change হবে না।
4. **Column should contain data that are of the same type:** যেই জায়গায় যেই Type-এর ডেটা হবে, সেখানে সেই Type-এর ডেটাই রাখতে হবে — `String`-এর জায়গায় `Number` রাখা যাবে না।
5. **Determine Primary Key:** একটা Unique **Primary Key** রাখতে হবে যেটা দিয়ে সেই Row-এর Data পাওয়া যাবে।

#### 1NF Visual & Example Table

![1NF Rules and Example](./1NF.png)

উপরের উদাহরণের Table টি:

| Serial_No | Titles | Courses |
| :---: | :---: | :---: |
| 11 | Xkon | CN, OS |
| 12 | Ykon | Java |
| 13 | 4534 | C++, C |

> ⚠️ **কেন এটি 1NF-এ নেই:**
> - `Courses` কলামে `CN, OS` এবং `C++, C` একাধিক (non-atomic) value রয়েছে (**Rule 1 ভঙ্গ**)।
> - `Titles` কলামে String-এর সাথে `4534` Number রয়েছে (**Rule 4 ভঙ্গ**)।

---

### 2NF (Second Normal Form) Rules

1. **Must complete `1NF`** — Table টি অবশ্যই সম্পূর্ণভাবে `1NF`-এ থাকতে হবে।
2. **No non-key attribute should depend on part of a candidate key** *(No Partial Dependency)*:
   - এর মানে হলো যদি **Composite Key** হয় (বা দুই Candidate Key-কে compose করে কোনো Primary Key বানানো হয়), এবং তার পাশে যেই Attribute বা **Non-Key Attribute** গুলো আছে, সেগুলো যেন আবার Composite করা সেই Candidate Key-এর কোনো একটা অংশের উপর depend করতে না পারে বা Functional Dependent হতে না পারে।
   - এই ধরনের আংশিক নির্ভরতাকে **Partial Dependency** বলে, এবং `2NF`-এ এটা থাকতে পারবে না।

---

### Lossy vs Lossless Decomposition

- **Lossy Decomposition:** যদি একটা Table ভেঙে সমস্যার সমাধান পাওয়া যায় কিন্তু Attribute বা Column হারায়, বা কোনো Information loss হয়, তবে সেটাকে **Lossy Decomposition** বলে।
- **Lossless Decomposition:** আর Table ভাঙার পরেও সব Information পাওয়া গেলে সেটাকে বলে **Lossless Decomposition**, কারণ সব Information-ও আছে এবং সমস্যারও সমাধান হয়েছে।

---

### 3NF (Third Normal Form) Rules

1. **The Table must be in `2NF`.**
2. **Must not contain Transitive Dependency.**
   - এর মানে হলো Table-এর Column গুলোর মধ্যে **Transitive Dependency** থাকতে পারবে না।

#### What is Transitive Dependency?
- **TD (Transitive Dependency)** হলো: `X` যদি `Y`-কে Determine করতে পারে (`X → Y`) এবং `Y` যদি `Z`-কে Determine করতে পারে (`Y → Z`), তাহলে `X`-ও indirectly `Z`-কে Determine করতে পারবে (`X → Z`) — এবং এটা **Indirect Dependency**। এমন হলেই বলা হয় **Transitive Dependency**।
- আরো একটা বিষয়: যদি একটা Table-এর মধ্যে দুইটা **Non-Key Attribute** পরস্পর Functional Dependent হয়, তাহলে সেটাকেও বলা যায় **Transitive Dependency**। এবং এটা থাকলে **Anomalies** তৈরি হয়।

![Transitive Dependency Diagram](./TRANSITIVE%20DEPENDENCY.png)

---

## 4. Database Design Core Requirements & Junction Table

### Database Design Core Requirements
1. **Determining Entities**
2. **Determining Attributes for Entities**
3. **Determining Relationship Among Entities**
4. **Resolving Many-to-Many Relationship**

### Resolving Many-to-Many Relationship
- **Many-to-Many Relationship** solve করতে গিয়ে যেই নতুন Table তৈরি হয়, সেটাকে বলে **Bridge Table** বা **Junction Table**।
- এবং এই Table গুলোর সম্পর্ক হবে **One-to-Many**, তার Sign হলো:

```text
|——< Table >——|
```

![One-to-Many or Junction Table](./ONE-TO-MANY%20or%20Junction%20Table.png)

#### Junction Table Example (`Student`, `Enrollment`, `Course`)

- `STUDENT — ENROLLMENT = ONE-TO-MANY`
- `COURSE — ENROLLMENT = ONE-TO-MANY`

**`Student` Table**

| id | name |
| :---: | :---: |
| 101 | John |
| 102 | Emily |
| 103 | Sarah |

**`Enrollment` (Bridge / Junction Table)**

| s_id | c_id |
| :---: | :---: |
| 101 | 1 |
| 101 | 2 |
| 102 | 2 |
| 103 | 1 |
| 103 | 3 |

**`Course` Table**

| c_id | name |
| :---: | :---: |
| 1 | Math |
| 2 | Science |
| 3 | History |

---

## 5. Getting Started with PostgreSQL

### What is PostgreSQL?
**PostgreSQL** is a DBMS and an **Open-Source, Most Advanced, Most Popular DBMS or RDBMS**!

### PostgreSQL Features
1. **Open Source**
2. **Scalability**
3. **Modern**
4. **Advanced Data Types**
5. **ACID Compliance**
6. **Indexing**

### Local Configuration Note
- **Port:** `5432`
- **Local Password:** `tawhid123`

---

## 6. Basic `psql` Commands

| # | Command | ব্যবহার / Description |
| :---: | :--- | :--- |
| 1 | `\l` | এটা দিয়ে দেখা যায় কয়টা **Database** আছে। |
| 2 | `\! cls` | এটা দিয়ে Session-এর **Text Clear** করে *(Windows Command Prompt; Linux/Mac-এ `\! clear`)*। |
| 3 | `\conninfo` | এটা দিয়ে Database-এর **Connection Info** দেখায়। |
| 4 | `\dt` | এটা দিয়ে দেখায় কোনো **Table বা Relation** আছে নাকি। |
| 5 | `CREATE TABLE <table_name> (...);` | এটা দিয়ে নতুন **Table** তৈরি করা যায়। |
| 6 | `SELECT * FROM <table_name>;` | Table-এর সব **Data** দেখার/নেওয়ার জন্য। |
| 7 | `\du` | এটা দিয়ে দেখা যায় কয়টা **Users** বা **Role** আছে। |
| 8 | `\?` | এটা দিয়ে `psql`-এর সকল **Command** দেখা যায়। |
| 9 | `\q` | এটা দিয়ে পুরো Session সহ **Terminal Close / Quit** হয়। |
| 10 | `SELECT version();` | এটা দিয়ে PostgreSQL **Version Check** করা হয়। |
| 11 | `SELECT current_date;` | এটা **Current Date** দেখার জন্য। |
| 12 | `\c <database_name>` | এটা দিয়ে **Database Switch** করে *(নোটপ্যাডে `<table name>` লেখা থাকলেও `psql`-এ `\c` মূলত Database switch করতে ব্যবহৃত হয়)*। |
| 13 | `psql -U <username>` | এটা দিয়ে অন্য Terminal থেকে নির্ধারিত User দিয়ে **Login** করে। |
| 14 | `psql -U <username> -d <database_name>` | যখন Login করার সময় **Database-এর নাম** আলাদা হয় এবং **User** আলাদা হয়, তখন এটি ব্যবহার করে। |
| 15 | `CREATE DATABASE <database_name>;` | এটা দিয়ে নতুন **Database** তৈরি করা হয়, এবং `CREATE TABLE` দিয়ে সেই Database-এর মধ্যে মূলত **Table Create** করা হয়। |

### Quick Command Reference

```sql
-- Create a new database & table
CREATE DATABASE my_database;
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

-- Check version, date & fetch data
SELECT version();
SELECT current_date;
SELECT * FROM users;
```

```bash
# Terminal login commands
psql -U <username>
psql -U <username> -d <database_name>
```

> ⚠️ **Important Note (`template1`):**  
> নতুন Database তৈরি করার সময় PostgreSQL মূলত **`template1`**-কে copy করে নতুন Database তৈরি করে। যদি এই `template1` (বা এই ধরনের template database) দুইটা Session-এ open থাকে তাহলে Database তৈরি হবে না — **একটা Session-এই Active থাকতে হবে**!
