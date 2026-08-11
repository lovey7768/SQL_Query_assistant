# SQL Query Assistant

An interactive Natural Language to SQL interface built using **LangChain** and **Ollama**. This notebook allows users to query a local SQLite database using plain English.

---

## 🛠️ Features

* **Local LLM Execution**: Powered by `codellama` running via an **Ollama** background server.
* **Database Integration**: Connects seamlessly to a SQLite database (`sales.db`) via `SQLDatabase`.
* **Natural Language Processing**: Translates user questions directly into executable SQL queries using LangChain's `SQLDatabaseChain`.
* **Interactive CLI Loop**: Allows continuous natural language querying in real time.

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Google Colab or a local Python 3.10+ environment ready.

### Installation

1. **Install Python Packages**
   ```bash
   pip install langchain-community ollama langchain-experimental langchain-ollama
