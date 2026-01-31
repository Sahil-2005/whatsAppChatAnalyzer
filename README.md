# 📱 WhatsApp Chat Analyzer

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-1.0+-red.svg" alt="Streamlit">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
</p>

A powerful **Streamlit web application** to analyze your WhatsApp chat exports. Get insights into your messaging patterns, most active users, commonly used words, emoji usage, and much more!

---

## ✨ Features

### 📊 Statistics Dashboard
- **Total Messages** - Count of all messages in the chat
- **Total Words** - Number of words exchanged
- **Media Shared** - Count of images, videos, and other media
- **Links Shared** - Number of URLs shared in conversations

### 📈 Timeline Analysis
- **Monthly Timeline** - Visualize chat activity over months
- **Daily Timeline** - Track day-by-day messaging patterns

### 🗓️ Activity Maps
- **Weekly Activity Map** - Heatmap showing activity by day and hour
- **Most Busy Day** - Identify which day of the week is most active
- **Most Busy Month** - Find the most active month

### 👥 User Analysis
- **Most Busy Users** - Identify the most active participants (for group chats)
- **User-specific Analysis** - Analyze individual user statistics

### 💬 Word Analysis
- **WordCloud** - Visual representation of most used words
- **Most Common Words** - Bar chart of frequently used words
- **Hinglish Stop Words** - Filters out common Hindi-English stop words

### 😀 Emoji Analysis
- **Emoji Statistics** - Count and percentage of emojis used
- **Top Emojis** - Pie chart visualization of most used emojis

---

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Sahil-2005/whatsAppChatAnalyzer.git
   cd whatsAppChatAnalyzer
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   streamlit run app.py
   ```

4. **Open your browser** and navigate to `http://localhost:8501`

---

## 📦 Dependencies

| Package | Purpose |
|---------|---------|
| `streamlit` | Web application framework |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical visualizations |
| `pandas` | Data manipulation |
| `wordcloud` | Generate word clouds |
| `urlextract` | Extract URLs from messages |
| `emoji` | Emoji detection and analysis |

---

## 📖 How to Use

### Step 1: Export Your WhatsApp Chat
1. Open the WhatsApp chat you want to analyze
2. Tap on the three dots (⋮) → **More** → **Export chat**
3. Choose **Without Media** for faster processing
4. Save the `.txt` file to your device

### Step 2: Upload and Analyze
1. Open the app in your browser
2. Use the sidebar to upload your exported chat file
3. Select a specific user or "Overall" for group analysis
4. Click **"Show Analysis"** to generate insights

---

## 📁 Project Structure

```
whatsapp-chat-analysis/
│
├── app.py              # Main Streamlit application
├── helper.py           # Helper functions for analysis
├── preprocessor.py     # Data preprocessing module
├── stop_hinglish.txt   # Stop words for Hindi-English
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

---

## 🖼️ Screenshots

| Feature | Description |
|---------|-------------|
| **Statistics** | Overview of total messages, words, media, and links |
| **Timeline** | Monthly and daily activity graphs |
| **Activity Map** | Heatmap of weekly activity patterns |
| **WordCloud** | Visual representation of frequently used words |
| **Emoji Analysis** | Pie chart of top emojis used |

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Built with [Streamlit](https://streamlit.io/)
- Inspired by the need to understand messaging patterns
- Thanks to all contributors and users!

---

<p align="center">
  Made with ❤️ for data enthusiasts
</p>
