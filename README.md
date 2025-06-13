# Invoice-extractor-bot-llm

### 📄 Project Description

Welcome to the Invoice Extractor Bot, a Streamlit application designed for invoice data extraction utilizing OpenAI's API. This versatile tool offers two distinct output models for enhanced flexibility and accuracy in extracting invoice data.

### 🎯 Purpose and Achievement

In response to the growing demand for data extraction solutions leveraging Large Language Models (LLM), this project aims to streamline the process of extracting relevant information from invoices.

### 🚀 Setup and Installation

To set up the project, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd invoice-extractor-bot-llm
   ```

2. **Install dependencies:**
   Ensure you have Python installed, then run:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application:**
   Start the Streamlit app with:
   ```bash
   streamlit run main.py
   ```

### 🛠 Key Files

- `main.py`: The main entry point for the Streamlit application.
- `extracter_agent.py`: Contains the logic for extracting data from invoices.
- `utils.py`: Utility functions used throughout the project.
- `requirements.txt`: Lists the required Python packages for the project.

### 📄 Invoice Files

The project includes sample invoice files located in the `Invoice` directory for testing and demonstration purposes.

### 💡 Usage

1. Open the Streamlit app in your web browser.
2. Enter your OpenAI API key in the sidebar.
3. Upload an invoice file to extract data.

### 📜 License

This project is licensed under the MIT License. See the LICENSE file for more details.
