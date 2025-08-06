🎯 Quote Guessing Game using Web Scraping in Python
Last Updated: 23 Jul, 2025
Prerequisite: BeautifulSoup Installation

📝 Description
This project is a Quote Guessing Game built in Python, where quotes and author details are scraped from http://quotes.toscrape.com using the BeautifulSoup web scraping framework.

The goal of the game is simple — guess the author of a given quote. The user is provided with 4 chances, and with each incorrect attempt, a new hint is provided (e.g., author's birth date, first letter of first/last name). If the player guesses correctly, they win. Otherwise, the correct answer is revealed after all attempts are used.

🚀 Features
✅ Web scraping using requests and BeautifulSoup

✅ Random quote selection

✅ Hint-based logic for each guess

✅ User-friendly console interaction

✅ Practical use of Python data structures & control flow

📌 Approach
Import Required Modules

requests — To fetch the web page content

bs4 (BeautifulSoup) — To parse and navigate HTML content

csv — To optionally read/write scraped data

time.sleep() — To add delay (rate limiting or smooth UX)

random.choice() — To select a random quote

Scraping Steps

Visit: http://quotes.toscrape.com

Scrape quote text, author name, and author bio link

Store all data in a list/dictionary for quick access

Game Logic

Randomly select a quote

Set number of guesses (4 total)

Provide hints progressively:

Author's birth date

First letter of first name

First letter of last name

Author’s biography link

Print success or failure message accordingly

💡 What I Learned
Web scraping fundamentals using BeautifulSoup

HTML parsing and tag selection

Data cleaning and structuring for gameplay

Control flow logic for guess attempts and hints

Building interactive CLI applications in Python

🖥️ Prerequisites
Before running the project, make sure you have the following installed:

bash
Copy
Edit
pip install beautifulsoup4
pip install requests
🔧 How to Run
bash
Copy
Edit
python quote_game.py
📂 File Structure
r
Copy
Edit
quote-guessing-game/
│
├── quote_game.py          # Main game logic
├── README.md              # Project description
└── requirements.txt       # (Optional) dependencies
📌 Note
This project is for educational purposes and helps understand how web scraping, data handling, and game logic can be combined to build a fun Python application.
