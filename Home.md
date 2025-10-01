# AI Pulse Wiki

## Overview
AI Pulse is an intelligent chatbot assistant built with PyTorch and NLTK that uses neural networks for intent classification and natural language processing.

## Table of Contents
1. [Architecture](#architecture)
2. [Installation Guide](#installation-guide)
3. [Usage Instructions](#usage-instructions)
4. [Customization](#customization)
5. [Training Process](#training-process)
6. [Troubleshooting](#troubleshooting)

## Architecture

### Core Components

#### 1. ChatbotModel (Neural Network)
- **3-Layer Feedforward Network**:
  - Input Layer: Vocabulary size (65 features)
  - Hidden Layer 1: 128 neurons with ReLU activation
  - Hidden Layer 2: 64 neurons with ReLU activation  
  - Output Layer: Number of intents (6 classes)
- **Regularization**: Dropout (0.5) to prevent overfitting
- **Activation**: ReLU for hidden layers

#### 2. ChatbotAssistant (Main Class)
- **Text Processing**: Tokenization and lemmatization using NLTK
- **Feature Extraction**: Bag-of-words representation
- **Intent Classification**: Neural network prediction
- **Response Management**: Dynamic response selection

#### 3. Data Flow
```
User Input → Tokenize → Lemmatize → Bag-of-Words → Neural Network → Intent Classification → Response Generation
```

## Installation Guide

### Prerequisites
- Python 3.7+
- pip package manager
- 1GB+ free disk space

### Step-by-Step Installation

1. **Clone Repository**
   ```bash
   git clone https://github.com/Mualaadin/AI-Pulse.git
   cd AI-Pulse
   ```

2. **Install Dependencies**
   ```bash
   pip install torch nltk numpy
   ```

3. **Verify Installation**
   ```bash
   python -c "import torch, nltk, numpy; print('All dependencies installed successfully!')"
   ```

### File Structure
```
AI-Pulse/
├── main.py              # Main application entry point
├── intents.json         # Intent definitions and training data
├── chatbot_model.pth    # Trained PyTorch model weights
├── dimensions.json      # Model configuration and vocabulary
└── README.md           # Project documentation
```

## Usage Instructions

### Running the Chatbot

1. **Using Pre-trained Model** (Recommended for first-time users)
   ```bash
   python main.py
   ```

2. **Training New Model** (For customization)
   - Uncomment the training section in `main.py`
   - Run: `python main.py`

### Interactive Session Example
```
AI Pulse is ready! Type '/quit' to exit.
You: Hello
AI Pulse: Hello! I'm AI Pulse, how can I help you today?
You: What's your name?
AI Pulse: I'm AI Pulse, your friendly chatbot assistant!
You: What are my stocks?
AI Pulse: Here are your stocks!
Your stocks: AAPL, META, NVDA
You: /quit
```

### Available Intents
- **greeting**: Handle hello, hi, greetings
- **goodbye**: Handle exit conversations
- **programming**: Explain programming concepts
- **resource**: Suggest learning resources
- **stocks**: Display stock portfolio (demo function)
- **name**: Identify the chatbot

## Customization

### Adding New Intents

1. **Edit `intents.json`**:
   ```json
   {
     "tag": "weather",
     "patterns": [
       "What's the weather?",
       "Is it raining?",
       "Weather forecast"
     ],
     "responses": [
       "I can't check weather right now.",
       "You should check a weather app!"
     ]
   }
   ```

2. **Retrain the Model**:
   - Uncomment training section in `main.py`
   - Run the application

### Adding Custom Functions

1. **Define Function in `main.py`**:
   ```python
   def get_weather():
       print("Weather function triggered!")
       # Add your weather API logic here
   ```

2. **Map to Intent**:
   ```python
   assistant = ChatbotAssistant(INTENTS_FILE, {
       'stocks': get_stocks,
       'weather': get_weather
   })
   ```

### Model Parameters Tuning

**In `train_model()` method**:
- `epochs`: Increase for better accuracy (100-500)
- `lr`: Learning rate (0.001 recommended)
- `batch_size`: Training batch size (8 default)

## Training Process

### Data Preparation
1. **Tokenization**: Split text into words using NLTK
2. **Lemmatization**: Reduce words to base forms (e.g., "running" → "run")
3. **Vocabulary Building**: Create unique word list from all patterns
4. **Bag-of-Words**: Convert text to binary feature vectors

