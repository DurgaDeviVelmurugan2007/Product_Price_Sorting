# Quick Sort and Merge Sort in Java

## Overview

This repository contains Java implementations of **Quick Sort** and **Merge Sort** for sorting product prices.

Given product prices:

`499, 199, 999, 350, 150, 750`

Both algorithms sort the prices in ascending order.

## Algorithms

### Quick Sort

- Uses the **first element as the pivot**.
- Partitions the array around the pivot.
- Recursively sorts the left and right subarrays.
- Demonstrates the partitioning process.

### Merge Sort

- Divides the array into smaller subarrays.
- Continues splitting until single elements are obtained.
- Merges the elements in sorted order.
- Demonstrates the splitting and merging stages.

## Quick Sort Partition Steps

```text
Initial:
499 199 999 350 150 750

Pivot = 499
350 199 150 499 999 750

Pivot = 350
150 199 350

Pivot = 999
750 999

Final:
150 199 350 499 750 999
