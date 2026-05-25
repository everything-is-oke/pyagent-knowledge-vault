# KnowledgeVault

KnowledgeVault is a Retrieval-Augmented Generation agent that builds and queries knowledge bases. Upload documents or paste content, then ask questions — KnowledgeVault retrieves relevant context and generates accurate answers using Xiaomi MiMo V2.5 Pro.

## Features

- **Document Indexing**
- **Context Retrieval**
- **Grounded Answers**
- **Source Citation**
- **Multi-doc Query**

## Tech Stack

- **Backend**: Python 3 + Flask
- **AI Model**: Xiaomi MiMo V2.5 Pro
- **Frontend**: Tailwind CSS
- **Deployment**: Vercel

## Local Development

```bash
pip install -r requirements.txt
python api/index.py
```

## API

```
POST /api/generate
Content-Type: application/json

{
  "input": "Your message here"
}
```

## Environment Variables

```
MIMO_API_KEY=your_key
MIMO_BASE_URL=https://llm.tbuglabs.com/v1
MIMO_MODEL=mimo/mimo-v2.5
```

## License

MIT
