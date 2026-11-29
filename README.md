# My Agentic RAG from Scratch

A hands-on project to understand and implement Agentic Retrieval-Augmented Generation (RAG) using Python, LangChain, and LangGraph.

The project explores how to build an agentic RAG workflow, manage application state, retrieve relevant documents when needed, and use conditional routing to decide whether a question requires document retrieval or can be answered directly.

## What is RAG?

Retrieval-Augmented Generation (RAG) retrieves relevant information from a document collection and provides it to a language model as context for answering a question. This lets a model use information from documents that was not part of its training data.

## What is Agentic RAG?

Agentic RAG extends traditional RAG by introducing decision-making into the retrieval process.

Instead of always retrieving documents for every question, an agentic workflow can decide whether retrieval is necessary or whether the question can be answered directly by the language model.

In this project, LangGraph is used to build a workflow with conditional routing. Based on the question, the workflow either retrieves relevant documents from a vector store or proceeds directly to answer generation.

## Technologies

- Python 3.12+
- UV for dependency and virtual-environment management
- Jupyter Notebook and VS Code
- LangGraph for building stateful workflows and conditional routing
- LangChain for LLM and document integrations
- OpenAI GPT-4.1 for answer generation
- OpenAI Embeddings for generating document embeddings
- FAISS for vector storage and similarity search
- Recursive Character Text Splitter for document chunking (imported for use in the notebook)
- Python-dotenv for environment variable management

## Project Structure

```text
my-agentic-rag-from-scratch/
│
├── data/
│
├── notebook/
│   ├── agenticrag.ipynb
│   ├── document.ipynb
│   └── typesense.ipynb
│
├── src/
│   └── my_rag_from_scratch/
│       └── __init__.py
│
├── .env.example
├── .gitignore
├── .python-version
├── LICENSE
├── pyproject.toml
├── README.md
└── uv.lock
```

The repository contains multiple Jupyter notebooks. This README focuses on `notebook/agenticrag.ipynb`, which explores Agentic RAG using LangGraph.

## Prerequisites

- Python 3.12 or newer
- Git
- UV
- Visual Studio Code
- An OpenAI API key

The notebook uses OpenAI models for generating embeddings and answers, so an active OpenAI API key and internet connection are required.

## Install UV on Windows

In PowerShell, install UV using WinGet:

```powershell
winget install --id=astral-sh.uv -e
```

Open a new PowerShell terminal and verify the installation:

```powershell
uv --version
```

For other installation options and operating systems, see the [official UV installation guide](https://docs.astral.sh/uv/getting-started/installation/).

## Clone the Repository and Install Dependencies

In PowerShell:

```powershell
git clone https://github.com/Cyber-Infernox/my-agentic-rag-from-scratch.git

Set-Location my-agentic-rag-from-scratch

uv sync
```

`uv sync` creates the virtual environment (`.venv/`) if needed and installs the dependencies from `pyproject.toml` using the committed `uv.lock`.

## Open in VS Code and Configure Python

Open the repository from its root directory:

```powershell
code .
```

If the `code` command is unavailable, open VS Code and use File > Open Folder to select the cloned repository.

Install the Microsoft Python and Jupyter extensions:

```powershell
code --install-extension ms-python.python

code --install-extension ms-toolsai.jupyter
```

Select the project interpreter:

1. Press `Ctrl+Shift+P`.
2. Run `Python: Select Interpreter`.
3. Choose `.venv\Scripts\python.exe`.

Open `notebook/agenticrag.ipynb`. Use Select Kernel in the notebook toolbar and choose the Python environment that points to the same `.venv`.

## Environment Variables and API Keys

The project uses environment variables to securely manage API keys.

Create a local `.env` file in the repository root using `.env.example` as a template.

Add the following variable to your `.env` file:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

Replace the placeholder with your actual OpenAI API key.

- `OPENAI_API_KEY`: Your OpenAI API key used for initializing the ChatOpenAI model and OpenAIEmbeddings.

**Important:** Never commit your `.env` file or expose actual API keys in your notebooks, code, or GitHub repository. The `.env` file is ignored by Git.

## Notebook Execution Order

The main focus of this project is `notebook/agenticrag.ipynb`.

Restart the notebook kernel and execute the cells from top to bottom, in the order displayed.

The notebook covers the following:

### 1. Importing Libraries and Initializing Models

- Importing the required Python libraries.
- Importing LangGraph components such as `StateGraph` and `END`.
- Importing LangChain components such as `ChatOpenAI`, `OpenAIEmbeddings`, and FAISS.
- Loading environment variables using `python-dotenv`.
- Initializing the OpenAI GPT-4.1 model.
- Initializing OpenAI Embeddings.

### 2. Defining the Agent State

- Creating an `AgentState` using `TypedDict`.
- Defining the state variables required by the workflow.
- Managing the question, retrieved documents, generated answer, and retrieval decision.

### 3. Creating Sample Documents and Vector Store

- Defining sample text documents related to RAG, LangGraph, and vector databases.
- Converting sample texts into LangChain `Document` objects.
- Creating a FAISS vector store using the sample documents and their embeddings.
- Initializing a retriever to retrieve relevant documents based on a user query.

### 4. Building Agent Functions

- Creating a `decide_retrieval()` function to determine whether document retrieval is required.
- Using a keyword-based condition to make the retrieval decision.
- Creating a `retrieve_documents()` function to retrieve relevant documents from the vector store.
- Creating a `generate_answer()` function to generate responses using either retrieved context or a direct LLM response.

### 5. Implementing Conditional Logic

- Creating a `should_retrieve()` function.
- Checking the retrieval decision stored in the agent state.
- Routing the workflow either to document retrieval or directly to answer generation.

### 6. Building the LangGraph Workflow

- Creating a `StateGraph` using the defined `AgentState`.
- Adding the decision, retrieval, and answer-generation nodes.
- Connecting the nodes using graph edges.
- Implementing conditional edges to control the workflow.
- Compiling the graph into an executable application.

The workflow follows this structure:

```text
START
  |
  v
Decide Retrieval
  |
  v
Needs Retrieval?
  |
  |-------------------|
  |                   |
 Yes                  No
  |                   |
  v                   |
Retrieve Documents    |
  |                   |
  |-------------------|
          |
          v
    Generate Answer
          |
          v
         END
```

The workflow is designed to retrieve relevant documents when necessary and generate a direct response when retrieval is not required.

## Troubleshooting

- **`uv` is not recognized:** Open a new terminal after installing UV and check `uv --version`.
- **A Python package cannot be imported:** Run `uv sync` from the repository root and ensure the correct `.venv` interpreter and notebook kernel are selected.
- **OpenAI API key error:** Ensure the `.env` file exists in the repository root and contains a valid `OPENAI_API_KEY`.
- **`TypeError: str expected, not NoneType`:** This can occur when the notebook tries to assign an environment variable whose value is missing. Check that the API key is present in `.env` and that `load_dotenv()` has executed successfully.
- **`NameError: name 'embeddings' is not defined`:** Ensure the model initialization cell executes successfully before creating the FAISS vector store.
- **FAISS import error:** Ensure the `faiss-cpu` dependency is installed in the selected Python environment.

## Contributing

Contributions and pull requests are welcome.

## License

This project is licensed under the MIT License.
