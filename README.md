# AI_lawyer_chatbot
⚖️ AI Lawyer Chatbot (Indian Legal Assistant)
A Flask-based AI chatbot that provides legal guidance based on Indian law using the Groq LLM (LLaMA 3.3 70B).
It strictly answers only legal-related queries and responds in a formal legal tone with proper law citations.

🚀 Features


⚖️ Answers only law-related questions


🇮🇳 Focused on Indian legal system


📜 Provides:


Legal summaries


Law citations (Acts, Sections, Articles)


Explanations


Practical legal steps




🧠 Powered by Groq (LLaMA 3.3 70B)


📝 Logs all conversations


📧 Sends chat logs via email when user exits (bye)


🚫 Rejects non-legal questions politely



🏗️ Project Structure
ai-lawyer-chatbot/│├── app.py                     # Main Flask application├── templates/│   └── index.html            # Frontend UI│├── logs/│   └── AI_lawyer_chat.log    # Chat logs│├── README.md└── requirements.txt

⚙️ Installation
1️⃣ Clone the repository
git clone https://github.com/your-username/ai-lawyer-chatbot.gitcd ai-lawyer-chatbot
2️⃣ Install dependencies
pip install -r requirements.txt
Or install manually:
pip install flask groq mailersend

🔑 API Setup
Groq API


Get API key from: https://console.groq.com/


Replace in code:


client = Groq(api_key="YOUR_GROQ_API_KEY")
MailerSend API


Get API key from: https://www.mailersend.com/


Replace in code:


ms = MailerSendClient(api_key="YOUR_MAILERSEND_API_KEY")

▶️ Run the Application
python app.py
Open in browser:
http://127.0.0.1:5000

💬 How It Works


User sends a legal query


AI processes it using Groq LLM


Response includes:


Legal summary


Relevant law citations


Explanation


Practical steps




Chat is logged in logs/AI_lawyer_chat.log


When user types "bye":


Chat logs are emailed automatically





⚠️ Important Notes


❌ Do NOT expose API keys publicly (use .env in production)


⚠️ This chatbot provides informational legal guidance only


👨‍⚖️ Not a substitute for a professional lawyer



💡 Future Improvements


🔐 Add user authentication


🌐 Multi-language support (Kannada, Hindi, etc.)


📱 Mobile-friendly UI


🔊 Text-to-Speech (TTS)


📊 Chat history dashboard


☁️ Deploy on cloud (Render / AWS)



🛠️ Tech Stack


Python


Flask


Groq API (LLaMA 3.3 70B)


MailerSend API


HTML / CSS / JavaScript



🤝 Contributing
Pull requests are welcome. For major changes, open an issue first.

📜 License
This project is licensed under the MIT License.

👨‍💻 Author
Moksha.s Aradhya



