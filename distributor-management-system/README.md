# DistributorFlow — Firebase Distributor Management System

A responsive distributor management system built with HTML, Tailwind CSS, JavaScript, Firebase Authentication and Cloud Firestore.

## Included modules

- Secure email/password login
- Admin/staff user roles
- Product master and stock balances
- Goods received from mother company / supplier (GRN)
- Retail shop management and credit limits
- Delivery invoices
- Cash, cheque, bank and 30-day credit sales
- Automatic stock reduction when invoicing
- Automatic stock increase when goods are received
- Shop-wise outstanding credit
- Overdue bill calculation after 30 days
- Partial payment support
- Dashboard, stock alerts and reports
- Printable shop account summary

## Firebase setup

1. Create a Firebase project.
2. Register a Web App in Firebase Project Settings.
3. Enable **Authentication > Email/Password**.
4. Create a **Cloud Firestore** database.
5. Copy your Firebase web configuration into `firebase-config.js`.
6. Publish the included `firestore.rules` using Firebase Console or Firebase CLI.
7. In Firebase Authentication, create your first admin user.
8. Copy that user's UID and create this Firestore document:

Collection: `users`
Document ID: `THE_AUTH_USER_UID`

```json
{
  "name": "System Administrator",
  "email": "admin@company.com",
  "role": "admin",
  "active": true
}
```

## Run locally

Because the project uses JavaScript modules, run it using a local server instead of double-clicking `index.html`.

```bash
python -m http.server 8080
```

Open `http://localhost:8080`.

You may also use VS Code Live Server, Firebase Hosting, Netlify, Vercel or any standard static host.

## Main Firestore collections

- `users`
- `products`
- `shops`
- `invoices`
- `payments`
- `purchases`
- `suppliers` (reserved for expansion)

## Recommended production improvements

For a larger operation, add Firebase Cloud Functions for server-side invoice numbering, audit logs, scheduled overdue reminders, PDF invoices, cheque clearing workflow, returns/damaged stock, route/vehicle tracking, and daily database exports.
