# Hi, I'm Mohan Kannan 👋

**Generative AI · Agentic AI · Machine Learning**  
Dindigul, Tamil Nadu, India · [LinkedIn](https://www.linkedin.com/in/mohan-k-b41145414/) · [Email](mailto:mohank.exec@gmail.com)

I build AI applications in Python. My work spans multimodal workflows, language model fine-tuning and model evaluation. I like figuring out which parts of a task need a model and which are better handled with a few lines of code.

## 🚀 Current project

### [PosterAI](https://github.com/MOHANK-07/poster-ai) — Multimodal poster generator

PosterAI turns a typed or spoken campaign brief into a downloadable poster for a small business. I built the interface with Next.js and the stateless API with FastAPI.

- **Conditional routing** — LangGraph calls a vision model only when the user supplies a reference image.
- **Image generation** — GPT-OSS 120B turns the brief and any visual notes into a prompt for FLUX.2 Klein 9B.
- **Brand consistency** — Pillow places the original logo on the finished artwork so the image model never has to recreate it.
- **Reliability** — I added fallbacks for temporary provider failures and tested both generation paths, previews and PNG downloads with pytest and Playwright.

## 🛠️ Selected projects

### [LexiMate](https://github.com/MOHANK-07/AI-powered-vocabulary-assistant-using-Qwen2.5-and-LoRA-fine-tuning) — LLM-based vocabulary assistant

I fine-tuned **Qwen2.5-0.5B-Instruct** to explain English words in plain language. Using LoRA through Hugging Face PEFT, I trained about **0.88% of the model's parameters** on an NVIDIA L4 GPU.

- Prepared 466,357 word-definition pairs and trained on 373,085 examples.
- Recorded a test loss of **1.034** on 46,636 held-out examples after one epoch.

### [Loan Approval Prediction](https://github.com/MOHANK-07/loan-approval-ml) — Machine learning API

I trained a stacking ensemble on a dataset of 4,269 loan applications and deployed it with FastAPI on Render. The API validates inputs with Pydantic and returns a prediction and its probability.

The deployed model correctly classified **843 of 854 held-out applications (98.71% accuracy)**. [Try the live demo](https://loan-approval-frontend-t6xc.onrender.com/)

### [Face Recognition](https://github.com/MOHANK-07/face-recognition-using-inceptionresnetv1) — Computer vision

I used PyTorch and FaceNet (InceptionResnetV1) to compare face embeddings with cosine similarity and distinguish registered users from unknown faces.

## 💻 Tools I use

| Area | Tools |
| --- | --- |
| AI workflows | LangGraph, LangChain, FastAPI, Pydantic |
| LLM fine-tuning | PyTorch, Hugging Face Transformers, PEFT, LoRA, Google Colab |
| Machine learning & data | scikit-learn, XGBoost, pandas, NumPy, Matplotlib, Seaborn |
| Computer vision | OpenCV, Pillow, FaceNet |
| Languages & web | Python, TypeScript, Next.js, SQL, MySQL |
| Testing & deployment | pytest, Playwright, Git, Docker, Render |

## 📚 Background and interests

I have a B.Sc. in Computer Science from GTN Arts College, Dindigul. I completed a four-month AI/ML program with iHUB DivyaSampark, IIT Roorkee, and Masai Learn, as well as *Generative AI with Large Language Models* from DeepLearning.AI on Coursera.

I'm exploring how to check whether retrieved documents support an answer in a RAG system and how to connect agents to tools through the Model Context Protocol (MCP).

**I'm open to AI engineering roles and collaborations.** [Get in touch](mailto:mohank.exec@gmail.com)
