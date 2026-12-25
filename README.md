# RAGFlow

RAGFlow is an open-source platform for building AI assistants that answer questions from your own documents. It reads your files, finds the passages relevant to each question, and uses a language model to write an answer that points back to its sources.

You can run it on your own server and choose which AI models it uses.

## What problem does it solve?

A general-purpose AI model knows only what it was trained on. It has not read your contracts, manuals or internal policies, and when it lacks information it may give a confident but incorrect answer.

RAGFlow addresses this with a method called retrieval-augmented generation, or RAG. Before the model answers, RAGFlow searches your documents and gives the model the relevant passages to work from. This offers three benefits:

- **Answers based on your knowledge**: responses draw on the documents you provide.
- **Sources you can check**: answers can include citations to the original passages.
- **Easier updates**: when information changes, you update the documents instead of retraining a model.

RAG reduces incorrect answers but does not eliminate them. Check important answers against the cited sources.

## Key features

### Document understanding

- **Many file types**: process PDF, Word, Excel, PowerPoint, text, Markdown, HTML, image, audio and email files.
- **Layout and text recognition**: read scanned pages and recognize the structure of complex documents, including tables.
- **Processing methods for different content**: choose a method suited to manuals, research papers, books, legal documents, presentations, spreadsheets or question-and-answer lists.
- **Visible, editable results**: see how each document was divided into passages, and correct them where needed.

### Search and answers

- **Combined search**: match by meaning and by exact keywords, then rank the results by relevance.
- **Chat assistants**: create assistants that answer from one or more sets of documents, with citations.
- **Agentic mode**: for complex questions, let the model explore your documents in several steps before it answers.
- **Search applications**: provide a search page with result summaries, related questions and mind maps.
- **Knowledge compilation**: turn documents into knowledge graphs, topic trees, page indexes, mind maps, timelines or linked wiki pages.

### Workflow automation

- **Visual agent builder**: design multi-step workflows by connecting components on a canvas, without writing code.
- **Tools**: let agents search the web, query databases, call external services or run code.
- **Memory**: keep useful information from earlier conversations for later use.
- **Templates**: start from ready-made examples such as customer service, deep research and data analysis.

### Connections

- **Data sources**: synchronize content from services such as Google Drive, SharePoint, Confluence, Notion, Slack, GitHub, Amazon S3 and databases.
- **AI models**: use services such as OpenAI, Anthropic, Google Gemini and DeepSeek, or run models locally with tools such as Ollama and vLLM.
- **Messaging channels**: make a chat assistant available in Discord, Telegram, WhatsApp, Feishu/Lark, DingTalk, WeCom or QQ.
- **Integration**: connect your own applications through an HTTP API or a Python SDK, or let external AI tools search your documents through MCP.
- **Teams**: keep resources private or share them with team members.

## How does it work?

RAGFlow works in two phases. It first prepares your documents, then uses them to answer questions.

### Phase 1: Preparing your documents

1. **Import**: you upload files or connect an external data source. Connected sources can be synchronized on a schedule.
2. **Read**: RAGFlow extracts the content of each file. For scanned or complex pages, it recognizes the text, layout and tables.
3. **Divide**: the content is split into short passages called chunks, following the method you selected for that type of document.
4. **Index**: an embedding model converts each chunk into numbers that represent its meaning. These are stored with the text so that both meaning and keywords can be searched.

If you enable knowledge compilation, a language model also organizes the content into structures such as graphs or wiki pages.

### Phase 2: Answering a question

1. **Ask**: a user enters a question through the web interface, a messaging channel or the API.
2. **Search**: RAGFlow finds chunks that match the question by meaning and by keyword.
3. **Rank**: the results are ordered by relevance, and the best ones are selected. You can add a reranking model to refine the order.
4. **Generate**: the question and selected chunks are sent to the language model, which writes the answer.
5. **Cite**: the answer is returned with references to the passages it used, so the user can check them.

If no relevant content is found, an assistant can return a fixed message you have written instead of letting the model answer freely.

## System components

RAGFlow is made up of services that each handle one part of the work.

| Component | Role |
| --- | --- |
| Web interface | Where users manage documents, build assistants and agents, and ask questions. |
| API service | Handles requests from the web interface and connected applications, including search and chat. |
| Ingestion service | Reads, divides and indexes documents in the background. |
| Synchronization service | Brings in new and changed content from external data sources. |
| Administration service | Supports system management and initial setup. |

These services rely on the following supporting systems in the default installation.

| System | Purpose |
| --- | --- |
| MySQL | Stores accounts, settings and document records |
| Elasticsearch | Stores and searches document chunks. Alternatives such as Infinity and OpenSearch can be used instead. |
| Object storage compatible with MinIO | Stores the original files |
| NATS | Passes background tasks between services |
| Kvrocks | Stores temporary data and processing progress |

## Where your data goes

When you host RAGFlow yourself, your files and search index are stored on the systems you configure.

The AI models are separate. If you use an external model provider, questions and document content are sent to that provider for processing. To keep this processing within your own environment, use locally hosted models. External data sources, web search tools and messaging channels also exchange data with their own services when you enable them.

## Getting started

1. **Install**: start RAGFlow and its supporting systems on your server with Docker Compose.
2. **Sign in**: open the web interface in a browser and log in.
3. **Connect AI models**: add at least a chat model and an embedding model, using a provider's API key or a local model.
4. **Create a dataset**: upload documents, choose a processing method and start processing.
5. **Check the results**: review the chunks and run a test search.
6. **Create an assistant**: select your dataset, choose a model and start asking questions.

Choose the embedding model carefully. Changing it after documents have been processed affects the search index.

## Installation requirements

| Item | Recommended starting point |
| --- | --- |
| Server | Linux. macOS is not currently supported. |
| Processor | 4 CPU cores |
| Memory | 16 GB |
| Free disk space | 50 GB |
| Software | Docker 24.0.0 or later and Docker Compose 2.26.1 or later |

Large document collections, many simultaneous users and locally hosted AI models require more resources.

Before making the server accessible to others:

- Change every default password in the docker/.env file, including the administrator password.
- Decide whether visitors may register their own accounts. Registration is enabled by default.
- Back up your data before each upgrade. The upgrade from version 0.27.2 to version 1.0 cannot be reversed.

This repository is currently set to version 1.0.0-rc2, a release candidate. Test it thoroughly before using it for critical work.

For step-by-step installation instructions, see docs/quickstart.mdx. For configuration options, see docker/README.md.

## License

RAGFlow is released under the MIT License. You may use, modify and distribute it, including for commercial purposes, as long as you follow the license terms, such as keeping the required copyright and license notices.

This repository is based on the RAGFlow project by InfiniFlow. The license does not grant permission to use the project's trademarks.
