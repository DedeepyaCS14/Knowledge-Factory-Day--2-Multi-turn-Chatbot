# Knowledge-Factory-Day--2-Multi-turn-Chatbot
# 🤖 Python Chatbot using Groq API

A simple, interactive, command-line chatbot built using Python and the Groq API. It uses the `openai/gpt-oss-120b` model to generate intelligent responses and answer Python-related questions.

## 🚀 Features

- **AI-Powered Responses:** Uses Groq's `openai/gpt-oss-120b` model.
- **Interactive Chat:** Allows users to communicate with the chatbot continuously.
- **Python Assistant:** Configured to act as a patient Python assistant.
- **Environment Variables:** Securely loads API credentials using `python-dotenv`.
- **Customizable Parameters:** Supports temperature, top-p, and maximum token settings.
- **Exit Option:** Type `exit` to terminate the chatbot.

## 🛠️ Technologies Used

- Python
- Groq API
- Groq Python SDK
- python-dotenv
- GPT-OSS-120B

## 📁 Project Structure

```text
groq-chatbot/
│
├── chatbot.py          # Main chatbot application
├── .env                # Stores API key
├── .gitignore          # Excludes sensitive files
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd groq-chatbot
```

### 3. Install Dependencies

```bash
pip install groq python-dotenv
```

Alternatively, install using the requirements file:

```bash
pip install -r requirements.txt
```

### 4. Configure Your Groq API Key

- Visit [Groq Console](https://console.groq.com/).
- Create an account and generate an API key.
- Create a `.env` file in your project directory.
- Add your API key:

```env
GROQ_API_KEY=your_groq_api_key
```

**Important:** Never share your API key or upload your `.env` file to GitHub.

### 5. Run the Chatbot

```bash
python chatbot.py
```

## 💬 Example Interaction

```text
User: What is Python?

Assistant: Python is a high-level, interpreted programming
language known for its simple syntax and readability.

User: What is a variable in Python?

Assistant: A variable is a named reference used to store
data values in a program.

User: exit
```

## 🧠 Model Configuration

The chatbot uses the following configuration:

| Parameter | Value | Description |
|---|---|---|
| Model | openai/gpt-oss-120b | Language model used |
| max_tokens | 100 | Maximum response token limit |
| temperature | 0.7 | Controls response randomness |
| top_p | 0.9 | Controls nucleus sampling |
| System Prompt | Python Assistant | Defines chatbot behavior |

## 📦 Requirements

Create a `requirements.txt` file containing:

```text
groq
python-dotenv
```

## 🔒 .gitignore

Add the following to your `.gitignore` file:

```text
.env
__pycache__/
*.pyc
.venv/
venv/
```

## 🔮 Future Improvements

- Maintain conversation history for multi-turn conversations.
- Add streaming responses for real-time output.
- Implement error handling for API failures.
- Add support for multiple AI models.
- Build a graphical user interface using Streamlit.
- Allow users to customize chatbot behavior.

## 👩‍💻 Author

**Akula Dedeepya**

GitHub: [Deepu8238](https://github.com/Deepu8238)

---

⭐ If you find this project useful, consider giving it a star!
