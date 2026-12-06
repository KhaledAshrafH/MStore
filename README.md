<div align="center">

<img src="assets/MStore-cover-rounded.png" alt="MStore cover" width="100%" />

# MStore

**A clothing-store landing page in pure HTML and CSS, rebuilt from a reference design: logo nav bar, rounded photo hero, three product cards with sale prices and a product table with round thumbnails.**

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/mstore"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/MStore/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**MStore** is a one-page landing page for a clothing store, written in plain HTML and CSS. It was built to match a **reference design**: the screenshots and colour notes are kept in [`Images/Requires/`](Images/Requires). The page has a nav bar with a logo, a rounded photo hero, three product cards with crossed-out sale prices, and a product table with round thumbnails.

| | |
|---|---|
| 🧭 **Nav bar** | Logo, Home · Services · Contact · Products, and Register / Login buttons |
| 🖼️ **Hero** | "Welcome To Our Store" over a rounded photo, with View More / Register |
| 🧥 **Product cards** | Women Coat, Men Jacket, Black Jacket: three photos each, ~~128$~~ 100$, **Buy Now** |
| 📋 **Product table** | 4 rows (name, round thumbnail, price 120$–178$, **Read More**), zebra stripes |
| 🎨 **Palette** | `#999` page, near-black nav, orange buttons, blue `rgb(17,160,216)` hover (from `color.png`) |
| 📦 **Dependencies** | None: one HTML file and one stylesheet |

## 📸 Screenshots

**Reference design vs. this build**, same window width:

<p align="center">
  <img src="assets/reference-vs-build.png" alt="Side-by-side: the reference design screenshot and the built page, with the same nav bar, hero and product cards" width="100%" />
</p>

<details>
<summary><b>Full page</b> (1366 px wide)</summary>

<p align="center">
  <img src="assets/store.png" alt="Full MStore page: nav bar, hero, three product cards, product table and footer" width="80%" />
</p>
</details>

## 🧱 Page Layout

```mermaid
flowchart TB
    A["nav.navBar<br/>logo · 4 links · Register · Login"] --> B["header<br/>Welcome To Our Store · View More · Register"]
    B --> C["section (Flexbox)<br/>3 product cards · sale price · Buy Now"]
    C --> D["table<br/>Name · Image · Price · More Details"]
    D --> E["footer<br/>Copyright © To MStore"]
```

> [!NOTE]
> **It is a static mock-up.** All links point to `#`, and *Buy Now*, *Read More*, *Register* and *Login* do nothing. There is no cart, catalogue or JavaScript.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Markup** | HTML5 (one page: nav, header, product cards, table, footer) |
| **Styling** | CSS3: Flexbox cards, rounded corners, text shadows, zebra-striped table, hover colours |
| **Assets** | Product photos and logo in `Images/`, Reference design in `Images/Requires/` |

## 📁 Project Structure

```text
MStore
├── Index.html            # the whole page
├── Css/
│   ├── Style.css         # layout and theme
│   └── all.min.css       # Font Awesome (unused)
├── Images/
│   ├── mlogo.png, back-ground.jpg, coat*.jpg, jacket*.jpg, Black Jacket.jpg
│   └── Requires/         # reference design: req 1–3 screenshots, color.png
└── webfonts/             # Font Awesome fonts (unused)
```

## 🚀 Getting Started

```bash
git clone https://github.com/KhaledAshrafH/MStore.git
cd MStore
```

Open `Index.html` in a browser. A window about 1350 px wide shows the page as designed.

## 📄 License

Distributed under the **Apache-2.0 License**. See [`LICENSE`](LICENSE) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
