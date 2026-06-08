# AI WebScraping Project

A web scraping and AI-powered competitor analysis tool built with Python and Streamlit. Enter any Amazon ASIN to scrape product details, discover competitors, and get LLM-generated market insights.

---

## Features

- **Product Scraping** — Fetch detailed Amazon product data (title, price, brand, rating, images, categories) via Oxylabs
- **Competitor Discovery** — Automatically search and scrape competitor products across multiple sort strategies
- **AI Analysis** — LLM-powered market analysis using GPT-4 with structured output (positioning, recommendations, top competitors)
- **Local Database** — Lightweight TinyDB storage for scraped products and competitor data
- **Streamlit UI** — Interactive web interface with pagination, product cards, and real-time progress updates

---

## Project Structure

```
amazon-competitor-analysis/
├── src/
│   ├── oxylabs_client.py   # Oxylabs API integration (scraping & search)
│   ├── services.py         # Business logic (scrape, store, fetch competitors)
│   ├── db.py               # TinyDB database layer
│   └── llm.py              # LangChain + GPT-4 analysis pipeline
├── main.py                 # Streamlit app entry point
├── data.json               # TinyDB local database (auto-created)
├── .env                    # API credentials (not committed)
└── requirements.txt
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI | Streamlit |
| Web Scraping | Oxylabs Realtime API |
| Database | TinyDB |
| LLM | OpenAI GPT-4 via LangChain |
| Data Validation | Pydantic |
| Config | python-dotenv |

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/amazon-competitor-analysis.git
cd amazon-competitor-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
OXYLABS_USERNAME=your_oxylabs_username
OXYLABS_PASSWORD=your_oxylabs_password
OPENAI_API_KEY=your_openai_api_key
```

You'll need:
- An [Oxylabs](https://oxylabs.io/) account with Realtime Scraper API access
- An [OpenAI](https://platform.openai.com/) API key with GPT-4 access

### 4. Run the app

```bash
streamlit run main.py
```

---

## Usage

1. **Enter an ASIN** — Paste any valid 10-character Amazon ASIN (e.g., `B0FVTLHRKJ`)
2. **Set location & domain** — Enter a ZIP/postal code and choose the Amazon domain (`.com`, `.co.uk`, etc.)
3. **Scrape Product** — Click "Scrape Product" to fetch and store product details
4. **Analyze Competitors** — Click "Start Analyzing Competitors" on any scraped product card
5. **Run LLM Analysis** — Click "Analyze with LLM" to generate AI-powered market insights

---

## Module Overview

### `oxylabs_client.py`
Handles all communication with the Oxylabs Realtime API. Key functions:
- `scrape_product_details(asin, geo_location, domain)` — Fetches full product details for a given ASIN
- `search_competitors(query_title, domain, categories, pages, geo_location)` — Searches Amazon for related products across multiple sort strategies (`featured`, `price_asc`, `price_desc`, `avg_rating`)
- `scrape_multiple_products(asins, geo_location, domain)` — Batch scrapes a list of ASINs with a progress bar

### `services.py`
Orchestrates scraping and storage workflows:
- `scrape_and_store_product(asin, geo, domain)` — Scrapes a product and persists it to the database
- `fetch_and_store_competitors(parent_asin, domain, geo, pages)` — Discovers, scrapes, and stores up to 20 competitors for a given product

### `db.py`
TinyDB wrapper for persistent local storage:
- `insert_product / insert_products` — Store product records with a timestamp
- `get_product(asin)` — Retrieve a single product by ASIN
- `get_all_products()` — Fetch all stored products
- `search_products(criteria)` — Query products by any field (e.g., `parent_asin` for competitors)

### `llm.py`
LangChain pipeline for structured AI analysis:
- Loads product and competitor data from the database
- Constructs a prompt with product details, pricing context, and competitor JSON
- Calls GPT-4 and parses the response into a `AnalysisOutput` Pydantic model
- Returns a formatted text report with summary, positioning, top competitors, and recommendations

### `main.py`
Streamlit frontend with:
- Input form for ASIN, geo, and domain
- Paginated product card grid with images and metrics
- Competitor fetch and refresh controls
- LLM analysis trigger with rendered markdown output

---

## Notes

- The database file `data.json` is created automatically in the project root on first run
- Competitor search uses up to 3 product categories and 4 sort strategies to maximize coverage
- A small delay (`time.sleep(0.1)`) is applied between API calls to avoid rate limiting
- The LLM output is structured using Pydantic, ensuring consistent and parseable responses

---

## License

This project was built as part of an AI/ML course assignment. Feel free to adapt it for your own use.


## Results:
![img_1.png](img_1.png)

## Author:
 Rasool Shaik
