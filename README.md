# Unilog Data Enrichment Pipeline 🚀

A Python-based data engineering pipeline built for the **Unilog Hackathon**. This project transforms messy, unstructured industrial product descriptions into clean, rule-compliant catalog formats (Invoice, Mobile, and Web) using automated extraction and strict formatting engines.

## 📌 Project Overview
Industrial distributors often receive cryptic product descriptions (e.g., `DCB518ASTS06G Diablo 1/2"x18" - Sanding Belt 6pc`) with missing or inconsistent fields. 

This pipeline acts as the missing link: it ingests raw supplier data, parses key attributes (MPN, Brand, Item Type, Dimensions), and reconstructs them into strictly governed formats required for e-commerce, ERP systems, and mobile apps.

## ✨ Key Features
* **Heuristic Extraction Engine:** Intelligently splits and parses unstructured text using hyphen-positioning and regex to extract Brands, MPNs, and Sizes without relying on fragile APIs.
* **Master Validation:** Designed to cross-reference extracted brands against the official Unilog Master Brand List to ensure data hygiene.
* **Strict Formatting Compliance:** Automatically generates three distinct outputs per item:
  * **Invoice Description:** Strictly capped at 40 characters, ALL CAPS, omitting non-essential words to fit accounting layouts.
  * **Mobile Description:** Formatted in comma-separated Title Case (60-80 chars).
  * **Product Title:** Structured e-commerce naming convention (Brand + MPN + Item Type + Attributes).
* **Batch Processing:** Capable of processing 1,000+ rows instantly and outputting a clean, structured CSV.
* **Interactive Frontend UI:** Includes a dynamic web app built with Gradio for real-time testing of single strings.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Libraries:** `pandas`, `re` (Regex), `gradio` (for Web UI)
* **Environment:** Designed for Google Colab / Jupyter Notebooks

## 🚀 How It Works

### 1. Batch Processing
The main script loads the messy `Sample-1000_Items.csv` dataset, passes it through the extraction and formatting functions, and outputs a fully enriched `Unilog_Enriched_Final_Output.csv` file.

### 2. Interactive Web UI (Gradio)
The project includes a Gradio interface. When run, it launches a web app where a user can type a raw product description and instantly view the generated Invoice Description, Mobile Description, and Product Title.

## 📊 Sample Output Transformation

| Raw Input Description | Enriched Invoice Description (<= 40 Chars) |
| :--- | :--- |
| `1x6-16' Mahogany Sq Edge - Vintage Azek PVC Decking` | `VINTAGE AZEK PVC MAHOGANY SQ EDGE DECKIN` |
| `S4717 6W Incan Cand 27k 2pk` | `6W INCAN CAND 27K 2PK` |
| `C7CDAAS4PW3 Café Drip Coffee Maker MW` | `CAFÉ DRIP COFFEE MAKER MW` |

## 🏆 Hackathon Context
This repository was developed for the **Unilog Product Data Enrichment Challenge**. It specifically tackles the requirements to normalize strings, adhere to strict character/casing limitations laid out in the `UNILOG_INTERNAL_CONTENT_GUIDELINES`, and prepare scalable catalog data.
