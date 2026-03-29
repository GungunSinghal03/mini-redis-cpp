# Mini Redis (In-Memory Key-Value Store in C++)

## 🚀 Overview

This project is a high-performance in-memory key-value store inspired by Redis, built using C++. It supports fast data operations with O(1) complexity and demonstrates system-level design concepts.

## 🧠 Features

* SET, GET, DELETE operations
* O(1) average time complexity using hash maps
* Command Line Interface (CLI)
* LRU Cache implementation
* File-based persistence (data recovery)
* Efficient memory management
* Modular and scalable architecture

## ⚙️ Tech Stack

* C++
* Data Structures (Hash Map, Doubly Linked List)
* File Handling
* System Design Concepts

## 📂 Project Structure

```
src/
 ├── main.cpp
 ├── kv_store.cpp
 ├── lru_cache.cpp
 ├── persistence.cpp
 └── utils.cpp
```

## ▶️ How to Run

### Compile:

```bash
g++ src/*.cpp -o mini_redis
```

### Run:

```bash
./mini_redis
```

## 💻 Example Commands

```
SET name Gungun
GET name
DELETE name
```

## 🧪 Learning Outcomes

* Practical implementation of data structures
* System design and performance optimization
* Memory management in C++
* Cache eviction strategies (LRU)

## 📌 Future Improvements

* Multithreading support
* Network-based access (client-server model)
* TTL (expiry keys)

## 👩‍💻 Author

Gungun Singla
