# Natural Language Audit Assistant

AI-powered Finance Audit Assistant that enables users to query audit logs using natural language. The API performs semantic search over audit records and generates concise AI explanations for flagged transactions and finance workflows.

---

# 📖 Interactive API Documentation

You can test and view all API endpoints using Swagger UI.

**Swagger Docs:**

https://nlp-audit-wsr6-git-main-aerox1.vercel.app/docs

---

# 🔌 API Endpoints

## 1. Health Check

Checks whether the backend API service is online.

**URL:** `/api/health`

**Method:** `GET`

**Headers:**

```
Content-Type: application/json
```

---

## 2. Chat Endpoint

Processes natural language audit queries and returns an AI-generated explanation.

**URL:** `/api/chat`

**Method:** `POST`

**Headers:**

```
Content-Type: application/json
```

**Request Body**

```json
{
  "session_id": "test123",
  "message": "Why was TX-2041 flagged?"
}
```

**Response (200 OK)**

```json
{
  "status": "success",
  "session_id": "test123",
  "intent": "TRANSACTION_EXCEPTION_QUERY",
  "query_entities": {
    "transaction_id": "TX-2041",
    "workflow": "Bank Reconciliation",
    "transaction_status": "flagged"
  },
  "nlp_response": "Transaction TX-2041 was flagged because an FX rate variance of $42.10 exceeded the configured threshold during bank reconciliation."
}
```

---


# 💬 Example Queries

- Why was TX-2041 flagged?
- Show the status of INV-7788.
- Explain JE-4521.
- What happened during Bank Reconciliation?
- Why is PB-201 pending approval?

---

# 🎨 Frontend Integration

### 1. User Input

Provide a chat input where users enter finance-related questions.

Example:

```
Why was TX-2041 flagged?
```

### 2. Send Request

Send a **POST** request to:

```
/api/chat
```

using the user's `session_id` and `message`.

### 3. Display Response

Render `nlp_response` as the assistant reply.

### 4. Display Transaction Details

Use `query_entities` to display:

- Transaction ID
- Workflow
- Transaction Status

### 5. Conversation

Reuse the same `session_id` for follow-up questions to maintain context.

---

# 🛠 Tech Stack

- FastAPI
- Python
- Gemini API
- Gemini Embeddings
- REST API
- JSON Audit Logs
- Vercel
