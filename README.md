# 💼 Financial Detective: Knowledge Graph Extraction from Financial Reports

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![LangChain](https://img.shields.io/badge/LangChain-0.1+-green.svg)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-orange.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

**Transform unstructured financial documents into structured knowledge graphs using AI-powered entity and relationship extraction**

[Features](#-key-features) • [Problem Statement](#-problem-statement) • [Solution](#-solution) • [Tech Stack](#-tech-stack) • [Installation](#-installation) • [Usage](#-usage)

</div>

---

## 📋 Problem Statement

Financial annual reports contain a wealth of structured and unstructured information including:
- **Corporate entities** (companies, subsidiaries, partners)
- **Key personnel** (executives, board members, auditors)
- **Financial metrics** (revenue, growth rates, investments, percentages)
- **Business relationships** (ownership, partnerships, operations, risks)
- **Geographic and operational data**

**The Challenge:**
- Extracting and structuring this information manually is time-consuming and error-prone
- Traditional text processing fails to capture semantic relationships between entities
- Financial numbers are often disconnected from their contextual entities
- No automated way to visualize complex corporate structures and relationships

**The Need:**
A system that can automatically:
1. Extract entities and relationships from unstructured financial documents
2. Link financial numbers to their relevant entities
3. Create visual knowledge graphs for better understanding
4. Enable querying and analysis of corporate structures

---

## 🎯 Solution

**Financial Detective** is an AI-powered knowledge graph extraction system that:

1. **Processes PDF Documents**: Extracts text and numerical data from financial reports using advanced PDF parsing
2. **AI-Powered Extraction**: Uses Large Language Models (LLMs) via LangChain's `LLMGraphTransformer` to identify entities and relationships
3. **Dual Graph System**: 
   - **Main Knowledge Graph**: Captures entities (companies, people, products) and their relationships
   - **Financial Numbers Graph**: Specifically links financial metrics to entities with semantic relationships
4. **Visualization**: Generates interactive and static graph visualizations for analysis
5. **Structured Output**: Exports graphs in multiple formats (JSON, PNG, HTML)

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    FINANCIAL DETECTIVE SYSTEM                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │  1. PDF Document Processing              │
        │     • pdfplumber (numbers/tables)       │
        │     • PyPDF2 (text extraction)         │
        │     • Text chunking & preprocessing     │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │  2. Financial Number Extraction         │
        │     • Regex-based pattern matching      │
        │     • Currency amounts, percentages     │
        │     • Context extraction                │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │  3. LLM-Powered Knowledge Extraction    │
        │     • OpenAI GPT-4o-mini                │
        │     • LLMGraphTransformer                │
        │     • Entity & Relationship Extraction   │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │  4. Graph Construction                  │
        │     • NetworkX graph creation          │
        │     • Node & edge annotation            │
        │     • Relationship linking              │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │  5. Financial Graph Enhancement          │
        │     • LLM-based relationship linking    │
        │     • Context-based matching            │
        │     • Financial metric association     │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │  6. Visualization & Export               │
        │     • NetworkX static graphs (PNG)      │
        │     • Interactive HTML graphs           │
        │     • JSON data export                 │
        └─────────────────────────────────────────┘
```

### Workflow Diagram

```
PDF Document
    │
    ├─→ Text Extraction (pdfplumber/PyPDF2)
    │       │
    │       ├─→ Raw Text
    │       │       │
    │       │       └─→ LLMGraphTransformer
    │       │               │
    │       │               ├─→ Entities (Nodes)
    │       │               │   • Companies
    │       │               │   • People
    │       │               │   • Products
    │       │               │   • Geography
    │       │               │
    │       │               └─→ Relationships (Edges)
    │       │                   • OWNS, EMPLOYS
    │       │                   • OPERATES_IN, PARTNERS_WITH
    │       │                   • MANAGES, SELLS, PRODUCES
    │       │
    │       └─→ Financial Number Extraction
    │               │
    │               ├─→ Amounts (Revenue, EBITDA, etc.)
    │               ├─→ Percentages (Growth, Market Share)
    │               └─→ Context Matching
    │                       │
    │                       └─→ LLM Relationship Linking
    │                               │
    │                               └─→ Financial Graph
    │
    └─→ Knowledge Graph Construction
            │
            ├─→ Main Graph (Entities + Relationships)
            └─→ Financial Graph (Entities + Financial Metrics)
                    │
                    └─→ Visualization (PNG/HTML/JSON)
```

---

## ✨ Key Features

- 🔍 **Intelligent Entity Extraction**: Automatically identifies companies, people, products, and geographic entities
- 🔗 **Relationship Discovery**: Extracts semantic relationships (ownership, employment, partnerships, operations)
- 💰 **Financial Data Linking**: Connects financial numbers to entities with context-aware relationships
- 📊 **Dual Graph System**: Separate graphs for general knowledge and financial metrics
- 🎨 **Rich Visualizations**: Static PNG graphs and interactive HTML visualizations
- 🤖 **LLM-Powered**: Uses OpenAI GPT-4o-mini for high-quality extraction
- 📁 **Multiple Export Formats**: JSON, PNG, HTML outputs
- 🛠️ **Robust Error Handling**: Graceful fallbacks and comprehensive error messages

---

## 📊 Output

The system generates two main knowledge graphs that visualize the extracted information:

### Main Knowledge Graph

This graph shows the overall structure of entities and their relationships extracted from the financial document.

<div align="center">

![Main Knowledge Graph](./financial_detective/outputs/graph_llmtransformer.png)

*Figure 1: Main Knowledge Graph showing entities (companies, people, products) and their relationships*

</div>

**What it shows:**
- **Nodes (Entities)**: Companies, People, Products, Geography, Risks
- **Edges (Relationships)**: Employment, Ownership, Operations, Partnerships, Management
- **Color Coding**: Different node types are color-coded for easy identification

### Financial Numbers Graph

This specialized graph focuses on financial metrics and their relationships to entities.

<div align="center">

![Financial Numbers Graph](./financial_detective/outputs/graph_financial_numbers.png)

*Figure 2: Financial Numbers Graph linking financial metrics to entities with semantic relationships*

</div>

**What it shows:**
- **Nodes**: Entities + Financial Metrics (revenue amounts, growth percentages, investments)
- **Edges**: Financial relationships (HAS_REVENUE, HAS_GROWTH, HAS_INVESTMENT, HAS_EBITDA, etc.)
- **Context-Aware Linking**: Financial numbers are intelligently linked to their relevant entities

---

## 🛠️ Tech Stack

### Core Technologies
- **Python 3.8+**: Primary programming language
- **Jupyter Notebook**: Interactive development and execution environment

### AI & NLP
- **LangChain**: Framework for LLM applications
  - `langchain-experimental`: LLMGraphTransformer for knowledge graph extraction
  - `langchain-openai`: OpenAI integration
  - `langchain-core`: Core LangChain components
- **OpenAI GPT-4o-mini**: Large Language Model for entity and relationship extraction

### Data Processing
- **pdfplumber**: Advanced PDF parsing for tables and numbers
- **PyPDF2**: PDF text extraction
- **Pydantic**: Data validation and schema definition

### Graph & Visualization
- **NetworkX**: Graph data structure and algorithms
- **Matplotlib**: Static graph visualization
- **Pyvis**: Interactive HTML graph generation

### Utilities
- **python-dotenv**: Environment variable management
- **Pathlib**: Modern file path handling
- **JSON**: Data serialization

---

## 🧠 Key Concepts

### 1. **Knowledge Graph Extraction**
   - **Definition**: Process of converting unstructured text into structured graph format with nodes (entities) and edges (relationships)
   - **Implementation**: Uses LLMGraphTransformer which leverages LLMs to understand context and extract semantic relationships

### 2. **Entity Recognition**
   - **Node Types**: Company, Subsidiary, Person, Product, Geography, Risk, DollarAmount, Percentage
   - **Extraction Method**: LLM analyzes text and identifies entities based on defined schemas

### 3. **Relationship Extraction**
   - **Relationship Types**: OWNS, EMPLOYS, OPERATES_IN, PARTNERS_WITH, MANAGES, SELLS, PRODUCES, etc.
   - **Context-Aware**: LLM understands semantic context to determine relationship types

### 4. **Financial Number Extraction**
   - **Pattern Matching**: Regex-based extraction of currency amounts and percentages
   - **Context Linking**: Associates financial numbers with entities using:
     - LLM-based semantic understanding
     - Context-based proximity matching
   - **Relationship Types**: HAS_REVENUE, HAS_GROWTH, HAS_INVESTMENT, HAS_EBITDA, etc.

### 5. **Graph Construction**
   - **NetworkX**: Python library for creating and manipulating graphs
   - **Node Attributes**: Type, label, color coding
   - **Edge Attributes**: Relationship type, confidence scores

### 6. **LLM Function Calling**
   - **Concept**: LLMs can generate structured output conforming to schemas
   - **Benefit**: More reliable extraction compared to string parsing
   - **Implementation**: OpenAI's function calling capability

### 7. **Dual Graph Architecture**
   - **Main Graph**: General knowledge about entities and relationships
   - **Financial Graph**: Specialized graph focusing on financial metrics and their relationships to entities

---

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- OpenAI API key (for LLM functionality)
- Jupyter Notebook or JupyterLab

### Setup Steps

1. **Clone or download the repository**
   ```bash
   cd FINANCIAL-DETECTIVE
   ```

2. **Install required packages**
   ```bash
   pip install langchain langchain-experimental langchain-openai langchain-core
   pip install pdfplumber PyPDF2
   pip install networkx matplotlib pyvis
   pip install python-dotenv pydantic
   ```

3. **Set up environment variables**
   Create a `.env` file in the project root:
   ```env
   OPENAI_API_KEY=your-api-key-here
   ```

   Or set it directly in the notebook configuration cell.

4. **Open the notebook**
   ```bash
   jupyter notebook finDetectiveGraphRAG.ipynb
   ```

---

## 🚀 Usage

### Basic Workflow

1. **Configure LLM Settings** (Cell 3)
   - Set `LLM_PROVIDER = "openai"`
   - Set `OPENAI_API_KEY` or use environment variable
   - Choose model (default: `gpt-4o-mini`)

2. **Run Setup Cells**
   - Cell 1: Import libraries
   - Cell 5: Create directory structure
   - Cell 6: Download PDF (or use existing)
   - Cell 8: Extract text from PDF

3. **Extract Knowledge Graph**
   - Cell 16: Import LangChain components
   - Cell 17: Initialize LLM
   - Cell 20: Define node and relationship schemas
   - Cell 22: Initialize LLMGraphTransformer
   - Cell 24: Extract knowledge graph from text

4. **Visualize Results**
   - Cell 25: Visualize main knowledge graph (saves PNG)
   - Cell 27: Extract and visualize financial numbers graph (saves PNG)

5. **View Outputs**
   - Check `financial_detective/outputs/` directory for:
     - `graph_llmtransformer.png`: Main knowledge graph
     - `graph_financial_numbers.png`: Financial numbers graph
     - `graph_llmtransformer.json`: Graph data in JSON format

### Customization

**Modify Entity Types** (Cell 20):
```python
allowed_node_types = [
    "Company", "Subsidiary", "DollarAmount", "Percentage", 
    "Risk", "Person", "Product", "Geography"
]
```

**Modify Relationship Types** (Cell 20):
```python
allowed_rel_types = [
    "OWNS", "SUBSIDIARY_OF", "ACQUIRED", "INVESTED_IN", 
    "PARTNERS_WITH", "OPERATES_IN", "COMPETES_WITH", ...
]
```

**Change PDF Pages** (Cell 8):
```python
raw_text = extract_text_from_pages(PDF_PATH, pages=[40, 41, 42, 43, 44])
```

---

## 📊 Example Output

### Main Knowledge Graph
- **Nodes**: Companies, People, Products, Geography
- **Edges**: Employment, Ownership, Operations, Partnerships
- **Visualization**: Color-coded nodes with labeled relationships

### Financial Numbers Graph
- **Nodes**: Entities + Financial Metrics (amounts, percentages)
- **Edges**: HAS_REVENUE, HAS_GROWTH, HAS_INVESTMENT, etc.
- **Visualization**: Separate graph focusing on financial relationships

### Sample Entities Extracted
- Reliance Industries Limited
- Key executives (Nikhil R. Meswani, Isha M. Ambani, etc.)
- Subsidiaries (Jio Platforms Limited, Reliance Foundation)
- Auditors and partners

### Sample Relationships
- `Reliance Industries Limited --[EMPLOYS]--> Nikhil R. Meswani`
- `Company --[HAS_REVENUE]--> $50B`
- `Company --[HAS_GROWTH]--> 25%`

---

## 📁 Project Structure

```
FINANCIAL-DETECTIVE/
│
├── finDetectiveGraphRAG.ipynb    # Main notebook
├── README.md                       # This file
│
└── financial_detective/
    ├── data/
    │   └── reliance_annual_report.pdf
    ├── cache/
    │   └── pages_41_42.txt
    └── outputs/
        ├── graph_llmtransformer.png
        ├── graph_financial_numbers.png
        ├── graph_llmtransformer.json
        └── graph_interactive.html
```

## 🎓 Learning Outcomes

This project demonstrates:

1. **LLM Integration**: Using OpenAI APIs for structured data extraction
2. **Knowledge Graph Construction**: Building graph data structures from unstructured text
3. **PDF Processing**: Advanced text and number extraction from PDFs
4. **Graph Visualization**: Creating meaningful visualizations of complex relationships
5. **LangChain Framework**: Leveraging LangChain for LLM applications
6. **Error Handling**: Robust error handling and fallback mechanisms
7. **Data Pipeline Design**: End-to-end data processing pipeline

---

## 📝 License

This project is open source and available under the MIT License.

---

## 👤 Author

**Financial Detective Project**
- Portfolio project demonstrating AI-powered knowledge graph extraction
- Built with LangChain, OpenAI, and NetworkX

---

## 🙏 Acknowledgments

- **LangChain**: For the excellent LLMGraphTransformer framework
- **OpenAI**: For powerful LLM capabilities
- **NetworkX**: For graph data structures and algorithms
- **pdfplumber**: For advanced PDF parsing

---

<div align="center">

**Built with ❤️ using Python, LangChain, and OpenAI**

[⬆ Back to Top](#-financial-detective-knowledge-graph-extraction-from-financial-reports)

</div>

