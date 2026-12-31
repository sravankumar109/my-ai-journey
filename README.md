# my-ai-journey

My journey of learning Artificial Intelligence

# My AI Journey 🚀

## Day 1 – AI Basics and Setup

### What I Learned

1. Artificial Intelligence (AI): Making machines do tasks that usually need human thinking.

2. Machine Learning (ML): Teaching machines to learn from examples and data.

3. Deep Learning (DL): A type of machine learning that uses many layers to learn.

4. Generative AI: AI that can create new things like text, images and code.

5. Training: Teaching an AI model using data and examples.

6. Inference: When an AI model uses what it learned to give an answer.

7. Tokens: Small parts of text that AI reads and understands.

8. AI Models: GPT, Claude, Llama and Gemini are examples of AI models.

### AI Tools and Concepts

- ChatGPT – An AI application used to ask questions and get answers.
- Claude – An AI application that helps with writing, learning and other tasks.
- GPT – An AI model developed by OpenAI.
- Hugging Face – A platform to find and use AI models.
- Gemini API – A way for applications to connect with Gemini models.

### Development Setup

- Python 3.12.10 – Installed successfully.
- Git 2.56.1 – Installed successfully.
- GitHub – Account already created and a new repository created.

### My Goal

My goal is to learn AI and Generative AI from basic to advanced levels through simple lessons and practical projects.

Day 1 Completed! 🚀

# Day 2 – Hugging Face Models

### What I Learned

- Hugging Face - Hugging Face is a platform for AI models.
- Pre-trained - Pre-trained models are already trained.
- Fine-tuning - Fine-tuning means training a model for a specific task.
- Model Card - Model Card gives information about a model.
- Parameters - Parameters are values learned by a model.
- Pipeline - Pipeline makes it easy to use AI models.

### Practicals

#### 1. Sentiment Analysis

Finds whether text is positive or negative.

Example: "The phone is excellent."

Result: POSITIVE

#### 2. NER (Named Entity Recognition)

Finds names, places, and organizations.

Example:

- Sundar Pichai – Person
- Kharagpur – Location
- Google – Organization

#### 3. Zero-Shot Classification

Chooses the best category from given options.

Example:

Input: My payment failed but the money was deducted.

Options: Payment, Delivery, Login

Result: Payment (99.65%)

### Tools Used

- Python
- Hugging Face
- Transformers
- PyTorch
- PowerShell
- Git and GitHub

Day 2 Completed! 🚀

## Day 3 – Ollama (Local AI)

### What I Learned

* **Ollama** – A free app that runs AI models on my own computer.
* **Local AI** – The model runs on my laptop.
* **Cloud AI** – The model runs on a company's server.
* **RAM** – The memory that holds the model while it is running.
* **Quantisation** – Making a model smaller by storing its numbers with less detail.
* **Temperature** – A setting that controls how varied the answers are.
* **Non-determinism** – The same question can give different answers.

### Practicals

**1. Download Models**

```
ollama pull llama3.2:1b
ollama pull qwen2.5:1.5b
ollama list
```

**2. Compare Two Models**

Question: What is 17 x 24?

| Check | llama3.2:1b | qwen2.5:1.5b |
|---|---|---|
| Answer | 408 (correct) | 408 (correct) |
| Style | One line | Step by step |
| Eval rate | 24.86 tokens/s | 22.64 tokens/s |
| Total time | 4.1 s | 10.0 s |

**3. Randomness Test**

Question: Suggest me a tea shop name (asked to llama3.2:1b several times in one chat).

Result: The answers changed each time.

### Tools Used

* Ollama
* llama3.2:1b
* qwen2.5:1.5b
* PowerShell
* Git and GitHub

**Day 3 Completed! 🚀**

## Day 4 – Tokens, Context Window and Settings

### What I Learned

* **Token** – A small piece of text that the model reads.
* **Context Window** – How much text the model can keep in view at once.
* **Temperature** – Controls how varied the answers are.
* **Max Tokens (num_predict)** – Limits the length of the answer.

### Practicals

**1. Max Tokens Test (qwen2.5:1.5b)**

I set `num_predict` to 20 and asked it to explain photosynthesis.

Result: The answer stopped in the middle of a sentence.

**2. Memory Test (qwen2.5:1.5b)**

Result: The model knew my name before `/clear` and did not know it after `/clear`.

**Day 4 Completed! 🚀**
