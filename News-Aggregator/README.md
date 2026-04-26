# 📰 News Aggregator

A responsive, animated web application that fetches and displays the latest news headlines using the **NewsAPI**. Built with pure **HTML, CSS, and JavaScript**, styled with **Bootstrap 5** and animated using **Animate.css**.

---

## 👤 Author

| Field   | Details                   |
|---------|---------------------------|
| Name    | Rana Israr                |
| Email   | israrrana900@gmail.com    |

---

## 📌 Project Overview

The News Aggregator is a client-side web application that:

- Fetches **real-time top headlines** from [NewsAPI](https://newsapi.org/)
- Displays news in **animated, responsive cards** with title, description, source, date, and "Read More" link
- Provides a **search bar** to filter news by any keyword
- Shows a **loading spinner** during API requests
- Handles **errors gracefully** with user-friendly messages
- Works seamlessly on both **mobile and desktop** devices

---

## 📁 Project Structure

```
News-Aggregator/
├── index.html                  # Main HTML page structure
├── styles.css                  # Custom CSS styles and card animations
├── script.js                   # JavaScript: API calls, rendering, search logic
├── News-Aggregator-Report.pdf  # Full project report
└── README.md                   # This file
```

---

## 🧪 Technologies Used

| Technology         | Version   | Purpose                              |
|--------------------|-----------|--------------------------------------|
| HTML5              | —         | Page structure                       |
| CSS3               | —         | Custom card and layout styles        |
| JavaScript (ES6+)  | —         | API calls, dynamic rendering         |
| Bootstrap          | 5.3.0     | Responsive grid and components       |
| Animate.css        | 4.1.1     | Card fade-in and shake animations    |
| NewsAPI            | v2        | Live news data source                |

---

## 🚀 How to Run

> ⚠️ **Important:** NewsAPI's free Developer plan only allows requests from `localhost`. You **must** use a local server — opening `index.html` directly in the browser will cause CORS errors.

### Method 1: VS Code Live Server (Easiest)

1. Install the **Live Server** extension in VS Code
2. Open the project folder in VS Code
3. Right-click `index.html` → **"Open with Live Server"**
4. App opens at `http://localhost:5500`

### Method 2: Python

```bash
# Navigate to the project folder
cd News-Aggregator

# Python 3
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

### Method 3: Node.js

```bash
# Install http-server globally (once)
npm install -g http-server

# Run from the project folder
cd News-Aggregator
http-server
```
Then open `http://localhost:8080` in your browser.

---

## 🔍 Usage

1. **Homepage** — Loads the latest US top headlines automatically on page load
2. **Search** — Type any keyword (e.g., `cricket`, `technology`, `AI`) in the search bar and press **Search** or hit **Enter**
3. **Read More** — Click the button on any card to open the full article in a new tab

---

## ⚙️ Configuration

The API key is set in `script.js`:

```javascript
const apiKey = 'a488e2469ae94312a7ddd612ecb504c0';
```

To use your own key:
1. Sign up at [newsapi.org](https://newsapi.org/) for a free API key
2. Replace the value of `apiKey` in `script.js`

---

## 🌐 Deployment (Going Public)

The free NewsAPI plan blocks non-localhost requests in the browser. To deploy publicly:

- **Option A:** Upgrade to a paid [NewsAPI plan](https://newsapi.org/pricing)
- **Option B:** Add a **backend proxy** (Node.js/Express, Python Flask) that makes the NewsAPI call server-side and forwards the response to your frontend

---

## 📄 Report

A full technical report (`News-Aggregator-Report.pdf`) is included covering:
- Application architecture and design
- Features and implementation details
- How to run the application
- Challenges and solutions
- Conclusion

---

## 🔮 Future Improvements

- Add **category filters** (Sports, Technology, Business, etc.)
- Implement **dark mode** toggle
- Add **pagination** for large result sets
- Build a **Node.js backend proxy** for public deployment
- Cache results to reduce API calls

---

## 📜 License

This project is for educational purposes. News data is provided by [NewsAPI](https://newsapi.org/).

---

## 📬 Contact

For queries or collaboration: **israrrana900@gmail.com**
