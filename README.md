# StockFlow Case Study – Backend Engineering Intern

This repository contains my solution to the StockFlow B2B Inventory Management System case study.

## Overview

The assignment consists of three parts:
1. Code Review & Debugging
2. Database Design
3. API Implementation (Low Stock Alerts)

---

## Part 1: Code Review & Debugging

- Identified critical issues such as:
  - Missing input validation
  - Lack of transaction handling
  - SKU uniqueness not enforced
- Provided a corrected implementation using **Express**
- Ensured atomic operations and proper error handling

---

## Part 2: Database Design

- Designed a scalable schema supporting:
  - Multi-warehouse inventory
  - Supplier relationships
  - Product bundles
  - Inventory tracking
- Included normalized relationships and indexing strategies
- Highlighted missing requirements and assumptions

---

## Part 3: Low Stock Alerts API

- Implemented using **Express**
- Features:
  - Aggregates recent sales (last 30 days)
  - Computes average daily consumption
  - Predicts stockout timelines
  - Supports multiple warehouses
  - Includes supplier details

---

## Key Design Considerations

- Data consistency using transactions
- Scalability with normalized schema
- Efficient querying using aggregation
- Handling incomplete requirements via assumptions

---

## Assumptions

- "Recent sales" = last 30 days
- SKU uniqueness is global
- Each product has at least one supplier
- Threshold is defined per product

---

## Improvements (Future Work)

- Add Redis caching for alerts
- Background jobs for precomputing alerts
- Pagination and filtering
- Per-warehouse thresholds

---

## Submission

Google Doc link with full write-up: https://docs.google.com/document/d/1ouhPthUE1kM1B2st54g5LksQkQOWiWnSnKhS4JJ0H7o/edit?usp=sharing
