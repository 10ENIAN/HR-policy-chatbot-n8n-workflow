HR Policy Chatbot – n8n Workflow (PDF Upload → Pinecone → Chatbot)

This project is an AI-powered HR Policy Chatbot built using n8n, Pinecone, OpenAI Embeddings, Google Gemini, and Vector Search.
It allows HR teams to upload PDF policy documents, automatically convert them to vector embeddings, store them in Pinecone, and then answer HR policy questions through a chat interface.

This workflow provides end-to-end HR knowledge automation.

🚀 Features
✔ HR Policy PDF Upload

Upload one or more HR policy PDF files using an n8n public Form Trigger

Automatically extracts text using the PDF Loader

✔ Vector Embedding Creation

Uses OpenAI Embeddings to convert HR policy text into embeddings

Stores embeddings in Pinecone Vector Database

✔ AI Chatbot for HR Queries

Receives user messages through Chat Trigger

Uses Gemini Language Model for responses

AI Agent retrieves relevant policy information using:

Pinecone Vector Search

LangChain tools

Embedded HR policy documents

✔ Memory-enabled Conversations

Uses LangChain Buffer Memory for context-aware chat

Remembers previous user queries in a session

✔ Accurate HR Answers

Chatbot answers only HR-policy-related questions

Uses the vector store tool for accurate and contextual replies

📌 Workflow Overview
1️⃣ On Form Submission (PDF Upload)

User uploads HR policy PDF

Workflow extracts PDF binary using Default Data Loader

Creates embeddings via OpenAI Embeddings

Stores embeddings in Pinecone Vector Store

2️⃣ HR Chatbot Flow

User sends message → Chat Trigger

AI Agent processes message using:

Gemini Chat Model

Simple Memory

Vector Search Tool (“Answer questions with a vector store”)

AI provides answers based on stored HR policy documents
