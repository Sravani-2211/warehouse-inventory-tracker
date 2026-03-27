# 🏭 Warehouse Inventory Tracker

A command-line inventory management system written in C++ that simulates warehouse rack operations with expiry tracking and fast item lookup.

---

## Features

- **Rack-based storage** — Items are stored in named racks using a stack (Last-In, First-Out)
- **Expiry tracking** — Uses a min-heap to efficiently identify and remove expired items
- **Fast item lookup** — O(1) average item search using a hash map
- **Input validation** — Validates date formats, duplicate IDs, and handles malformed input gracefully
- **Interactive CLI menu** — Simple text-based interface for all operations

---

## Data Structures Used

| Structure | Usage |
|---|---|
| `unordered_map` | O(1) item lookup by ID |
| `stack` | LIFO rack storage per rack ID |
| `priority_queue` (min-heap) | Efficiently find the soonest-expiring items |

---

## Getting Started

### Prerequisites

- A C++ compiler supporting C++11 or later (e.g. `g++`, `clang++`)

### Compile

```bash
g++ -std=c++11 -o warehouse Warehouse_Inventory_Tracker.cpp
```

### Run

```bash
./warehouse
```

---

## Usage

On launch, you'll see an interactive menu:

```
--- Warehouse Tracker Menu ---
1) Add item to rack
2) Dispatch top item from rack
3) Find item by ID
4) Show rack contents
5) Remove expired items (provide current date YYYY-MM-DD)
6) List all items
0) Exit
```

### Example Session

```
Choose: 1
Enter rack ID: A1
Enter item ID: 101
Enter item name: Canned Beans
Enter expiry (YYYY-MM-DD): 2025-06-30
Added item Canned Beans (ID:101) to rack A1 with expiry 2025-06-30

Choose: 5
Enter current date (YYYY-MM-DD): 2025-07-01
Removed expired item Canned Beans (ID:101) expired on 2025-06-30
```

---

## Input Validation

The program validates all user inputs before processing:

- **Menu choice** — Non-integer input is rejected and the menu is re-displayed
- **Date format** — Dates must follow `YYYY-MM-DD` format; letters or wrong separators are rejected
- **Duplicate item IDs** — Adding an item with an existing ID is blocked with an error message
- **Empty / non-existent racks** — Dispatching from or viewing a non-existent rack shows a clear error

---

## Known Limitations

- Removing an expired item via option 5 removes it from records, but its ID may still appear as `(dispatched/removed)` when viewing rack contents — this is a side effect of using a stack, which does not support mid-stack removal.
- No persistent storage — all data is lost when the program exits.

---

## Potential Improvements

- [ ] File-based persistence (CSV or binary)
- [ ] Replace per-rack `stack` with `deque` to support mid-structure removal
- [ ] Add item quantity support
- [ ] Unit tests

---

## License

MIT License. Free to use and modify.
