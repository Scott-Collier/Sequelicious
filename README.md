# Sequelicious
### The SQL Learning Game (Set at Kestrel & Co)

**Sequelicious** is an interactive, offline-capable single-player SQL learning game set at Kestrel & Co, a small homewares retail company. Players work their way through 10 progressive career levels (60 interactive SQL challenges), daily desks, check-up reviews, and a full live SQLite database inspector.

---

## Features
- **10 Career Levels & 60 Real-World SQL Tasks**: From junior data clerk to Chief Data Officer, solving operational queries for inventory, sales, customer orders, and supply chain at Kestrel & Co.
- **In-Browser SQLite Engine**: Powered by WebAssembly (`sql.js`), running real SQL queries entirely client-side with zero server calls.
- **Daily Desk & Check-ups**: Daily 3-question operational briefings and periodic mastery check-ups to reinforce learning and maintain streaks.
- **Live Database Inspector**: Browse all retail tables (`employees`, `products`, `orders`, `order_items`, `customers`, `inventory`, `suppliers`, etc.) with auto-expanded sample rows and column definitions.
- **100% Standalone & Offline**: Built as a single self-contained HTML file that can be downloaded and run anywhere with a double-click (`file://`).

---

## Running the App
1. Download `index.html`.
2. Double-click `index.html` or open it in any modern web browser.
3. No installation, server, or internet connection required!

---

## Project Structure
- `index.html` — The 100% self-contained standalone HTML application (UI, CSS, SQLite WebAssembly engine, and game content).
- `old/` — Original modular development source files (`engine.js`, `content.js`, build scripts) preserved for reference.
- `README.md` — Project documentation.
