# StarList — Whiteboard Diagrams

Two diagrams for explaining this system out loud. Both show only what is in the code today.
No credentials, hostnames, or account identifiers appear here.

---

## Diagram 1 — System map

```mermaid
flowchart LR
    U["User's Browser<br/>React SPA"]
    OAI["OpenAI API<br/>gpt-4.1-mini"]
    LOGS["Rolling log files<br/>on instance disk"]

    subgraph AWS["AWS"]
        AMP["Amplify<br/>static hosting"]
        COG["Cognito<br/>user pool"]
        API["Spring Boot API<br/>Elastic Beanstalk"]
        DB[("RDS<br/>PostgreSQL")]
        S3["S3<br/>item images"]
    end

    U -->|"HTTPS: load SPA"| AMP
    U -->|"sign up / sign in"| COG
    COG -->|"JWT idToken"| U
    U -->|"REST/JSON + Bearer JWT"| API
    API -->|"fetch JWKS public keys"| COG
    API -->|"JDBC / SQL"| DB
    API -->|"prompt + tool defs"| OAI
    OAI -->|"tool calls / final text"| API
    U -->|"img GET"| S3
    API -->|"reqId, status, latency"| LOGS
```

**Walkthrough script.** The browser loads a React single-page app from Amplify, then signs in
directly against a Cognito user pool and gets back a JWT — my backend never sees a password, and
stores no credential material at all. Every API call carries that token as a bearer header; the
Spring Boot service runs as a stateless OAuth2 resource server and validates the signature against
Cognito's public JWKS keys, which it fetches lazily on the first request rather than at boot, so
startup doesn't depend on a network call. From there it's an ordinary layered service over
PostgreSQL on RDS, plus one outbound integration: the OpenAI API, called server-side only so the
API key never reaches the browser. Cosmetic images are the one thing that bypasses the backend
entirely — the API just returns S3 URLs and the browser fetches the bytes itself. The trade-off I'd
own here is observability: request logs go to rolling files on the Beanstalk instance rather than
to CloudWatch, which was fast to build and is the right call for a two-person project, but it means
the logs die with the instance and I have no metrics or alerting.

**Honest caveats worth saying if asked.** The backend has no AWS SDK dependency — S3 is used purely
as a URL base, so there is no presigned-upload flow in the code even though an older diagram in the
repo describes one. In the dev profile those same image URLs point at the backend's own static
resources instead of S3.

---

## Diagram 2 — The AI tool-calling loop (`POST /ai/chat`)

```mermaid
sequenceDiagram
    actor U as Browser
    participant SEC as Security Filter
    participant C as AiController
    participant AI as AiService
    participant SVC as Task/Habit Service
    participant DB as PostgreSQL
    participant OAI as OpenAI

    U->>SEC: POST /ai/chat + Bearer JWT
    Note over SEC: validate sig, exp, issuer<br/>fail → 401
    SEC->>C: Jwt principal
    Note over C: @Valid body (message not blank)<br/>Cognito sub → internal userId
    C->>AI: chat(userId, request)
    Note over AI,DB: @Transactional opens here
    AI->>DB: load user, tasks, habits → system prompt

    loop max 5 iterations
        AI->>OAI: messages + 9 tool defs
        OAI-->>AI: tool calls, or final text → exit
        AI->>SVC: execute tool (same path as REST)
        SVC->>DB: insert / update
        Note over AI,SVC: tool throws → error JSON back to model,<br/>not a 500
    end

    AI->>DB: save turn, link created tasks
    AI-->>U: 200 AiChatResponse
    Note over C,U: any exception → ProblemDetail<br/>429 from OpenAI → 503
```

**Walkthrough script.** A chat request comes in with the same bearer token as every other endpoint,
so authentication and body validation happen before any of my code runs. The controller translates
the Cognito subject into my internal user id, and then the service builds a system prompt from live
data — the user's tasks, habits, coin balance, their local time and UTC offset, and each habit's
pre-computed period state. That last part is deliberate: the model used to tell people to complete
habits they'd already finished because it was inferring period membership from a last-completed
date, so now I compute `completedThisPeriod` and `daysLate` in Java and hand it the answer rather
than letting it derive one. Then it's a bounded agentic loop — at most five round trips — where each
tool call is deserialized into a typed object and executed through the *same* service methods the
REST controllers use, so a task created by the AI passes exactly the same validation and
transactional rules as one created by hand. Failures are handled in-band: a tool that throws comes
back to the model as a JSON error object so it can recover, while an OpenAI quota error is
translated into a 503 instead of being lumped in with genuine 500s. The trade-off I'd flag is that
`@Transactional` currently wraps the whole loop, so a database connection is held open for several
seconds of network I/O — correct, but the first thing I'd fix for scale: do the LLM work outside
the transaction and persist in a short one at the end.

**Numbers to have ready.** 9 tools (3 read, 6 write), 5 loop iterations max, 1,024 completion
tokens, 10 conversation turns of history, 8 coach notices max — all constants chosen to bound
prompt growth and per-call cost.
