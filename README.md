# CodeAlpha_WebScraping
Web Scraping task for CodeAlpha Data Analytics Internship
# 📘 Web Scraping Project — CodeAlpha Data Analytics Internship

## 📌 Overview
This is Task 1 of my CodeAlpha Data Analytics Internship.  
In this project, I performed *Web Scraping using Python* to extract book details such as:

- Book Title  
- Price  
- Rating  

The data was scraped from a practice website *BooksToScrape.com* using the requests and BeautifulSoup libraries.

---

## 🛠 Technologies Used
- Python  
- Requests  
- BeautifulSoup  
- Pandas  
- Google Colab  

---

## 📂 Files Included
- *books_data.csv* — Scraped Dataset  
- *scraping_code.ipynb* — Python Notebook (Web Scraping Code)  
- *README.md* — Project documentation  

---

## 📊 Output (Dataset Columns)
| Column Name | Description |
|-------------|-------------|
| Book Name | Title of the book |
| Price | Price of the book |
| Rating | Rating given to the book |

---

## 🧠 Steps Performed
1. Loaded the webpage using requests  
2. Parsed HTML using BeautifulSoup  
3. Extracted book name, price, and rating  
4. Stored data into Python lists  
5. Converted lists into a Pandas DataFrame  
6. Exported the data into a CSV file  

---

## 🖥 Sample Code Used

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd

url = "http://books.toscrape.com/"
response = requests.get(url)

soup = BeautifulSoup(response.text, "html.parser")

books = soup.find_all("article", class_="product_pod")

book_names = []
book_prices = []
book_ratings = []

for book in books:
    name = book.h3.a["title"]
    price = book.find("p", class_="price_color").text
    rating = book.p["class"][1]

    book_names.append(name)
    book_prices.append(price)
    book_ratings.append(rating)

df = pd.DataFrame({
    "Book Name": book_names,
    "Price": book_prices,
    "Rating": book_ratings
})

df.to_csv("books_data.csv", index=False)
