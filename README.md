# How to Scrape E-Commerce Websites With Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Scraping e-commerce websites is straightforward with Python and an Oxylabs API doing the fetching. Follow this quick guide to build your e-commerce scraper. New projects should start with [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877), which covers [e-commerce targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877) and returns Markdown, HTML, structured JSON or a screenshot per request.

See this [blog post](https://oxylabs.io/blog/scraping-ecommerce-websites?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877) for a complete tutorial with detailed insights and images.

- [What is e-commerce scraping?](#what-is-e-commerce-scraping)
- [1. Project setup](#1-project-setup)
- [2. Install dependencies](#2-install-dependencies)
- [3. Import libraries](#3-import-libraries)
- [4. Retrieve API credentials](#4-retrieve-api-credentials)
- [5. Prepare the payload](#5-prepare-the-payload)
- [6. Send a POST request to the API](#6-send-a-post-request-to-the-api)
- [7. Parse Data](#7-parse-data)
  * [Title](#title)
  * [Price](#price)
  * [Availability](#availability)
  * [All products](#all-products)
- [Full source code](#full-source-code)
- [Output](#output)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is e-commerce scraping?

E-commerce scraping is the automated collection of public product data from online stores —
title, price, availability, and whatever else the product page exposes — so a catalogue can be
tracked as data rather than browsed.

Two things make it harder than it looks. Store pages are frequently rendered client-side, and
large stores vary what they show by location and session. This guide sends the fetching to
Oxylabs' API, which returns the rendered page, and then parses the result with Beautiful Soup.
The target used in the examples is Oxylabs' own [sandbox store](https://sandbox.oxylabs.io/products),
so you can run the code as written.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877) instead.

## 1. Project setup
First, you’ll have to install Python. Please download it from [here](https://www.python.org/downloads/). 

## 2. Install dependencies

```bash
pip install bs4 requests
```

## 3. Import libraries

```python
import requests
from bs4 import BeautifulSoup
from pprint import pprint
```

## 4. Retrieve API credentials
Next, you’ll have to log in to your Oxylabs account to retrieve API credentials. If you don’t have an account yet, you can simply [sign up](https://dashboard.oxylabs.io/en/registration?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877). and go to the dashboard. There, you’ll get the necessary credentials to replace the `USERNAME` and `PASSWORD` variables in the code below:

```python
username, password = 'USERNAME', 'PASSWORD'
```

## 5. Prepare the payload

```python
url = "https://sandbox.oxylabs.io/products"
payload = {
    'source': 'universal',
    'render': 'html',
    'url': url,
}
```
## 6. Send a POST request to the API

```python
response = requests.post(
    'https://realtime.oxylabs.io/v1/queries',
    auth=(username, password),
    json=payload,
)
print(response.status_code)
```
## 7. Parse Data

```python
content = response.json()["results"][0]["content"]
soup = BeautifulSoup(content, "html.parser")
```
Let's use CSS selectors to select specific elements in the HTML file of [https://sandbox.oxylabs.io/products](https://sandbox.oxylabs.io/products), which you can inspect via **Developer Tools** on your web browser:

### Title

```python
title = soup.find('h4', {"class": "title"}).get_text(strip=True)
```
### Price

```python
price = soup.find('div', {"class": "price-wrapper"}).get_text(strip=True)
```
### Availability

```python
availability = soup.find('p', {"class": ["in-stock", "out-of-stock"]}).get_text(strip=True)
```
### All products

```python
data = []
for elem in soup.find_all("div", {"class": "product-card"}):
    title = elem.find('h4', {"class": "title"}).get_text(strip=True)
    price = elem.find('div', {"class": "price-wrapper"}).get_text(strip=True)


    availability = elem.find('p', {"class": ["in-stock", "out-of-stock"]}).get_text(strip=True)
    data.append({
        "title": title,
        "price": price,
        "availability": availability,
    })
pprint(data)
```

## Full source code

```python
import requests
from bs4 import BeautifulSoup
from pprint import pprint


username, password = 'USERNAME', 'PASSWORD'
url = "https://sandbox.oxylabs.io/products"

payload = {
    'source': 'universal',
    'render': 'html',
    'url': url,
}
response = requests.post(
    'https://realtime.oxylabs.io/v1/queries',
    auth=(username, password),
    json=payload,
)
print(response.status_code)


content = response.json()["results"][0]["content"]
soup = BeautifulSoup(content, "html.parser")


data = []
for elem in soup.find_all("div", {"class": "product-card"}):
    title = elem.find('h4', {"class": "title"}).get_text(strip=True)
    price = elem.find('div', {"class": "price-wrapper"}).get_text(strip=True)


    availability = elem.find('p', {"class": ["in-stock", "out-of-stock"]}).get_text(strip=True)
    data.append({
        "title": title,
        "price": price,
        "availability": availability,
    })
pprint(data)
```
By using the techniques described in this article, you can perform large-scale web scraping on websites that employ bot protection and CAPTCHAs.

## Output

```json
200
[
  {
    "title": "The Legend of Zelda: Ocarina of Time",
    "price": "91,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Super Mario Galaxy",
    "price": "91,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Super Mario Galaxy 2",
    "price": "91,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Metroid Prime",
    "price": "89,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Super Mario Odyssey",
    "price": "89,99 €",
    "availability": "In stock"
  },
  {
    "title": "Halo: Combat Evolved",
    "price": "87,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "The House in Fata Morgana - Dreams of the Revenants Edition -",
    "price": "83,99 €",
    "availability": "In stock"
  },
  {
    "title": "NFL 2K1",
    "price": "62,99 €",
    "availability": "In stock"
  },
  {
    "title": "Uncharted 2: Among Thieves",
    "price": "88,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Tekken 3",
    "price": "91,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "The Legend of Zelda: The Wind Waker",
    "price": "90,99 €",
    "availability": "In stock"
  },
  {
    "title": "Gran Turismo",
    "price": "86,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Metal Gear Solid 2: Sons of Liberty",
    "price": "88,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Grand Theft Auto Double Pack",
    "price": "81,99 €",
    "availability": "In stock"
  },
  {
    "title": "Baldur's Gate II: Shadows of Amn",
    "price": "91,99 €",
    "availability": "In stock"
  },
  {
    "title": "Tetris Effect: Connected",
    "price": "88,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "The Legend of Zelda Collector's Edition",
    "price": "89,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Gran Turismo 3: A-Spec",
    "price": "84,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "The Legend of Zelda: A Link to the Past",
    "price": "90,99 €",
    "availability": "In stock"
  },
  {
    "title": "The Legend of Zelda: Majora's Mask",
    "price": "91,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "The Last of Us",
    "price": "92,99 €",
    "availability": "In stock"
  },
  {
    "title": "Persona 5 Royal",
    "price": "84,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "The Last of Us Remastered",
    "price": "92,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "The Legend of Zelda: Ocarina of Time 3D",
    "price": "90,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Chrono Cross",
    "price": "88,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Gears of War",
    "price": "84,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Sid Meier's Civilization II",
    "price": "88,99 €",
    "availability": "In stock"
  },
  {
    "title": "Halo 3",
    "price": "81,99 €",
    "availability": "In stock"
  },
  {
    "title": "Ninja Gaiden Black",
    "price": "88,99 €",
    "availability": "In stock"
  },
  {
    "title": "Super Mario Advance 4: Super Mario Bros. 3",
    "price": "89,99 €",
    "availability": "Out of Stock"
  },
  {
    "title": "Jet Grind Radio",
    "price": "83,99 €",
    "availability": "In stock"
  },
  {
    "title": "Grim Fandango",
    "price": "91,99 €",
    "availability": "Out of Stock"
  }
]
```

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Price monitoring | Current prices across a catalogue, sampled on a schedule rather than spot-checked |
| Competitor benchmarking | The same SKU priced across several retailers at the same moment |
| Stock tracking | Availability per product, which is what turns a price series into a usable signal |
| Assortment analysis | Which products a retailer actually lists in a category, and how that set changes |
| Promotion tracking | Discounts and strike-through prices as they appear, so campaign timing can be measured |
| Catalogue enrichment | Titles, descriptions and attributes to fill gaps in your own product records |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which stores does this work on?

The code is written against the Oxylabs sandbox store so it runs unchanged, but the shape is the same anywhere: point the payload at a product or category URL, then adjust the CSS selectors in the parsing step to that store's markup.

### How do I collect more than one page?

Send one request per URL. The payload in step 5 takes a single `url`; wrap it in a loop over your list of category or product URLs and collect the results before parsing.

### Can I get JSON instead of parsing HTML myself?

Yes. [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877) returns structured JSON, Markdown, HTML or a screenshot per request, so the parsing step disappears for many targets. See the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877).

### Is e-commerce scraping legal?

Collecting publicly available product information is generally permissible, but it depends on the jurisdiction and the site's terms. Check the target's terms and take your own legal advice before collecting at scale.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877) — the current product for new projects, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877)
- [E-commerce scraping with Web API](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877)
- [Scraping e-commerce websites](https://oxylabs.io/blog/scraping-ecommerce-websites?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877) — the full write-up of this tutorial
- [Web Scraper API documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877) — the API used in the code below
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scraping-ecommerce-websites&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
