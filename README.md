LangGraph Multi-Utility Chatbot

A modular, stateful conversational AI chatbot built with LangGraph, LangChain, OpenAI, and Streamlit. The project progresses from a basic in-memory graph to persistent multi-thread SQLite conversations, tool calling, Model Context Protocol (MCP) integration, and thread-scoped PDF Retrieval-Augmented Generation (RAG).

Author: Chirag Chhattani

Features
Stateful Graph Orchestration: Built with LangGraph StateGraph, ToolNode, and tools_condition for conditional tool-calling loops.
Persistent Multi-Thread Memory: Uses SQLite checkpointing (SqliteSaver and AsyncSqliteSaver via aiosqlite) stored in chatbot.db so users can create, switch between, and resume past conversation threads.
Thread-Scoped PDF RAG (langraph_rag_backend.py): Uploads and indexes PDFs per conversation thread using PyPDFLoader, RecursiveCharacterTextSplitter (1,000-char chunks, 200-char overlap), OpenAI text-embedding-3-small, and a FAISS similarity retriever (k=4).
Built-In Tool Calling:
Web search via DuckDuckGoSearchRun
Live stock quotes via Alpha Vantage (get_stock_price)
Arithmetic operations (calculator supporting add, sub, mul, div)
Document retrieval (rag_tool)
MCP Integration (langgraph_mcp_backend.py): Connects external Model Context Protocol (MCP) tools via MultiServerMCPClient (stdio and streamable_http transports) using a background asyncio event loop bridged to Streamlit with a thread-safe queue.Queue.
Real-Time Streaming UI: Streamlit chat interface with token-by-token streaming (stream_mode="messages") and dynamic collapsible tool-execution status boxes (st.status).
Project Structure
Backends
File	Description
langgraph_backend.py	Minimal LangGraph chatbot using ChatOpenAI and InMemorySaver.
langgraph_database_backend.py	Adds SQLite persistence (SqliteSaver) and retrieve_all_threads().
langgraph_tool_backend.py	Adds ToolNode, tools_condition, DuckDuckGo search, stock lookup, and calculator tools.
langgraph_mcp_backend.py	Async graph with AsyncSqliteSaver, MultiServerMCPClient, and a background event loop.
langraph_rag_backend.py	Full multi-utility backend (gpt-4o-mini) combining per-thread FAISS PDF RAG with tools and SQLite persistence.
Streamlit Frontends
File	Paired Backend	Highlights
streamlit_frontend.py	langgraph_backend.py	Basic single-thread chat UI.
streamlit_frontend_streaming.py	langgraph_backend.py	Token-level response streaming.
streamlit_frontend_threading.py	langgraph_tool_backend.py	Sidebar conversation switching with UUID thread IDs.
streamlit_frontend_database.py	langgraph_database_backend.py	Loads persisted threads from SQLite on startup.
streamlit_frontend_tool.py	langgraph_tool_backend.py	Displays live st.status updates while tools execute.
streamlit_frontend_mcp.py	langgraph_mcp_backend.py	Streams async MCP-enabled graph output via queue.Queue.
streamlit_rag_frontend.py	langraph_rag_backend.py	Sidebar PDF uploader, indexing status, thread switching, and tool-enabled chat.
Tech Stack
Orchestration: LangGraph, LangChain
LLM & Embeddings: OpenAI (ChatOpenAI, gpt-4o-mini, text-embedding-3-small)
Vector Store & Document Parsing: FAISS, PyPDFLoader
Persistence: SQLite (langgraph-checkpoint-sqlite, aiosqlite)
Integrations: Model Context Protocol (langchain-mcp-adapters), DuckDuckGo Search, Alpha Vantage API
Frontend: Streamlit
Getting Started
1. Create and Activate a Virtual Environment
bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
2. Install Dependencies

Install the pinned dependencies from requirements.txt:

bash
pip install -r requirements.txt

If you are running the tool, MCP, or RAG modules, also install the community/vector-store/MCP packages imported by those files if not already present in your environment:

bash
pip install langchain-community langchain-mcp-adapters pypdf faiss-cpu duckduckgo-search
3. Configure Environment Variables

Create a .env file in the project root with your OpenAI API key:

env
OPENAI_API_KEY=your_openai_api_key_here

Note for MCP (langgraph_mcp_backend.py): Update the server definitions inside MultiServerMCPClient(...) (such as the local stdio script path or remote streamable_http URL) to point to your own MCP servers before running streamlit_frontend_mcp.py.

4. Run the Application

Run the full PDF RAG + Tools chatbot:

bash
streamlit run streamlit_rag_frontend.py

Or launch any of the other progressive frontends:

bash
streamlit run streamlit_frontend_tool.py
streamlit run streamlit_frontend_mcp.py
streamlit run streamlit_frontend_database.py
