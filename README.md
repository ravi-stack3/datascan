# 📊 DataScan — Anomaly Detection Agent

> A web-based data analysis agent that reads Excel files, detects anomalies using statistical methods, and generates plain-English business summaries using AI.

![DataScan](https://img.shields.io/badge/DataScan-Anomaly%20Detection-blue?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML-5-orange?style=for-the-badge&logo=html5)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?style=for-the-badge&logo=javascript)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## ✨ Features

- 📂 **Drag & Drop Upload** — supports `.xlsx`, `.xls`, and `.csv` files
- 🔍 **Anomaly Detection** — Z-score + IQR statistical methods
- 🤖 **AI Business Summary** — plain-English insights via Groq API (free)
- 📊 **Column Analysis** — stats for every numeric column with visual anomaly rate
- 📋 **Full Data Preview** — all rows with anomalies highlighted in red
- ⬇️ **Export Results** — download flagged rows as `.xlsx` or `.json`
- 🌐 **Runs in Browser** — no server, no Python, no installation needed

---

## 🚀 Live Demo

**[👉 Open DataScan](https://YOUR-USERNAME.github.io/datascan)**

> Replace `YOUR-USERNAME` with your actual GitHub username after deployment.

---

## 📸 Screenshots

| Upload | Results | AI Summary |
|--------|---------|------------|
| Drop your Excel file | View flagged anomalies | Get business insights |

---

## 🛠️ How to Use

### Option 1 — Use Directly (No Setup)
1. Download `index.html`
2. Double-click to open in any browser (Chrome, Edge, Firefox)
3. Drop your Excel file in
4. Click **Run Anomaly Detection**

### Option 2 — Host on GitHub Pages (Free)
Follow the [Deployment Guide](#-deployment-on-github-pages) below.

---

## 🔍 How Anomaly Detection Works

DataScan uses two statistical methods combined:

### Z-Score Method
Measures how many standard deviations a value is away from the column mean.
- Default threshold: **3.0** (catches values 3× beyond normal spread)
- Lower = more sensitive, Higher = only extreme outliers

```
Z-score = |value - mean| / standard_deviation
Flag if Z-score > threshold
```

### IQR Method (Interquartile Range)
Detects values outside the typical data spread.
```
IQR = Q3 - Q1
Flag if value < Q1 - 1.5×IQR  OR  value > Q3 + 1.5×IQR
```

Both methods run together by default — a row is flagged if **either** catches it.

---

## 🤖 AI Summary Setup (Free)

The AI summary feature uses **Groq** — completely free, no credit card needed.

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up with your Google account
3. Click **API Keys** → **Create API Key**
4. Copy the key (starts with `gsk_...`)
5. Paste it into the **Groq API Key** field in the app
6. Run the agent — the AI Summary tab will populate automatically

> The API key is used directly in your browser and is never stored or sent anywhere except Groq's servers.

---

## ⚙️ Configuration Options

| Setting | Options | Description |
|---------|---------|-------------|
| Sensitivity | 2.0 / 2.5 / 3.0 / 3.5 | Z-score threshold — lower catches more |
| Method | Z-score + IQR / Z-score only / IQR only | Detection algorithm |
| Context | Free text | Describes your data for better AI summaries |
| API Key | Groq key | Optional — enables AI business summary |

---

## 📁 Project Structure

```
datascan/
├── index.html          ← The entire app (single file)
├── README.md           ← This file
├── LICENSE             ← MIT License
├── .gitignore          ← Files excluded from Git
└── sample_data/
    └── sample.csv      ← Sample data to test with
```

---

## 🌍 Deployment on GitHub Pages

### Step 1 — Create GitHub Repository
1. Go to [github.com](https://github.com) → click **+** → **New repository**
2. Name it `datascan`
3. Set to **Public**
4. Do NOT check "Add README" (you already have one)
5. Click **Create repository**

### Step 2 — Push Your Files
Open terminal in your project folder and run:

```bash
git init
git add .
git commit -m "Initial commit - DataScan anomaly detection app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/datascan.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages
1. Go to your repo on GitHub
2. Click **Settings** tab
3. Click **Pages** in the left sidebar
4. Under **Source** → select **Deploy from a branch**
5. Branch: **main** / Folder: **/ (root)**
6. Click **Save**
7. Wait 2-3 minutes → your app is live at:

```
https://YOUR-USERNAME.github.io/datascan
```

---

## 🧪 Testing with Sample Data

A sample CSV is included in the `sample_data/` folder with injected anomalies.

Or create your own test data in Excel with:
- Normal values in most rows
- A few extreme values (very high/low) to trigger detection

---

## 🔧 Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| UI | HTML + CSS + JavaScript | Single file, no framework needed |
| Excel parsing | [SheetJS (xlsx.js)](https://sheetjs.com) | Reads .xlsx/.xls/.csv in browser |
| Statistics | Vanilla JavaScript | Z-score + IQR, no library needed |
| AI Summary | [Groq API](https://groq.com) | Free, fast LLM inference |
| Hosting | GitHub Pages | Free static site hosting |

---

## 📊 Supported File Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| Excel 2007+ | `.xlsx` | Recommended |
| Excel Legacy | `.xls` | Supported |
| CSV | `.csv` | Comma-separated values |

---

## ⚠️ Limitations

- Processes first sheet only for multi-sheet Excel files
- Preview shows first 100 rows (all rows are analyzed)
- AI summary requires a Groq API key (free)
- Large files (50k+ rows) may be slow in browser

---

## 🗺️ Roadmap

- [ ] Multi-sheet Excel support
- [ ] Chart visualization of anomalies
- [ ] Email alert integration
- [ ] Dark/light mode toggle
- [ ] Scheduled auto-scan via GitHub Actions

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Your Name**
- GitHub: [@YOUR-USERNAME](https://github.com/YOUR-USERNAME)

---

## 🙏 Acknowledgements

- [SheetJS](https://sheetjs.com) — Excel file parsing in the browser
- [Groq](https://groq.com) — Free and fast AI inference API
- Statistical methods: Z-score and IQR anomaly detection

---

<div align="center">
  Made with ❤️ — DataScan Anomaly Detection Agent
</div>
