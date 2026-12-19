# Aoka Distribution — Inventory & Distribution Management System

A cloud-ready web application for managing bakery product distribution, inventory tracking, store sales transactions, product returns, and operational expenses.

🔗 **Live Demo:** [aoka-distribution-two.vercel.app](https://aoka-distribution-two.vercel.app)

## ✨ Key Features

- **Dashboard:** Real-time overview of distribution, stock, sales, and expense summaries.
- **Product & Shop Catalog:** Manage bakery product SKUs, pricing tiers, and catalog listings.
- **Inventory Management:** Track inbound and outbound stock movements (`InventoryList`, `InventoryCreate`).
- **Sales & Transactions:** Create distribution transactions with category pricing and printable receipt modals (`TransactionCreate`, `TransactionHistory`, `ReceiptModal`).
- **Store Management:** Maintain partner store directory and transaction records.
- **Returns & Expenses:** Log product returns and daily operational expenses for accurate financial tracking.

## 🛠️ Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, React Router, Lucide React
- **Backend / Database:** Supabase (`@supabase/supabase-js`)
- **Deployment:** Vercel

## 🚀 Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/dikarazan2-bit/aoka-distribution.git
cd aoka-distribution

# 2. Install dependencies
npm install

# 3. Configure environment variables
cp .env.example .env
# Fill in your Supabase URL and Anon Key in .env

# 4. Run development server
npm run dev
```

## 👤 Author

**Dika Razan Al Ihkam** — [LinkedIn](https://www.linkedin.com/in/dikarazan/) • [Portfolio](https://portfolio-dikarazan2-bit.vercel.app)
