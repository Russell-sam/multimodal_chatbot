# Multimodal Vision Chatbot

## Overview  
A conversational AI that processes both text and images, maintaining full conversation history for context-aware, multi-turn dialogues about visual content.  

## Features  
- **Multimodal Input Processing**: Accepts and analyzes both text queries and image uploads simultaneously  
- **Conversation Memory**: Maintains complete chat history across multiple turns  
- **Vision Understanding**: Interprets visual content and answers questions about uploaded images  
- **Context-Aware Responses**: References previous messages and images in follow-up conversations  
- **Flexible Interaction**: Supports text-only or image+text queries at any point in conversation  
- **Base64 Image Encoding**: Automatically converts images for API transmission  

## Tech Stack  
- **LangChain**: Message management and LLM orchestration  
- **Groq API**: Vision-capable inference with Llama 3.2 90B Vision model  
- **Gradio**: Interactive web-based user interface  
- **PIL (Pillow)**: Image validation and processing  
- **Python**: Core programming language  
