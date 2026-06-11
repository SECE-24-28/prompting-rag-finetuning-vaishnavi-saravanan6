# College Information Chatbot using RAG and Fine-Tuning

## Project Overview

This project demonstrates how to build a domain-specific chatbot using a Large Language Model (LLM). The chatbot is designed to answer questions related to a college by utilizing custom college data.

The project explores two approaches:

1. **Retrieval-Augmented Generation (RAG)** using a custom knowledge base.
2. **Fine-Tuning** a pre-trained language model using question-answer pairs.

The chatbot can answer queries related to admissions, fees, departments, hostel facilities, placements, library services, college timings, and other campus-related information.

---

## Features

* Custom college knowledge base
* Document loading and preprocessing
* Text chunking for efficient retrieval
* Embedding generation using Sentence Transformers
* Vector database creation using FAISS
* Question-answering using Retrieval-Augmented Generation (RAG)
* Fine-tuning using custom Q&A datasets
* Interactive chatbot interface

---

## Technologies Used

| Technology                | Purpose                         |
| ------------------------- | ------------------------------- |
| Python                    | Programming Language            |
| Hugging Face Transformers | Language Model                  |
| LangChain                 | RAG Pipeline                    |
| FAISS                     | Vector Database                 |
| Sentence Transformers     | Text Embeddings                 |
| Datasets Library          | Dataset Preparation             |
| PEFT (LoRA)               | Parameter Efficient Fine-Tuning |
| Google Colab              | Development Environment         |

---

## Dataset

The project uses a custom dataset named:

* `college_data.txt`

The dataset contains information about:

* College Profile
* Departments
* Admission Process
* Fee Structure
* Hostel Facilities
* Library Services
* Placement Information
* Scholarships
* Sports Facilities
* Rules and Regulations

---

## Workflow

### Step 1: Load College Data

The college information is loaded from a text file.

### Step 2: Split Documents

The document is divided into smaller chunks using Recursive Character Text Splitter.

### Step 3: Generate Embeddings

Sentence Transformer embeddings are created for each chunk.

### Step 4: Create Vector Database

FAISS is used to store embeddings and perform similarity search.

### Step 5: Retrieve Relevant Context

When a user asks a question, the most relevant document chunks are retrieved.

### Step 6: Generate Response

The retrieved context is passed to the language model to generate accurate responses.

### Step 7: Fine-Tuning (Optional)

The model is fine-tuned using custom question-answer pairs to improve domain-specific performance.

---

## Sample Questions

* What are the college timings?
* What is the fee for CSE?
* Is hostel facility available?
* What is the hostel timing?
* Who are the top recruiters?
* What is the attendance requirement?
* What are the library working hours?

---

## Project Structure

```text
College_Chatbot/
│
├── college_data.txt
├── FineTuning.ipynb
├── README.md
└── requirements.txt
```

---

## Future Enhancements

* Web-based chatbot interface
* Voice-based interaction
* Student login portal integration
* Multi-college support
* Real-time admission updates
* Mobile application deployment

---

## Conclusion

This project demonstrates the practical implementation of Retrieval-Augmented Generation (RAG) and Fine-Tuning techniques using custom college data. The chatbot provides accurate and context-aware responses, making it useful for students, faculty, and administrative staff.
[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/cTz6p1BO)
