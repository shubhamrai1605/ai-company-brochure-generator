# 🚀 AI Company Brochure Generator

An AI-powered web application that automatically generates structured marketing brochures for companies using their public website.

This tool creates audience-specific brochures tailored for:

Prospective Clients

Investors

Potential Recruits

Instead of producing static files, the system now delivers live, streaming AI-generated brochures directly in the browser UI.

# ✨ Key Features

🌐 Website Understanding – Analyzes company website content

🤖 AI-Powered Brochure Writing – Generates professional, structured brochures

⚡ Live Streaming Output – Watch the brochure being generated in real time

🎛 Multi-Model Support

GPT (Cloud-based via OpenAI API)

LLaMA (Local open-source model via Ollama)

🖥 Interactive Web Interface built using Gradio

📄 Markdown-formatted Output ready for copy, HTML conversion, or PDF export

# 🧠 How It Works

User Inputs

Company Name

Company Website URL

Preferred Model (GPT or LLaMA)

Content Collection

Fetches website content from the provided URL

AI Processing

The selected LLM analyzes the content

Synthesizes a structured marketing brochure

Live Generation

The brochure appears progressively in the browser via streaming

# 🛠 Tech Stack

Python

Gradio – Web UI

OpenAI API – GPT model access

Ollama – Local LLaMA model serving

dotenv – API key management

Requests / BeautifulSoup – Website content fetching

# ▶️ Running the Project
1️⃣ Clone the Repository
git clone https://github.com/shubhamrai1605/ai-company-brochure-generator.git
cd ai-company-brochure-generator

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Set Environment Variable

Create a .env file:

OPENAI_API_KEY=your_api_key_here

4️⃣ (Optional) Run LLaMA Locally via Ollama

Install Ollama and pull a model:

ollama pull llama3.2:1b


Make sure Ollama server is running:

ollama serve

5️⃣ Launch the App
python src/main.py


Open the local Gradio URL in your browser.
