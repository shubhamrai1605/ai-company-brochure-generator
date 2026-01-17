# AI Company Brochure Generator

An AI-powered system that automatically generates structured marketing brochures for companies using their public website.

This tool is designed to create audience-specific brochures for:
- Prospective clients
- Investors
- Potential recruits

By combining web scraping with large language models, the system converts unstructured website content into a clean, professional brochure.

---

## 🚀 Features

- Autonomous discovery of relevant company pages (About, Careers, etc.)
- AI-driven content synthesis from multiple web pages
- One-shot prompting for brochure generation
- Clean Markdown output ready for HTML/PDF conversion
- Real-world company support (not demo data)

---

## 🧠 How It Works

1. User provides:
   - Company name
   - Primary website URL
2. The system:
   - Scrapes the landing page
   - Extracts all website links
   - Uses AI to select brochure-relevant pages
   - Fetches and analyzes content from selected pages
3. A final AI pass generates a structured marketing brochure covering:
   - Company overview
   - Business segments
   - Technologies
   - Customers
   - Culture & careers

---

## 🛠 Tech Stack

- Python
- OpenAI API
- BeautifulSoup (Web scraping)
- Requests
- dotenv

---

## 📂 Project Structure
ai-company-brochure-generator/
├── src/
│ ├── main.py
│ └── scraper.py
│── output.md
├── .env
├── .gitignore
├── README.md
