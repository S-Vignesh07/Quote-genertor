# Quote-genertor
🎯 Task Objective Build a full-stack web application that fetches random quotes from external APIs, displays them to users in an engaging interface, and automatically saves each viewed quote to a database for historical reference. This project demonstrates proficiency in API integration, database management, and frontend-backend communication.
# 📝 Random Quote Generator with History

A full-stack web application that fetches random quotes from external APIs, displays them beautifully, and maintains a history of all viewed quotes in a database.
<img width="1915" height="879" alt="Screenshot 2026-06-24 183707" src="https://github.com/user-attachments/assets/0008a7e3-e4d7-4286-9d37-1d765e111db3" />

## ✨ Features

- 🔄 **Generate Random Quotes** - Fetches quotes from external APIs (Quotable.io, ZenQuotes)
- 💾 **Auto-save to History** - Every viewed quote is automatically saved to a database
- 📚 **Quote History** - View all previously seen quotes with timestamps
- 🗑️ **Delete Individual Quotes** - Remove specific quotes from history
- 🧹 **Clear All History** - Batch delete all saved quotes
- 🎨 **Beautiful UI** - Modern, responsive design with smooth animations
- ⌨️ **Keyboard Shortcut** - Press Spacebar to generate new quotes
- 📱 **Responsive** - Works on desktop, tablet, and mobile
- 🔔 **Toast Notifications** - Visual feedback for all actions
- 📊 **Statistics** - Track total quotes and most viewed authors

## 🚀 Tech Stack

### Backend
- **Flask** - Python web framework
- **SQLAlchemy** - ORM for database operations
- **SQLite** - Lightweight database (can be switched to PostgreSQL/MySQL)
- **Requests** - HTTP client for API calls

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with animations
- **JavaScript (ES6+)** - Async/await, DOM manipulation
- **Font Awesome** - Icon library

### APIs Used
- [Quotable.io](https://api.quotable.io) - Primary quote API
- [ZenQuotes.io](https://zenquotes.io) - Fallback API
- Built-in fallback quotes (no API required)

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step 1: Clone the Repository
```bash
git clone https://github.com/yourusername/quote-generator.git
cd quote-generator
