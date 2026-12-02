# 🧾 BillBuddy – Grocery Store & Restaurant Bill Calculator

A simple billing project. The billing logic is written in **C**, and a clean web interface
(HTML, CSS, JavaScript) lets a shopkeeper or cashier generate bills quickly.

🔗 **Live Project:** https://billbuddy-docs.vercel.app

## Changelog – BillBuddy v2.0.0

- Redesigned the complete onboarding flow.
- Added a new welcome / start page.
- Added searchable, animated business category selection.
- Expanded support to 40+ business categories.
- Added user profile and business name setup.
- Added category-specific example products.
- Added product search functionality.
- Added editable GST options.
- Removed Restaurant and Grocery-only restrictions.
- Removed Two Account Support.
- Replaced gradients with a single accent colour.
- Improved light and dark modes.
- Added smoother animations and transitions.
- Improved rounded corners and overall UI consistency.
- Enhanced responsive design and user experience.
- App is in Development meanwhile you can Experience     Webpage.(Print Bill Function doesn't work in App (in development)).

## ✨ Features
- User can choose His/Her business from 40+ categories.
- Example items for both, **editable prices** and option to **add new items**
- **Counter / Home Delivery** (address + delivery charges)
- **Cash / UPI** payment (UPI Id or Transaction Id)
- Simple **black & white printable bill** with Thank You message
- **Stock Manager** (separate for Grocery and Restaurant)
- **Today’s sales and Last 7 days sales** (separate data for each)
- **Light, Dark themes, works on PC and mobile

## 🛠️ Languages Used
| Language | Used for |
|---|---|
| C | Core billing logic (console version) |
| HTML | Web page structure |
| CSS | Design, themes, animations |
| JavaScript | Web interface logic (same formula as the C code) |

## 📁 Repository Structure
```
BillBuddy/
├── src/
│   └── main.c        # C program (console version)
├── docs/
│   └── index.html    # Web interface (hosted with GitHub Pages)
├── screenshots/      # Project screenshots
├── README.md
└── .gitignore
```

## ▶️ Run the C program
```bash
gcc src/main.c -o billbuddy
./billbuddy          # Windows: billbuddy.exe
```

## 🌐 Run the web version
Open the Live Project link, or open `docs/index.html` in any browser.

## 🧮 Billing formula
`Total = Subtotal + (Subtotal × GST% / 100) + Delivery charge`

## 👥 Team
Made with ❤️ by **Team Coder’s Syndicate**
Bugs or issues? Or More Suggestions? Email: sohampednekar2710@gmail.com

## 🤝 Collaborators
@raneatharva2023 and @OgStrappedScarf74

