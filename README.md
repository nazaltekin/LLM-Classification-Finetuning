# LLM Classification Finetuning

## 📋 Project Overview
This project focuses on building a **Reward Model** to predict human preferences in head-to-head battles between Large Language Models (LLMs). Using a real-world dataset from the **LMSYS Chatbot Arena**, the goal is to bridge the gap between model capability and human alignment by predicting which of two anonymous LLM responses a user will prefer.

## 🎯 Business & Research Objectives
* **Human Alignment:** Develop models that ensure AI responses resonate better with human users.
* **Bias Mitigation:** Tackle common LLM evaluation biases, including position bias (favoring the first response), verbosity bias (favoring longer answers), and self-promotion bias.
* **RLHF Optimization:** Contribute to the development of "Reward Models," a critical component in Reinforcement Learning from Human Feedback (RLHF).

## 🛠️ Methodology
1. **Exploratory Data Analysis (EDA):** Identified that simple heuristics (like "Model A always wins") are insufficient, as Model A only won ~23% of the time in this dataset.
2. **Text Preprocessing:** Tokenized and formatted complex multi-turn conversations between users and multiple anonymous LLMs.
3. **Model Development:** - Utilized a **DeBERTa-v3** base model for sequence classification to capture deep semantic nuances in language.
   - Developed a custom **Trainer** using the Hugging Face `transformers` library to fine-tune the model on preference data.
4. **Validation:** Evaluated model performance against human-labeled "winners" using cross-entropy loss and accuracy metrics.

## 🧰 Technical Skills & Tech Stack
* **Natural Language Processing (NLP):** Transformers, Tokenization, LLM Benchmarking
* **Deep Learning:** PyTorch, Hugging Face (Trainer, AutoModel), DeBERTa-v3
* **Concepts:** RLHF (Reward Modeling), Pairwise Classification, Human-in-the-loop AI
* **Tools:** Python, Pandas, Matplotlib

## 📈 Results & Key Insights
* **Semantic Awareness:** The model successfully moved beyond surface-level features (like word count) to identify semantic quality and helpfulness in responses.
* **Leaderboard Ready:** Developed a robust pipeline for Kaggle competition submission, ensuring reproducibility and scalability.
