---
id: commerce
title: Commerce API
sidebar_position: 2
---

# Commerce API

Full B2C and B2B commerce platform with catalog, orders, payments, and promotions.

## Catalog

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/commerce/categories` | List categories |
| POST | `/api/commerce/categories` | Create category |
| GET | `/api/commerce/categories/tree` | Category hierarchy |
| GET | `/api/commerce/products` | List products |
| POST | `/api/commerce/products` | Create product |
| GET | `/api/commerce/products/:id` | Get product |

## Cart & Checkout

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/commerce/carts` | Create cart |
| POST | `/api/commerce/carts/:id/items` | Add item to cart |
| POST | `/api/commerce/carts/:id/checkout` | Convert cart to order |

## Orders

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/commerce/orders` | List orders |
| GET | `/api/commerce/orders/:id` | Get order |
| PUT | `/api/commerce/orders/:id/status` | Update order status |
| POST | `/api/commerce/orders/:id/cancel` | Cancel order |

### Order Statuses

`PENDING` → `CONFIRMED` → `PROCESSING` → `SHIPPED` → `DELIVERED` / `CANCELLED`

## B2B Commerce

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/commerce/b2b/accounts` | List B2B accounts |
| POST | `/api/commerce/b2b/quotes` | Create quote |
| POST | `/api/commerce/b2b/quotes/:id/approve` | Approve quote |
| POST | `/api/commerce/b2b/quotes/:id/convert` | Quote → Order |
| GET | `/api/commerce/b2b/contract-prices` | Contract pricing |

## Promotions

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/commerce/promotions` | Create promotion |
| POST | `/api/commerce/promotions/validate` | Validate coupon |
