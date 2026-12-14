# Multi-Agent AI Assistant

An intelligent, full-stack AI platform built entirely with **JavaScript, MERN Stack, LangChain.js, and LangGraph.js**. Features specialized AI agents for coding, web search, document analysis, presentation generation, and vision-based tasks.

## Overview

Multi-Agent AI Assistant is an AI-powered platform that uses multiple specialized agents to handle different user queries and tasks.

Built a JavaScript-based backend, the platform uses LangGraph.js for agent orchestration and LangChain.js for LLM integration, retrieval, and tool execution.

Users can interact with AI, generate and debug code, search the web, upload documents, ask questions about files, generate presentations, and analyze images through a unified interface.

## Key Features

- **Multi-Agent Architecture:** Specialized agents for general chat, coding, web search, document analysis, presentations, and vision.
- **Intelligent Agent Routing:** LangGraph.js-based orchestration for dynamic query routing.
- **AI Coding Assistant:** Generate, explain, debug, and improve code.
- **RAG Pipeline:** Context-aware document question answering using embeddings and semantic search.
- **Vector Search:** Qdrant integration for storing and retrieving document embeddings.
- **Document Processing:** Upload, process, and analyze documents.
- **AI Tool Calling:** Execute tools through specialized agents.
- **Streaming Responses:** Receive AI responses in real time.
- **Authentication:** Secure JWT-based authentication.
- **Redis Caching:** Improve application performance.
- **Responsive Interface:** React frontend with Redux Toolkit.
- **Containerization:** Docker-based application packaging and deployment.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Redux Toolkit |
| Backend | Node.js, Express.js |
| Language | JavaScript |
| Database | MongoDB |
| AI Frameworks | LangChain.js, LangGraph.js |
| AI Architecture | Multi-Agent System, RAG |
| Vector Database | Qdrant |
| Caching | Redis |
| Authentication | JWT |
| APIs | REST APIs |
| Deployment | Docker, AWS |

## System Architecture

The application follows a modular backend architecture with AI workflows integrated directly into the Node.js backend.

```text
             USER
               |
               v
        REACT FRONTEND
               |
               v
       NODE.JS + EXPRESS
               |
        REST API ROUTES
               |
        AUTHENTICATION
               |
               v
       LANGGRAPH ORCHESTRATOR
               |
       +-------+-------+
       |       |       |
       v       v       v
     CODING   SEARCH  DOCUMENT
     AGENT    AGENT    AGENT
       |       |       |
       +-------+-------+
               |
       +-------+-------+
       |               |
       v               v
  PRESENTATION       VISION
     AGENT            AGENT
       |               |
       +-------+-------+
               |
               v
          LANGCHAIN.JS
               |
        +------+------+
        |             |
        v             v
      QDRANT       AI TOOLS
        |
        v
     RAG PIPELINE
               |
               v
       STREAMING RESPONSE
               |
               v
         REACT FRONTEND
```

## Project Structure

The following is a suggested structure. Update it to match the actual repository.

```text
multi-agent-ai-assistant/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── redux/
│       ├── hooks/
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
│   │   ├── graphs/
│   │   ├── tools/
│   │   ├── rag/
│   │   ├── embeddings/
│   │   ├── utils/
│   │   └── app.js
│   │
│   └── package.json
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

### Folder Responsibilities

- **config:** Database, Redis, Qdrant and AI model configurations.
- **controllers:** Handle incoming API requests.
- **routes:** Define application API endpoints.
- **middleware:** Authentication, authorization and request validation.
- **models:** MongoDB schemas and models.
- **services:** Application business logic and AI integrations.
- **agents:** Specialized AI agent implementations.
- **graphs:** LangGraph workflows and orchestration.
- **tools:** Tools accessible to AI agents.
- **rag:** Document ingestion, retrieval and context generation.
- **embeddings:** Text embedding and vector processing.
- **utils:** Shared helper functions.

## Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB
- Redis
- Qdrant
- Docker (optional)

### 1. Clone Repository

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

### 4. Environment Configuration

Create `.env` files using the provided `.env.example`.

```env
# Server
PORT=5000
NODE_ENV=development

# MongoDB
MONGODB_URI=

# Authentication
JWT_SECRET=

# Redis
REDIS_URL=

# AI Configuration
LLM_API_KEY=

# Qdrant
QDRANT_URL=
QDRANT_API_KEY=

# Frontend
CLIENT_URL=
```

Use the exact environment variable names required by your implementation.

## Running the Project

Start MongoDB, Redis and Qdrant before launching the application.

**Start Backend:**

```bash
cd backend
npm run dev
```

**Start Frontend:**

```bash
cd frontend
npm run dev
```

The frontend and backend run as separate application processes. All AI agents, LangGraph workflows, LangChain integrations, and RAG operations execute within the backend.

## Docker Deployment

Build and start configured containers:

```bash
docker compose up --build
```

Stop containers:

```bash
docker compose down
```

Production deployment can be configured using AWS, Docker and appropriate environment-specific settings.

## Database Overview

| Technology | Responsibility |
|---|---|
| MongoDB | User accounts, conversations and application data |
| Qdrant | Vector embeddings and semantic document retrieval |
| Redis | Caching and temporary data management |

## AI Agents Overview

| Agent | Responsibility |
|---|---|
| General Chat Agent | Handles general conversations and queries |
| Coding Agent | Generates, explains and debugs code |
| Web Search Agent | Retrieves relevant online information |
| Document Agent | Processes files and answers document-related questions |
| Presentation Agent | Generates structured presentation content |
| Vision Agent | Analyzes images and visual inputs |

## Example Workflows

### Coding Assistant
1. User submits a coding query.
2. LangGraph routes the request to the Coding Agent.
3. The agent processes the request and uses configured AI tools.
4. Generated code or explanations are streamed to the frontend.

### Document Question Answering
1. User uploads a document.
2. Backend processes the document and generates embeddings.
3. Embeddings are stored in Qdrant.
4. User submits a question about the document.
5. RAG retrieves relevant context.
6. The AI generates a context-aware response.

### Web Search
1. User submits a query requiring online information.
2. The Web Search Agent is selected.
3. Configured search tools retrieve relevant information.
4. The agent generates a response.

### Presentation Generation
1. User provides a presentation topic.
2. The Presentation Agent processes the request.
3. Structured presentation content is generated.
4. The result is returned to the user.

## Security and Best Practices

- JWT-based authentication.
- Secure password hashing.
- Environment-based configuration.
- Protected API routes.
- Input validation and error handling.
- Modular and reusable backend code.
- Separation of agent logic and application business logic.
- Secure API key management.
- Docker-based deployment.

## Future Improvements

- Add more specialized AI agents.
- Implement long-term conversational memory.
- Introduce human-in-the-loop workflows.
- Improve agent evaluation and observability.
- Add automated testing and CI/CD.
- Optimize retrieval accuracy and response latency.
- Expand support for additional AI models and document formats.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a pull request.

## License

Specify the appropriate license for this project before publishing.

---

**Built with JavaScript, MERN Stack, LangGraph.js, LangChain.js, and modern AI technologies.**
