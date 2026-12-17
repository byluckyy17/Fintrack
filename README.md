# Fintrack

**A fast, private personal finance tracker you can install as a PWA.**

![Next.js](https://img.shields.io/badge/Next.js-1D4ED8?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-2563EB?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3B82F6?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-1E3A8A?style=for-the-badge&logo=supabase&logoColor=white)

<p align="center">
  <img src="assets/preview.png" alt="Fintrack preview" width="280" />
</p>

## ✨ Key Features

- **Dashboard** with income, expense, and balance summaries
- **Transactions, accounts, and categories** for daily bookkeeping
- **Budgets and recurring transactions** to plan ahead
- **Savings goals** with progress tracking
- **Insights and charts** to spot spending patterns
- **Export reports** to Excel and PDF, and work offline as a PWA

## 🛠 Tech Stack

- **Framework:** Next.js 16, React, TypeScript
- **Styling:** Tailwind CSS, Lucide icons
- **Data:** Supabase (Auth and PostgreSQL), Dexie (IndexedDB)
- **Charts and export:** Recharts, ExcelJS, jsPDF

## 🚀 Getting Started

**Prerequisites:** Node.js 20.9 or newer, and a Supabase project.

```bash
git clone https://github.com/byluckyy17/Fintrack.git
cd Fintrack
npm install
```

1. Create `.env.local` with your Supabase credentials:

   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   ```

2. Run `supabase/schema.sql` in the Supabase SQL Editor.
3. Start the dev server and open [http://localhost:3000](http://localhost:3000):

   ```bash
   npm run dev
   ```

To package it for Android, see [TWA_BUILD_GUIDE.md](TWA_BUILD_GUIDE.md).

## 🔗 Links

- **Repository:** [github.com/byluckyy17/Fintrack](https://github.com/byluckyy17/Fintrack)
- **Related projects:** [SakuSales](https://github.com/byluckyy17/SakuSales) · [Patungin](https://github.com/byluckyy17/Patungin) · [Cemiloo](https://github.com/byluckyy17/Cemiloo)
