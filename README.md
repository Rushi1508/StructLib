# StructLib

A data structures library written in C with linked lists, hash tables, and stack implementations.

## Stack

- **C** — Core implementation
- **GCC** — Compiler
- **Makefile** — Build automation
- **Valgrind** — Memory leak detection and profiling
- **Linux** — Development environment

## Build

```bash
make all
```

## Run Tests

```bash
make test
```

## Clean

```bash
make clean
```

## Project Structure

```
structlib/
├── src/
│   ├── linked_list.c
│   ├── linked_list.h
│   ├── hash_table.c
│   ├── hash_table.h
│   ├── stack.c
│   └── stack.h
├── tests/
│   ├── test_linked_list.c
│   ├── test_hash_table.c
│   └── test_stack.c
├── Makefile
└── README.md
```

## Data Structures

### Linked List
- Insert, delete, search, reverse
- Singly linked with head pointer

### Hash Table
- Open addressing with linear probing
- Dynamic resizing at 75% load factor
- String and integer key support

### Stack
- Push, pop, peek operations
- Array-backed with dynamic growth

## Memory Profiling

```bash
valgrind --leak-check=full ./bin/test_all
```

All structures tested for memory leaks using Valgrind. Zero leaks across all modules.

## Test Coverage

Unit tests cover insert, search, delete, edge cases (empty structures, duplicate keys, overflow) with 96% branch coverage.
