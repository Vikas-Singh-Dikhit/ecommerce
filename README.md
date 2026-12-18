# Angular 17 E-Commerce Platform

> **Modular Full-Featured E-Commerce Web Application** built with **Angular 17**, **TypeScript 5.3**, **Bootstrap 5**, **ngx-translate**, and **Jasmine/Karma** unit tests.

---

## Overview

A role-based e-commerce frontend organized into dedicated Angular feature modules (`admin`, `customer/buyer`, `customer/seller`, `core`, `shared`) with mock REST API support (`mock-api-data.json`), HTTP interceptor handling, internationalization (`@ngx-translate/core`), and 25 unit test suites.

---

## Key Features

- **Buyer Workflows:** Product browsing (`product`), buyer dashboard (`buyer-dashboard`), and checkout (`checkout`).
- **Seller Workflows:** Seller product & order management (`seller-dashboard`).
- **Admin Workflows:** Admin login (`admin-login`), admin dashboard (`admin-dashboard`), and user CRUD (`user-crud`).
- **Core & Shared Infrastructure:** Centralized `ApiService`, `HttpInterceptor`, `AuthGuardService`, `NumberOnlyDirective`, and shared header/footer/404 layouts.
- **Internationalization & Feedback:** Multi-language support via `@ngx-translate/core` and toast alerts via `ngx-toastr`.

---

## Architecture

```mermaid
flowchart TB
    User["Buyer / Seller / Admin"] --> App["Angular 17 App (app.routes.ts)"]
    App --> Core["CoreModule (ApiService, HttpInterceptor)"]
    App --> Customer["CustomerModule (Buyer, Seller, Signin/Signup)"]
    App --> Admin["AdminModule (AdminDashboard, UserCRUD)"]
    App --> Shared["SharedModule (Guards, Services, Layouts, Directives)"]
    Core --> MockAPI["mock-api-data.json / REST Backend"]
```

---

## Installation & Running Locally

```bash
npm install
npm start
```
Open `http://localhost:4200/`.

### Build & Test

```bash
npm run build      # Production Angular build
npm test           # Run Karma/Jasmine unit tests
```
