# Multi-Agent AI Assistant

An intelligent, full-stack AI platform powered by **MERN Stack, LangGraph, LangChain, and RAG**, featuring specialized AI agents for coding, web search, document analysis, presentation generation, and vision-based tasks.

## Overview

Multi-Agent AI Assistant is an AI-powered platform that uses multiple specialized agents to handle different types of user queries and tasks.

Instead of relying on a single AI model, the platform uses LangGraph to coordinate multiple agents, intelligently route requests, and execute appropriate tools.

Users can interact with AI, generate code, search the web, upload documents, ask questions about files, generate presentations, and analyze images through a unified interface.

## Key Features

- **Multi-Agent Architecture:** Specialized agents for general chat, coding, web search, document analysis, presentations, and vision.
- **Intelligent Agent Routing:** LangGraph-based orchestration to select appropriate agents based on user queries.
- **AI Coding Assistant:** Generate, explain, debug, and improve code.
- **RAG Pipeline:** Context-aware document question answering using vector embeddings and semantic search.
- **Vector Search:** Qdrant integration for storing and retrieving document embeddings.
- **Document Processing:** Upload, process, and analyze user documents.
- **AI Tool Calling:** Execute external tools through agent-driven workflows.
- **Streaming Responses:** Display AI responses in real time.
- **Authentication:** Secure user authentication using JWT.
- **Redis Caching:** Improve response performance and reduce repeated processing.
- **Responsive Interface:** Interactive frontend with Redux Toolkit for state management.
- **Containerized Deployment:** Docker-based application packaging and AWS deployment support.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Redux Toolkit |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| AI Frameworks | LangChain, LangGraph |
| AI Architecture | Multi-Agent System, RAG |
| Vector Database | Qdrant |
| Caching | Redis |
| Authentication | JWT |
| APIs | REST APIs |
| Deployment | Docker, AWS |

## System Architecture

The application follows a modular, service-oriented architecture.

```text
                USER
                  |
                  v
          React Frontend
                  |
                  v
          Express API Server
                  |
          Authentication
                  |
                  v
          AI Orchestration
             LangGraph
                  |
       +----------+----------+
       |          |          |
       v          v          v
   Coding     Web Search   Document
    Agent       Agent       Agent
       |          |          |
       +----------+----------+
                  |
       +----------+----------+
       |                     |
       v                     v
 Presentation Agent     Vision Agent
       |                     |
       +----------+----------+
                  |
                  v
            LangChain
                  |
          +-------+-------+
          |               |
          v               v
       Qdrant           AI Tools
          |
          v
     RAG Retrieval
                  |
                  v
          Response Streaming
                  |
                  v
            React UI
```

*Conceptual architecture; adapt it to the final implemented service boundaries.*

## AI Agents Overview

| Agent | Responsibility |
|---|---|
| General Chat Agent | Handles general conversations and queries. |
| Coding Agent | Generates, explains, and debugs code. |
| Web Search Agent | Searches for relevant online information. |
| Document Agent | Processes documents and answers questions using RAG. |
| Presentation Agent | Assists with presentation content generation. |
| Vision Agent | Analyzes images and visual inputs. |

### Agent Workflow

1. User submits a query through the frontend.
2. Express backend receives and validates the request.
3. LangGraph orchestrator analyzes the query.
4. The appropriate specialized agent is selected.
5. LangChain manages model interactions and tool execution.
6. Relevant documents are retrieved from Qdrant when required.
7. The agent generates a response.
8. The response is streamed back to the frontend.

## Project Structure

The following is a suggested modular structure. Adjust it to match the actual repository.

```text
multi-agent-ai-assistant/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── hooks/
│       ├── services/
│       ├── redux/
│       ├── layouts/
│       └── utils/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── services/
│   │   ├── agents/
│   │   ├── tools/
│   │   ├── utils/
│   │   └── app.js
│   └── package.json
│├── docker/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

### Folder Responsibilities

- **frontend:** React components, pages, UI and application state.
- **backend:** Express APIs, authentication, database operations and business logic.
- **ai-service:** LangGraph workflows, specialized agents, RAG and AI integrations.
- **agents:** Individual agent implementations.
- **graphs:** Agent orchestration and workflow definitions.
- **rag:** Document processing, embeddings and retrieval logic.
- **tools:** Tools available to AI agents.
- **docker:** Container configuration and deployment support.

## Installation and Setup

### Prerequisites

Install the following before starting:

- Node.js and npm
- Python 3.10+
- MongoDB
- Redis
- Qdrant
- Docker and Docker Compose
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>

cd multi-agent-ai-assistant
```

