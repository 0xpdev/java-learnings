# lecture 10 - how arrays work in java

full title: How Arrays work in Java | Heap, Contiguous Storage, Random Access

- [x] lecture cleared

section: [[fundamentals]] · index: [[java course index]]
previous: [[lecture 09 - introduction to arrays]] · next: [[lecture 11 - java functions deep dive]]

## notes

### Random Access

Arrays allow us to access any element directly using its index without accessing the previous elements.

This makes accessing elements in an array fast and efficient.

For example, we can directly access the element at index 3 using `arr[3]`.

![[lecture 10 - How arrays work in java 2026-12-17 22.06.55.excalidraw]]

### how to get a elements memory location

![[lecture 10 - How arrays work in java 2026-12-18 21.35.56.excalidraw]]

### Why boolean size is not fixed in java

Java does not define a fixed memory size for the boolean data type.

Its actual storage size depends on the JVM implementation for better CPU optimisation.

A boolean can store only two values: true or false.

### array of strings

![[lecture 10 - How arrays work in java 2026-12-18 22.31.19.excalidraw]]

### Why random access

random access helps in caching