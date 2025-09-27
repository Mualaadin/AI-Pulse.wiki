# Welcome to the AI Pulse Chatbot wiki! This guide helps you set up, train, customize, and extend the chatbot.


# Project Structure
```
chatbot/
├── chatbot/              # Core modules
│   ├── __init__.py
│   ├── model.py          # Neural network definition
│   ├── data_processor.py # Text preprocessing & intent parsing
│   ├── assistant.py      # Main chatbot logic
│   └── utils.py          # Custom action functions
├── intents.json          # Training data (patterns & responses)
├── train.py              # Model training script
├── chat.py               # Interactive chat interface
├── requirements.txt      # Dependencies
└── README.md             # Quick start guide
```

---

## ⚙️ Installation

1. **Clone the repo**
   ```bash
   git clone https://github.com/your-username/ai-pulse-chatbot.git
   cd ai-pulse-chatbot
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

> 💡 **Note**: NLTK data (`punkt`, `wordnet`) is downloaded automatically on first run.

---

## 🧠 Training the Model

1. **Prepare `intents.json`**  
   Define your intents with `tag`, `patterns`, and `responses`:
   ```json
   {
     "intents": [
       {
         "tag": "greeting",
         "patterns": ["Hi", "Hello", "Hey"],
         "responses": ["Hello!", "Hi there!"]
       }
     ]
   }
   ```

2. **Train the model**
   ```bash
   python train.py
   ```
   - Outputs: `chatbot_model.pth` (weights) and `dimensions.json` (model config)
   - Default: 200 epochs, learning rate = 0.001

---

## 💬 Running the Chatbot

Start the interactive CLI:
```bash
python chat.py
```
- Type `/quit` to exit
- The bot loads pre-trained weights and responds based on intent classification

---

## 🛠️ Adding Custom Functions

Map intent tags to Python functions:

1. **Define a function** in `chatbot/utils.py`:
   ```python
   def get_weather():
       print("🌤️ Current weather: Sunny, 24°C")
   ```

2. **Register it** in `chat.py` or `train.py`:
   ```python
   from chatbot.utils import get_weather

   assistant = ChatbotAssistant(
       'intents.json',
       function_mappings={'weather': get_weather}  # 'weather' = intent tag
   )
   ```

> When the user triggers the `weather` intent, `get_weather()` executes before the response is shown.

---

## 📦 Dependencies

- **Python 3.8+**
- `torch >= 2.0`
- `nltk >= 3.8`
- `numpy >= 1.21`

See [`requirements.txt`](https://github.com/your-username/ai-pulse-chatbot/blob/main/requirements.txt) for exact versions.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request


> 💡 **Tip**: For production use, consider replacing the bag-of-words approach with embeddings (e.g., BERT) for better accuracy.