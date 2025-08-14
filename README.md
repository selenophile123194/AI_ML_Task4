# Task: General Health Chatbot

## 📌 Objective
The aim of this task is to build an AI-powered chatbot capable of providing general health-related information and guidance based on user queries.  
The chatbot is designed to assist users with basic health tips, lifestyle suggestions, and preventive care information.

---

## 📂 Dataset / Knowledge Base
- **Type:** Custom-created knowledge base + public health resources
- **Sources:**
  - World Health Organization (WHO) guidelines
  - U.S. Centers for Disease Control and Prevention (CDC) health tips
  - Common health-related Q&A collected from public datasets
- **Data Format:** JSON / CSV containing intent-response pairs
- **Example Intents:**
  - Greetings
  - Exercise tips
  - Healthy diet suggestions
  - Preventive care measures
  - Common illness FAQs

---

## 🛠 Steps Performed
1. **Data Collection & Preparation**  
   - Compiled FAQs from trusted health organizations  
   - Organized data into intents and responses format

2. **Model Design**  
   - Used **NLTK** & **Scikit-learn** for Natural Language Processing (NLP)  
   - Tokenized, stemmed, and vectorized input text  
   - Applied machine learning classification for intent detection

3. **Bot Implementation**  
   - Used **Flask** for creating a simple API interface  
   - Integrated chatbot logic into a web or terminal interface  
   - Added fallback responses for unrecognized queries

4. **Testing & Optimization**  
   - Tested with different user queries  
   - Improved accuracy by refining training data and intents

---

## 📊 Key Features
- Understands and responds to basic health queries
- Lightweight and can run locally
- Modular code for easy addition of new intents
- Uses rule-based + ML-based approach for better accuracy

---

## 📷 System Workflow
```plaintext
User Query → NLP Processing → Intent Detection → Response Generation → Output
