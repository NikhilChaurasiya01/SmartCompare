<div align="center">

# 🛒 SmartCompare

### *Your Ultimate Product Price Comparison Platform*

[![Live Demo](https://img.shields.io/badge/Live-Demo-success?style=for-the-badge)](https://smartcompare-erym.onrender.com)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?style=for-the-badge&logo=github)](https://github.com/NikhilChaurasiya01/SmartCompare)
[![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-green?style=for-the-badge&logo=flask)](https://flask.palletsprojects.com/)

*Compare prices across Amazon, Flipkart, Croma & Reliance Digital - Find the best deals on laptops and mobiles!*

**🌐 [View Live Demo](https://smartcompare-erym.onrender.com) 🚀**

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Tech Stack](#-tech-stack) • [API](#-api-endpoints)

---

</div>

## 📸 Screenshots

<div align="center">
  
### 🌙 Dark Mode
![Dark Mode](https://via.placeholder.com/800x400/1e293b/94a3b8?text=SmartCompare+Dark+Mode)

### ☀️ Light Mode
![Light Mode](https://via.placeholder.com/800x400/f8fafc/475569?text=SmartCompare+Light+Mode)

### 📊 Comparison View
![Comparison](https://via.placeholder.com/800x400/0f172a/e2e8f0?text=Compare+Products+Side+by+Side)

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🔍 **Smart Search & Filters**
- Real-time product search
- Filter by store, brand, category
- Price range slider
- Rating-based filtering
- Advanced sorting options

### 💰 **Price Comparison**
- Compare across 4 major retailers
- Real-time price updates
- Discount calculations
- MRP vs. selling price

</td>
<td width="50%">

### ⚖️ **Product Comparison**
- Compare up to 4 products
- Side-by-side specifications
- Feature-wise comparison table
- Smart missing data handling

### 🎨 **Modern UI/UX**
- Dark/Light theme toggle
- Fully responsive design
- Smooth animations
- Grid/List view options
- Skeleton loading states

</td>
</tr>
</table>

### 🚀 **Additional Features**

- ❤️ **Wishlist** - Save favorite products with localStorage
- 📄 **Pagination** - Efficient browsing (30 products/page)
- 🖼️ **Lazy Loading** - Optimized image loading
- 📱 **Mobile Optimized** - Perfect experience on all devices
- ⚡ **Fast Performance** - Server-side filtering & pagination

---

## 📊 Platform Statistics

```
📦 Total Products: 5,196+
🏪 Retailers: 4 (Amazon, Flipkart, Croma, Reliance Digital)
💻 Categories: Laptops (1,995) | Mobiles (3,201)
🎯 Brands: 50+ popular brands
💵 Price Range: ₹499 - ₹3,99,999
```

---

## 🎯 Demo

### 🌐 **Live Application:** [https://smartcompare-erym.onrender.com](https://smartcompare-erym.onrender.com)

**Quick Tour:**
1. 🔍 Search for any laptop or mobile
2. 🏪 Filter by your preferred store
3. ⚖️ Select products to compare (checkbox)
4. 💰 Find the best deal!
5. ❤️ Save favorites to wishlist

> **Note:** First load may take 30-60 seconds as the free tier spins up. Subsequent requests are fast!

---

## 🛠️ Tech Stack

<div align="center">

### Backend
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

### Frontend
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Deployment
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 🚀 Installation

### Prerequisites
```bash
Python 3.8+
pip (Python package manager)
Git
```

### Quick Start

1️⃣ **Clone the repository**
```bash
git clone https://github.com/NikhilChaurasiya01/SmartCompare.git
cd SmartCompare
```

2️⃣ **Install dependencies**
```bash
pip install -r requirements.txt
```

3️⃣ **Run the application**
```bash
python app.py
```

4️⃣ **Open in browser**
```
http://127.0.0.1:5000
```

---

## 📁 Project Structure

```
SmartCompare/
├── 📄 app.py                    # Flask backend server
├── 📄 index.html                # Frontend application
├── 📊 products_cleaned.csv      # Product database (5,196 items)
├── 📋 requirements.txt          # Python dependencies
├── 🐍 runtime.txt              # Python version specification
├── 📖 README.md                # Documentation
├── 🚀 DEPLOYMENT.md            # Deployment guide
├── 🔒 .gitignore               # Git ignore rules
└── 📓 cleaning code for project product.ipynb  # Data processing
```

---

## 🔌 API Endpoints

### 📦 Get Products
```http
GET /api/products
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | int | Page number (default: 1) |
| `limit` | int | Items per page (default: 30) |
| `search` | string | Search query |
| `store` | string | Filter by retailer |
| `brand` | string | Filter by brand |
| `min_price` | float | Minimum price |
| `max_price` | float | Maximum price |
| `min_rating` | float | Minimum rating |
| `sort_by` | string | Sort option |

**Response:**
```json
{
  "products": [...],
  "pagination": {
    "page": 1,
    "total_pages": 174,
    "total_products": 5196
  }
}
```

### 📊 Get Statistics
```http
GET /api/stats
```

**Response:**
```json
{
  "total_products": 5196,
  "stores": ["Amazon", "Flipkart", "Croma", "Reliance"],
  "categories": ["laptops", "mobiles"],
  "brands": [...],
  "price_range": {
    "min": 499,
    "max": 399999,
    "avg": 25847
  }
}
```

---

## 🎨 Features in Detail

### 🔍 **Smart Filtering**
- **Multi-level filters**: Store, Category, Brand, Price, Rating
- **Debounced search**: Reduces API calls for better performance
- **Real-time updates**: Instant results as you type

### ⚖️ **Comparison System**
- **Dynamic comparison**: Only shows fields with data
- **Smart data handling**: Hides missing specifications
- **Side-by-side view**: Easy feature comparison
- **Mobile responsive**: Works on all devices

### 🎭 **Theme System**
- **Dark mode**: Easy on eyes, perfect for night browsing
- **Light mode**: Clean and professional
- **Persistence**: Remembers your choice in localStorage

### 📱 **Responsive Design**
- **Mobile-first**: Optimized for smallest screens
- **Tablet support**: Perfect layout on medium devices
- **Desktop**: Full-featured experience
- **Touch-friendly**: Large buttons and controls

---

## 🌐 Browser Support

| Browser | Supported Versions |
|---------|-------------------|
| ![Chrome](https://img.shields.io/badge/Chrome-Latest-success) | ✅ Latest |
| ![Firefox](https://img.shields.io/badge/Firefox-Latest-success) | ✅ Latest |
| ![Safari](https://img.shields.io/badge/Safari-Latest-success) | ✅ Latest |
| ![Edge](https://img.shields.io/badge/Edge-Latest-success) | ✅ Latest |

---

## 📈 Performance

- ⚡ **Fast Load Time**: < 2 seconds initial load
- 🔄 **Efficient Pagination**: 30 products/page
- 🖼️ **Lazy Images**: Load as you scroll
- 💾 **Smart Caching**: Reduced API calls
- 📊 **Optimized Queries**: Server-side filtering

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. 🍴 Fork the repository
2. 🌿 Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. 💾 Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. 📤 Push to branch (`git push origin feature/AmazingFeature`)
5. 🎉 Open a Pull Request

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

<div align="center">

### **Nikhil Kumar**

[![GitHub](https://img.shields.io/badge/GitHub-NikhilChaurasiya01-black?style=for-the-badge&logo=github)](https://github.com/NikhilChaurasiya01)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/nikhilchaurasiya01)
[![Email](https://img.shields.io/badge/Email-Contact-red?style=for-the-badge&logo=gmail)](mailto:nikhil@example.com)

</div>

---

## 🙏 Acknowledgments

- 📊 Product data sourced from major Indian e-commerce platforms
- 🎨 Icons by [Font Awesome](https://fontawesome.com/)
- 🔤 Fonts by [Google Fonts](https://fonts.google.com/)
- 🚀 Hosted on [Render](https://render.com/)

---

## 📞 Support

If you like this project, please ⭐ star the repository!

Have questions? Feel free to:
- 🐛 [Open an issue](https://github.com/NikhilChaurasiya01/SmartCompare/issues)
- 💬 [Start a discussion](https://github.com/NikhilChaurasiya01/SmartCompare/discussions)
- 📧 Email: nikhil@example.com

---

<div align="center">

### Made with ❤️ by Nikhil Kumar

**⭐ Star this repo if you found it helpful!**

[![GitHub stars](https://img.shields.io/github/stars/NikhilChaurasiya01/SmartCompare?style=social)](https://github.com/NikhilChaurasiya01/SmartCompare/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/NikhilChaurasiya01/SmartCompare?style=social)](https://github.com/NikhilChaurasiya01/SmartCompare/network/members)

</div>
