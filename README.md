# 🤖 Adaptive RAG System

An intelligent Retrieval-Augmented Generation (RAG) system that automatically routes queries between vector database search and web search based on query relevance, with built-in quality control mechanisms.

## 🌟 Features

- **🔀 Smart Query Routing**: Automatically determines whether to use vector database or web search
- **📊 Document Relevance Grading**: Filters out irrelevant retrieved documents
- **🔍 Hallucination Detection**: Ensures generated answers are grounded in facts
- **✅ Answer Quality Assessment**: Verifies that answers actually address the question
- **🔄 Adaptive Query Rewriting**: Improves queries for better retrieval results

## 🏗️ Architecture

The system uses a graph-based workflow with the following components:

```
Query Input
     ↓
🔀 Route Question (vectorstore vs web_search)
                     ↓                    ↓
              📚 Retrieve Docs    🌐 Web Search
                     ↓                    |
                 📊 Grade Documents       |
                     ↓                    |
🤔 Decide to Generate ←-------------------
     ↓
💭 Generate Answer
     ↓
🔍 Grade Generation (Hallucination Check)
     ↓
✅ Grade Answer Quality
     ↓
📝 Final Answer / 🔄 Retry
```

## 🖼️ Workflow Output

Here’s the pipeline for the Adaptive RAG:

![Adaptive RAG Output](./output.png)


## 🚀 Quick Start

### Prerequisites

```bash
pip install langchain langchain-groq langchain-community faiss-cpu sentence-transformers duckduckgo-search langgraph python-dotenv
```

### Environment Setup

Create a `.env` file:
```env
GROQ_API_KEY=your_groq_api_key_here
```

### Usage

```python
# Initialize the system (run the provided code)

# Ask questions - the system will automatically route them
result = app.invoke({"question": "What is machine learning"})  # → Web Search
result = app.invoke({"question": "What is agent memory"})      # → Vector Store
```

## 📋 System Components

### 🎯 1. Query Router
- **Purpose**: Decides between vectorstore and web search
- **Logic**: Routes AI/ML/prompt engineering topics to vectorstore, others to web search
- **Output**: `vectorstore` or `web_search`

### 📚 2. Vector Store Setup
- **Documents**: Loads from predefined URLs (AI agents, prompt engineering, adversarial attacks)
- **Embeddings**: Uses `sentence-transformers/all-MiniLM-L6-v2`
- **Storage**: FAISS vector database
- **Chunking**: 500 characters with 10 character overlap

### 🔍 3. Quality Control Pipeline

#### Document Relevance Grader
- Filters out irrelevant retrieved documents
- Binary scoring: `yes` (relevant) or `no` (irrelevant)

#### Hallucination Grader  
- Ensures answers are grounded in retrieved facts
- Prevents fabricated information

#### Answer Quality Grader
- Verifies the answer actually addresses the question
- Triggers query rewriting if answer is inadequate

### 🔄 4. Adaptive Features

#### Query Rewriter
- Improves poorly performing queries
- Optimizes for better vectorstore retrieval

#### Web Search Integration
- Uses DuckDuckGo for real-time information
- Fallback for queries outside knowledge base

## 🌊 Workflow Logic

1. **📥 Input**: User submits a question
2. **🔀 Route**: System determines vectorstore vs web search
3. **📚 Retrieve**: Fetches relevant documents/web results
4. **📊 Grade**: Evaluates document relevance (vectorstore only)
5. **🤔 Decide**: Generate answer or rewrite query
6. **💭 Generate**: Creates answer using retrieved context
7. **🔍 Validate**: Checks for hallucinations and answer quality
8. **📝 Output**: Returns final answer or loops back for improvement

## 🎛️ Configuration

### Supported Topics (Vectorstore)
- 🤖 AI Agents
- 📝 Prompt Engineering  
- ⚔️ Adversarial Attacks on LLMs

### Web Search Fallback
- 🌍 General knowledge queries
- 📰 Current events
- 🔢 Factual information outside the knowledge base

## 🔧 Customization

### Adding New Documents
```python
urls = [
    "https://your-new-document.com",
    # Add more URLs here
]
```

### Modifying Chunk Size
```python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,  # Increase for longer chunks
    chunk_overlap=50   # Adjust overlap
)
```

### Changing LLM Model
```python
llm = ChatGroq(
    model="llama-3.1-70b-versatile",  # Use different model
    api_key=GROQ_API_KEY,
    temperature=0
)
```

## 🎯 Example Queries

| Query Type            | Example                           | Route |
|------------           |---------                          |--------|
| 🤖 AI Concepts        | "What is agent memory?"           | Vectorstore |
| 📝 Prompt Engineering | "How to write better prompts?"    | Vectorstore |
| 🌍 General Knowledge  | "What is machine learning?"       | Web Search |
| 📰 Current Events     | "Latest AI news"                  | Web Search |

## 🛠️ Troubleshooting

### Common Issues

1. **API Key Error**: Ensure your GROQ API key is valid and set in `.env`
2. **Import Errors**: Install all required dependencies
3. **Empty Results**: Check if vectorstore is properly initialized
4. **Slow Performance**: Consider reducing chunk size or number of web search results

### Debug Mode
Enable printing at each step by checking the console output:
- `---ROUTE QUESTION---`
- `---RETRIEVE---` 
- `---GENERATE---`
- `---CHECK HALLUCINATIONS---`

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Built with [LangChain](https://langchain.com/) and [LangGraph](https://langgraph-sdk.vercel.app/)
- Powered by [Groq](https://groq.com/) LLM API
- Vector embeddings by [Sentence Transformers](https://www.sbert.net/)
- Web search via [DuckDuckGo](https://duckduckgo.com/)

---

⭐ **Star this repo if you found it helpful! Thank You**