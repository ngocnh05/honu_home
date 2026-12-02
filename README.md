# HonuHome — Smart Boarding House & Apartment Management System

A modern web application for managing boarding houses and apartments, built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, and **Tailwind CSS**.

## ✨ Key Modules
- **Dashboard & Reports (`/dashboard`, `/reports`):** Overview metrics, occupancy status, and operational reports.
- **Buildings & Rooms (`/buildings`, `/rooms`):** Full CRUD for buildings and rooms, dedicated search & parameter filtering.
- **Tenants & Contracts (`/tenants`, `/contracts`):** Tenant profiles and rental contract tracking.
- **Dynamic Invoices (`/invoices`):** Auto-displays tenant & room rates, hides vacant rooms in invoice creation, and tracks closing/due dates.
- **Services, Maintenance & Auth (`/services`, `/maintenance`, `/login`):** Utility service pricing, maintenance requests, and form validation with `Zod`.

## 🛠️ Tech Stack
- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **Styling & UI:** Tailwind CSS, Lucide React, custom Snackbar notifications
- **Validation:** Zod

## 📐 System Architecture & Diagrams
See detailed architecture in [`ARCHITECTURE.md`](./ARCHITECTURE.md).

### Entity Relationship Diagram (ERD)
![HonuHome ERD](./image/honuhome-erd.png)

### Operational Flow
![HonuHome Operational Flow](./image/honuhome-luong-van-hanh.png)
