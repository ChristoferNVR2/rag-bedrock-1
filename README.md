# RAG with AWS Bedrock and S3 Vectors

A Retrieval-Augmented Generation (RAG) pipeline deployed on AWS using CDK. It ingests documents into a Bedrock Knowledge Base backed by S3 Vectors and exposes a chat endpoint via API Gateway + Lambda.

## Architecture

```
Documents (S3)
     |
     v
Bedrock Knowledge Base
  - Embedding: Amazon Titan Embed Text v2 (1024-dim, cosine)
  - Storage:   S3 Vectors (vector bucket + index)
     |
     v
Lambda (Python 3.12)  <--  API Gateway HTTP API  (POST /chat)
  - Model: Amazon Nova Lite v1
  - Actions: RetrieveAndGenerate / Retrieve
```

## Prerequisites

- AWS CLI configured with sufficient permissions
- Node.js >= 18
- Python 3.12 (for the Lambda handler)
- CDK bootstrapped in `us-east-1`: `cdk bootstrap aws://<account>/us-east-1`

## Deploy

```bash
cd cdk
npm install
npm run deploy
```

The stack outputs the API Gateway endpoint URL.

## Usage

```bash
curl -X POST <API_URL>/chat \
  -H "Content-Type: application/json" \
  -d '{"query": "your question here"}'
```

## Useful CDK commands

| Command | Description |
|---|---|
| `npm run build` | Compile TypeScript |
| `npm run synth` | Synthesize CloudFormation template |
| `npm run deploy` | Deploy the stack |
| `npm run destroy` | Tear down all resources |

## Stack resources

| Resource | Purpose |
|---|---|
| S3 Bucket (docs) | Stores the corpus documents |
| S3 Vector Bucket + Index | Stores document embeddings |
| Bedrock Knowledge Base | Manages retrieval against the vector index |
| Lambda `ChatHandler` | Calls `RetrieveAndGenerate` and returns the answer |
| API Gateway HTTP API | Exposes `POST /chat` with CORS enabled |
