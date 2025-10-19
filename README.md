# 🤖 Suporto

![Hero with user question](images/hero_with_question.png)

Suporto is an intelligent chat assistant that helps companies automate customer service using their own knowledge base.  
It allows businesses to create a fully customized AI chat widget that answers user questions in a natural, brand-consistent way.

## 🌟 Key Highlights

- **Smart Knowledge Base** — scans websites and documents (PDF/TXT) to build an understanding of company information.  
- **Customizable Widget** — personalize colors, tone, and values to match your brand identity.  
- **Conversation Analytics** — track response quality, monitor inquiries, and identify missing knowledge.  
- **Simple Integration** — add the assistant to any website with a single script tag.  
- **Responsive Design** — works seamlessly on both desktop and mobile devices.  

## 🧠 How It Works

1. Configure your base knowledge (company info, tone, values)  
2. Upload or scan website content and documents  
3. Customize the chat widget and preview it live  
4. Deploy widget with a single script tag to your webiste 

## 🧠 How It Works (Under the Hood)

When a user provides company content — either by scanning a website or uploading documents — the system performs **semantic chunking** and generates **vector embeddings** for each segment.  
Those embeddings are stored together with **TS vectors** to enable **hybrid search** (combining semantic similarity and keyword relevance).

When an end-user asks a question, the assistant doesn’t send the entire knowledge base to the AI model.  
Instead, it performs a **context-aware retrieval** of the most relevant content using both **vector similarity** and **text search scoring** — ensuring fast, precise, and contextually accurate answers.

> ⚙️ In short: it’s a retrieval-augmented generation (RAG) system built for real-world customer support — accurate, efficient, and production-ready.


## Contact
Feel free to ask any question: https://www.suporto.co/#contact

## Live 🎆

https://suporto.co