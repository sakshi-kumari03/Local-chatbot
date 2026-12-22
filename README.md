# 🤖 Local Chatbot – LLM Engineering

A Python-based chatbot project exploring Large Language Models (LLMs) and document-based question answering. This project demonstrates the fundamentals of building an AI-powered chatbot using Python, language models, and text-based data.

## 📌 Project Overview

Local Chatbot is an LLM engineering project developed to explore how AI-powered chatbots can interact with textual information and generate relevant responses to user queries.

The project uses a text document (`hamlet.txt`) as its data source and a Jupyter Notebook (`chatbot.ipynb`) for implementing and experimenting with the chatbot workflow.

## ✨ Key Components

- **Chatbot Implementation:** Explore chatbot development using Python and LLM-based techniques.
- **Text-Based Data:** Uses `hamlet.txt` as the source document for experimentation.
- **Jupyter Notebook:** Provides an interactive environment for writing, testing, and executing the implementation.
- **Dependency Management:** Uses `requirements.txt` to manage Python libraries required by the project.
- **Local Development:** Maintains a separate Python virtual environment for dependency isolation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Jupyter Notebook | Interactive development |
| Large Language Models (LLMs) | Language understanding and response generation |
| Text Files | Source data |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
Local-chatbot/
│
├── chatbot.ipynb       # Chatbot implementation
├── hamlet.txt          # Text document / source data
├── requirements.txt    # Python dependencies
├── .gitignore          # Files excluded from Git
└── README.md           # Project documentation
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/sakshi-kumari03/Local-chatbot.git
```

### 2. Navigate to the Project Directory

```bash
cd Local-chatbot
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `chatbot.ipynb` and execute the cells sequentially.

## 🔐 Environment Variables

If the project requires API keys, store them in a `.env` file instead of hardcoding them in the notebook.

Example:

```env
GOOGLE_API_KEY=your_api_key_here
```

Never upload your `.env` file or expose API keys in public repositories.

## 📚 Learning Outcomes

Through this project, I explored:

- Fundamentals of Large Language Models.
- Building chatbot applications using Python.
- Working with text-based data.
- Managing Python dependencies and virtual environments.
- Using Jupyter Notebook for AI/ML experimentation.
- Understanding the development workflow of LLM-based applications.

## 🚀 Future Improvements

- Implement document-based question answering.
- Explore Retrieval-Augmented Generation (RAG).
- Improve response relevance and accuracy.
- Support multiple text documents.
- Add conversation history and context retention.

## 👩‍💻 Author

**Sakshi Singh**

GitHub: [@sakshi-kumari03](https://github.com/sakshi-kumari03)

**Project Repository:** [Local Chatbot](https://github.com/sakshi-kumari03/Local-chatbot)

---

⭐ If you find this project interesting, consider giving the repository a star!
