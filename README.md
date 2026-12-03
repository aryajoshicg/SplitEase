# ✦ SplitEase — Group Expense Splitter

**Group expenses, settled simply. 💸**

SplitEase is a simple and interactive expense-splitting web application designed for college friends, group trips, parties, and shared activities. It helps track who paid, calculate individual shares, and simplify debts into fewer direct transactions.

## ✨ Features

- **Manage People:** Add and remove group participants.
- **Add Expenses:** Track expense descriptions, amounts, and who paid.
- **Flexible Splitting:** Split expenses equally, by percentage, or by exact amounts.
- **Custom Participants:** Choose who participates in each expense.
- **Net Balances:** Automatically calculate how much each person owes or should receive.
- **Smart Settlements:** Greedy debt simplification algorithm generates optimized payment suggestions.
- **Share Summary:** Copy expense summaries or share them directly on WhatsApp.
- **Sample Data:** Preloaded demo participants and expenses for easy testing.

## 🛠️ Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- Tailwind CSS
- Font Awesome Icons
- Google Fonts (Inter)

## 🚀 Getting Started

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/SplitEase.git
```

2. Open the project folder:

```bash
cd SplitEase
```

3. Open `index.html` in your browser.

No installation or build setup required!

## 🧠 Debt Simplification Algorithm

SplitEase uses a **Greedy Algorithm** to minimize the number of payments needed to settle group expenses.

1. Calculate each person's net balance (Total Paid − Total Share).
2. Separate participants into debtors and creditors.
3. Match the highest debtor with the highest creditor.
4. Settle the minimum outstanding amount between them.
5. Repeat until all balances are settled.

## 📸 Preview

Add your application screenshots here.

## 🔮 Future Improvements

- Local storage for saving expenses.
- Multiple group management.
- UPI payment integration.
- Expense history and downloadable reports.
- Backend and database integration.

## 👨‍💻 Author

**Your Name**

GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)

---

⭐ If you like SplitEase, consider giving this repository a star!

**Split smart. Settle easy. Stay friends. 💚**
