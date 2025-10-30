# 🧠 GeoInsight Data Processing with PySpark

### **Capstone Project — Data Processing and ETL Pipeline**

This project builds an **end-to-end data processing pipeline** using **PySpark**, designed to transform large-scale Google Maps review data into analytics-ready tables.  
It simulates a real-world business scenario for **GeoInsight Analytics**, a consultancy specializing in **location intelligence** and **consumer sentiment analytics**.

---

## 🚀 Project Overview

**Goal:**  
To extract, clean, transform, and store Google Maps review and business metadata into a **star schema** that supports advanced analytics and sentiment insights.

**Key Outcomes:**

- Create dimension and fact tables for analytics (`dim_user`, `dim_business`, `dim_date`, `fact_review`)
- Add sentiment analysis scores using NLTK’s VADER sentiment model
- Save final structured data in **Parquet format** for efficiency and scalability

---

## 🧩 Architecture & Workflow

1. **Extract Phase**

   - Scrapes data links from the [Google Local Dataset](https://mcauleylab.ucsd.edu/public_datasets/gdrive/googlelocal/)
   - Downloads compressed `.gz` files for selected U.S. states (e.g., Alaska, Delaware, Arkansas)
   - Decompresses and extracts `.json` data into a raw folder

2. **Transform Phase (PySpark)**

   - Reads JSON files and parses metadata and review data
   - Creates **dimension tables**:
     - `dim_user`: Unique users with surrogate keys
     - `dim_business`: Business metadata (name, category, coordinates, etc.)
     - `dim_date`: Extracted date and time features
   - Creates **fact table**:
     - `fact_review`: Links users, businesses, and reviews

3. **Enrichment Phase**

   - Applies **VADER Sentiment Analysis** (NLTK) to review text
   - Computes average sentiment and ratings per business

4. **Load Phase**
   - Stores cleaned and transformed data in `data/processed/` as **Parquet files**

---

## 🏗️ Folder Structure

project_root/
│
├── data/
│ ├── raw/ # Extracted JSON files
│ └── processed/ # Final parquet files
│
├── notebooks/ or scripts/ # Your PySpark processing code
│
├── config.yaml # Database + folder configuration (keep private)
├── config.yaml.example # Safe public template
├── requirements.txt # Python dependencies
├── .gitignore
└── README.md

---

## ⚙️ Technologies Used

| Tool                                         | Purpose                               |
| -------------------------------------------- | ------------------------------------- |
| **PySpark**                                  | Distributed data processing           |
| **Python (Pandas, Requests, BeautifulSoup)** | Data extraction and web scraping      |
| **NLTK (VADER)**                             | Sentiment analysis                    |
| **PostgreSQL + SQLAlchemy**                  | Optional data storage                 |
| **Parquet Format**                           | Efficient analytics-ready data format |
| **YAML Config**                              | Environment and storage configuration |

---

## 🔧 Setup & Installation

1. **Clone the Repository**

   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>

   ```

2. **Create Conda Environment**

conda create -n noir_bank python=3.12
conda activate noir_bank

3. **Install Requirements**

pip install -r requirements.txt

4. **Set up Configuration**

Copy the example config file and update credentials if needed:

cp config.yaml.example config.yaml

config.yaml

- database:
- host: host.docker.internal
  port: 5432
  dbname: google_review_dw
  user: postgres
  password: postgres1234

storage:
raw: "./data/raw"
processed: "./data/processed"