### 2. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 3. Install Backend Dependencies

```bash
cd ../backend
npm install
```

### 4. Set Up AI Service

```bash
cd ../ai-service

python -m venv venv
```

Activate the virtual environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create `.env` files using `.env.example` as a reference.

Example configuration:

```env
# Backend
PORT=5000
MONGODB_URI=
JWT_SECRET=
REDIS_URL=

# AI Service
AI_SERVICE_URL=
LLM_API_KEY=

# Vector Database
QDRANT_URL=
QDRANT_API_KEY=

# Frontend
VITE_API_URL=
```

Use the actual variable names defined in the application. Never commit real credentials or API keys.

## Running the Project

Start the required services (MongoDB, Redis and Qdrant), then start each application in its respective directory.

**Frontend:**

```bash
cd frontend
npm run dev
```

**Backend:**

```bash
cd backend
npm run dev
```

**AI Service:**

```bash
cd ai-service
python main.py
```

The commands above assume the corresponding scripts and entry point are configured in your project.

## Docker Deployment

Build and start the configured services:

```bash
docker compose up --build
```

Stop the containers:

```bash
docker compose down
```

For production deployment, configure production environment variables, persistent database storage, HTTPS, logging, monitoring and appropriate service health checks.

## Database Overview

The platform uses different storage systems for different purposes.

| Database / Service | Purpose |
|---|---|
| MongoDB | User accounts, conversations and application data. |
| Qdrant | Vector embeddings and semantic document retrieval. |
| Redis | Caching and temporary data management. |

The exact collections, schemas, indexes and relationships should follow the implemented database design.

## API Overview

The backend provides REST APIs for communication between the frontend and backend.

| Module | Responsibility |
|---|---|
| Authentication | User registration, login and authentication. |
| Conversations | Manage AI conversations and chat history. |
| Agents | Submit queries to specialized AI agents. |
| Documents | Upload and process documents. |
| RAG | Retrieve relevant document context. |
| Streaming | Deliver AI-generated responses. |

Refer to the implemented API routes for exact endpoints, request parameters and response formats.

## Usage and Example Workflows

### 1. AI Coding Workflow

1. Open the AI assistant.
2. Submit a coding question.
3. The orchestrator routes the request to the Coding Agent.
4. The agent generates or explains the requested code.
5. View the response in the chat interface.

### 2. Document Question Answering

1. Upload a document.
2. Process the document and generate embeddings.
3. Store embeddings in Qdrant.
4. Ask questions related to the uploaded document.
5. Retrieve relevant context and generate an answer.

### 3. Web Search Workflow

1. Submit a query requiring online information.
2. The Web Search Agent is selected.
3. Relevant information is retrieved using its configured search tool.
4. The agent generates a response based on the retrieved information.

### 4. Presentation Generation

1. Submit a presentation topic.
2. The Presentation Agent processes the request.
3. Generate structured presentation content.
4. Review the generated output.

## Security and Best Practices

- JWT-based authentication.
- Secure password handling.
- Environment-based configuration.
- Input validation and error handling.
- Protected API endpoints.
- Modular and reusable code.
- Separation of application and AI logic.
- Docker-based environment consistency.
- Avoid exposing API keys and sensitive credentials.

## Future Improvements

- Add more specialized AI agents.
- Implement human-in-the-loop approval workflows.
- Improve agent evaluation and response accuracy.
- Add long-term conversational memory.
- Introduce advanced agent monitoring and observability.
- Implement automated testing and CI/CD pipelines.
- Improve scalability through independent service deployment.
- Add support for more document formats and AI models.

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Test your changes.
5. Submit a pull request with a clear description.

## License

This project is intended for educational and portfolio purposes. Add an appropriate open-source license, such as MIT, if you intend to distribute it under those terms.

---

**Built with MERN Stack, LangGraph, LangChain, and modern AI technologies.**
