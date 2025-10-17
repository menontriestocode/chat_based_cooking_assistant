# Chat-Based Cooking Assistant

This project implements an intelligent, conversational cooking assistant capable of generating and simplifying recipes based on user inputs.  
It leverages a large language model (LLM) fine-tuned on the **RecipeNLG dataset** and provides an interactive graphical interface for real-time engagement.  
Developed by **Vignesh Suresh Menon**, B.Tech Data Science (Final Year), Manipal Institute of Technology.

---

## 1. Project Overview

The Chat-Based Cooking Assistant is designed to simplify recipe creation and adaptation through natural language interaction.  
Users can input ingredients, dietary preferences, or constraints, and the model generates structured, easy-to-follow cooking instructions.  
The assistant can also suggest ingredient substitutions when specific items are unavailable.

---

## 2. System Architecture

| Component | Description |
|------------|-------------|
| **Dataset** | RecipeNLG — a large-scale recipe dataset used for language modeling and generation tasks. |
| **Model** | Fine-tuned large language model for text generation and contextual understanding. |
| **Interface** | Graphical User Interface (GUI) built using Python frameworks such as Tkinter or Streamlit for real-time interaction. |
| **Backend** | Python environment integrating preprocessing, model inference, and user session handling. |
| **Deployment** | Hosted on a local or cloud environment for accessibility and scalability. |

---

## 3. Features

- Converts complex recipes into concise, step-by-step cooking instructions.  
- Suggests substitute ingredients based on dietary or availability constraints.  
- Handles both structured and conversational user inputs.  
- Provides quick response times with minimal latency for common queries.  
- Offers user-friendly GUI for easy interaction without requiring command-line use.

---

## 4. Performance Evaluation

| Metric | Description | Observation |
|---------|-------------|--------------|
| **Accuracy** | Relevance of generated cooking steps compared to reference recipes. | High accuracy for common recipes. |
| **Precision & Recall** | Recognition of key recipe components and action steps. | Strong consistency across test cases. |
| **Response Time** | Latency between input and output generation. | Moderate; dependent on recipe complexity. |
| **User Feedback** | Qualitative satisfaction rating from test users. | Positive, especially for substitution recommendations. |

---

## 5. Result Analysis

- The model performs reliably on general recipes and commonly used ingredients.  
- Slight performance degradation occurs with rare ingredients or complex, multi-step recipes.  
- Hyperparameter tuning improved response efficiency and language coherence.  
- User testing confirmed the assistant’s practical utility for everyday cooking tasks.  

---

---

## 6. Future Enhancements

- Integration of voice-based commands for hands-free cooking assistance.  
- Expansion of dataset to include more international cuisines and dietary categories.  
- Optimization for faster inference using model quantization or smaller LLM variants.  
- Potential cloud deployment with user authentication and session storage.

---

## 7. Tools and Technologies

**Programming Language:** Python 3.x  
**Core Libraries:** pandas, NumPy, scikit-learn, PyTorch/TensorFlow, Tkinter or Streamlit  
**Modeling Tools:** Hugging Face Transformers, RecipeNLG dataset  
**Development Tools:** Jupyter Notebook, VS Code, Git, GitHub  
**Deployment:** Local server / Cloud (Render, AWS, or equivalent)

---

## 8. Author

**Vignesh Suresh Menon**  
B.Tech Data Science, Final Year  
Manipal Institute of Technology, Manipal  
Email: [menonvigneshbiz@gmail.com](mailto:menonvigneshbiz@gmail.com)  
Phone: +91 8977637177  

---

## 9. License

This project is intended for educational and research purposes.  
The RecipeNLG dataset and related content are used under fair-use academic guidelines.