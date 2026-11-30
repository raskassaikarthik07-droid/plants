# GreenLeaf 🌿 – Plant & Pot Store

> A modern, responsive e-commerce web application for plant enthusiasts to discover and shop for indoor plants, outdoor flora, succulents, and designer pots.

---

## 📖 About The Project

**GreenLeaf** is a lightweight, frontend e-commerce web application designed to bring nature into people's homes. It offers a smooth shopping experience with a clean user interface, responsive layout, dynamic catalog filtering, and a client-side shopping cart powered by LocalStorage.

---

## ✨ Features

- **Dynamic Product Catalog:** Explore a curated collection of indoor plants, outdoor beauties, succulents, and planters.
- **Category Filtering:** Filter products seamlessly by categories (*All*, *Indoor*, *Outdoor*, *Succulent*, *Pots & Planters*).
- **Live Search:** Instant client-side search across plant names and descriptions.
- **Interactive Shopping Cart:**
  - Add items to cart with animated state indicators.
  - Increment/decrement quantity or remove items.
  - Dynamic total calculation in Indian Rupees (₹).
  - Persistent cart state using browser `localStorage`.
- **Plant Care Tips:** Practical guidelines on watering, sunlight, temperature, drainage, fertilization, and pruning.
- **Daily Plant Tip of the Day:** Dynamic section fetching advice from `daily-update.json`.
- **Responsive Design:** Optimized for mobile phones, tablets, and desktop screens.

---

## 🛠️ Tech Stack

- **HTML5:** Semantic markup and structure
- **CSS3:** Custom properties/variables, CSS Grid, Flexbox, smooth transitions & animations
- **JavaScript (ES6+):** Dynamic rendering, cart management, search filtering, and DOM manipulation
- **Google Fonts:** *Poppins* and *Playfair Display*

---

## 📁 Project Structure

```text
plants/
├── images/                  # High-resolution plant & pot photography
│   ├── hero_plant.png
│   ├── plant_money_plant.png
│   ├── plant_peace_lily.png
│   ├── plant_snake_plant.png
│   ├── plant_aloe_vera.png
│   ├── plant_jade_plant.png
│   ├── plant_rose_bush.png
│   ├── plant_sunflower.png
│   ├── plant_marigold.png
│   ├── plant_tulip.png
│   ├── plant_echeveria.png
│   ├── plant_cactus_mini.png
│   ├── plant_haworthia.png
│   ├── pot_terracotta.png
│   ├── pot_ceramic_white.png
│   ├── pot_hanging_planter.png
│   └── pot_self_watering.png
├── index.html               # Main webpage structure
├── style.css                # Styling, themes, and responsive design
├── script.js                # App state, product catalogue, and cart logic
├── daily-update.json        # Data source for daily plant care tips
└── README.md                # Project documentation
```

---

## 🚀 Getting Started

To run this project locally on your machine:

### 1. Clone the repository
```bash
git clone https://github.com/raskassaikarthik07-droid/plants.git
cd plants
```

### 2. Start a local server
Because the website fetches `daily-update.json`, run it using a local HTTP server:

**Using Python:**
```bash
python -m http.server 8000
```

**Using Node.js (`npx serve` or `http-server`):**
```bash
npx serve .
```

**Or using VS Code:**
Open the project in Visual Studio Code and launch it with the **Live Server** extension.

### 3. Open in Browser
Visit [http://localhost:8000/](http://localhost:8000/) in your web browser.

---

## 👤 Author & Contact

- **Author:** Raskas Sai Karthik
- **Email:** [raskas.saikarthik07@klh.edu.in](mailto:raskas.saikarthik07@klh.edu.in)
- **GitHub:** [@raskassaikarthik07-droid](https://github.com/raskassaikarthik07-droid)
- **Location:** Hyderabad, India

---

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).
