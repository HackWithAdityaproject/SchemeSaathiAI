# SchemeSaathi AI

**An AI-assisted platform that helps Indian citizens discover government schemes and scholarships they may be eligible for, understand the rules in plain language, and reach the correct official portal to apply.**

Free-first MVP | React + Vite | Java 21 + Spring Boot | MongoDB | Google Gemini (optional)

---

## Table of Contents

1. Project Overview
2. Problem Statement
3. Vision, Goals and Non-Goals
4. Target Users
5. How SchemeSaathi AI Helps People
6. Feature Set
7. User Journey
8. System Architecture
9. Agentic Workflow
10. Eligibility Matching Design
11. Sequence Flows
12. Data Model
13. Security, Privacy and Trust
14. Non-Functional Requirements
15. Technology Stack
16. Project Structure
17. Getting Started
18. Configuration
19. API Reference
20. Testing Strategy
21. Project Plan and Phases
22. Success Metrics
23. Risks and Mitigations
24. Limitations
25. Future Scope
26. Disclaimer

---

## 1. Project Overview

India offers a very large number of central and state welfare schemes, scholarships, and subsidies. Many eligible citizens never claim them because the information is scattered across portals, written in dense language, and hard to match against a person's own situation.

SchemeSaathi AI is a discovery layer that sits between the citizen and the official portals. It does three things:

1. **Collects** a simple profile from the user (form, natural-language question, or uploaded document).
2. **Matches** that profile against scheme eligibility rules using a transparent, rule-based engine.
3. **Explains** the result in plain language through an AI assistant, then **hands off** to the official government portal for the actual application.

The platform never submits applications and never stores sensitive identity documents. It is an information and guidance tool, not a government service.

---

## 2. Problem Statement

| Barrier | Impact on the citizen |
|---|---|
| Information is scattered across many ministry and state portals | People do not know a scheme exists |
| Eligibility mixes age, income, category, gender, education, and state | People cannot tell if they qualify without reading long notifications |
| Official language is technical and often English-only | First-generation applicants and rural users are excluded |
| No single place to start | Users give up before finding the right scheme |
| Fear of fraudulent websites and agents | Users pay middlemen or avoid applying |

The result is a gap between benefits that exist and benefits that are actually claimed.

---

## 3. Vision, Goals and Non-Goals

**Vision.** Every eligible citizen should be able to find the benefits meant for them in minutes, in a language they understand, without paying anyone.

**Goals**

- Reduce the time to discover relevant schemes from hours of searching to a few minutes.
- Make eligibility decisions transparent by showing which criteria matched and which did not.
- Keep the platform free to run and free to use.
- Always route the final step to the official source.

**Non-Goals**

- Submitting applications on behalf of the user.
- Acting as an official government determination of eligibility.
- Collecting Aadhaar numbers, bank details, passwords, or OTPs.
- Replacing official helplines or local facilitation centres.

---

## 4. Target Users

| Persona | Situation | What they need |
|---|---|---|
| Student | Finishing school or in college, family income is limited | Scholarships by course, category, and income, with deadlines |
| Parent or guardian | Searching on behalf of a child | Clear eligibility and the right portal link |
| Farmer or rural resident | Limited English and digital literacy | Simple explanations and scheme names to look for |
| Job seeker or entrepreneur | Looking for skilling, loans, or subsidies | Matching schemes by profile and state |
| Community volunteer or CSC operator | Helps many people find schemes | A fast, repeatable way to check multiple profiles |

---

## 5. How SchemeSaathi AI Helps People

The platform changes the discovery experience in concrete ways:

| Without SchemeSaathi AI | With SchemeSaathi AI |
|---|---|
| Search many portals, guess keywords | Enter a profile once and see relevant schemes together |
| Read long notifications to check eligibility | See matched and unmatched criteria side by side |
| Depend on agents or middlemen | Use a free tool that links only to official portals |
| Miss schemes outside the obvious ones | Surface schemes the person did not know to look for |
| Type everything manually | Upload a text-based PDF to pre-fill age and income suggestions |
| Get stuck on jargon | Ask the assistant in plain language and get a simple explanation |

**Example.** A 19-year-old first-year student from Andhra Pradesh, OBC category, family income under 2.5 lakh, enters those details. The platform lists central and state scholarships and subsidies that fit, marks which criteria matched, explains the benefit in simple words, and links to the official portal for each. The student walks away with a shortlist and the correct places to apply.

---

## 6. Feature Set

### Implemented in the MVP

| Feature | Description |
|---|---|
| Scheme and scholarship browsing | Explore schemes by category without an account |
| Profile-based discovery | Submit a profile and receive potentially eligible schemes |
| Eligibility matching | Rule-based matching using available scheme records |
| AI assistant | Natural-language guidance via Gemini, with a local fallback when no key is set |
| Document parsing | Extract possible age and income from text-based PDFs |
| Accounts | Register, log in, and maintain a session with HTTP-only cookies |
| Health monitoring | Actuator health endpoint |

### Planned

| Feature | Description |
|---|---|
| Multilingual assistance | Telugu, Hindi, and other Indian languages |
| Voice-based discovery | Speak a question and hear the answer |
| OCR | Read scanned certificates and income documents |
| Weighted matching | Rank by how closely a profile fits, not only pass/fail |
| Deadline alerts | Notify users before a scheme closes |
| Saved profiles and bookmarks | Return later without re-entering details |
| Wider coverage | More central and state schemes, verified against official sources |

---

## 7. User Journey

```mermaid
flowchart LR
    A[Visit site] --> B{Has account?}
    B -- No --> C[Browse schemes anonymously]
    B -- Yes --> D[Log in]
    C --> E[Enter profile or ask a question]
    D --> E
    E --> F{Input type}
    F -- Form --> G[Profile validated]
    F -- Question --> H[Assistant interprets intent]
    F -- PDF --> I[Extract age and income suggestions]
    I --> G
    G --> J[Eligibility matching]
    H --> J
    J --> K[Results with reasons]
    K --> L[Plain-language explanation]
    L --> M[Open official portal]
    M --> N[Apply on government site]
```

---

## 8. System Architecture

```mermaid
flowchart TB
    subgraph Client[Client Layer]
        UI[React + Vite single-page app]
    end

    subgraph Backend[Spring Boot Backend - Java 21]
        SEC[Spring Security<br/>BCrypt and session cookies]
        CTRL[REST controllers]
        subgraph Services[Service and Agent Layer]
            ORCH[Orchestrator]
            PROF[Profile Agent]
            DOC[Document Agent]
            MATCH[Matching Agent]
            ADV[Advisor Agent]
            GUARD[Safety and Verification Guard]
        end
    end

    subgraph Data[Data Layer]
        DB[(MongoDB / Atlas)]
    end

    subgraph External[External]
        GEM[Google Gemini API - optional]
        GOV[Official government portals]
    end

    UI <--> SEC
    SEC --> CTRL
    CTRL --> ORCH
    ORCH --> PROF
    ORCH --> DOC
    ORCH --> MATCH
    ORCH --> ADV
    ADV --> GUARD
    MATCH <--> DB
    CTRL <--> DB
    ADV -. if key configured .-> GEM
    UI -. outbound link .-> GOV
```

### Layer responsibilities

| Layer | Responsibility |
|---|---|
| Presentation | Forms, scheme cards, chat interface, document upload |
| API | Stateless REST endpoints, validation, error handling |
| Service and agent | Single-purpose components that each own one task |
| Persistence | MongoDB collections for schemes, categories, and users |
| Integration | Optional Gemini client; the API key never leaves the backend |

### Deployment view

```mermaid
flowchart LR
    Browser[User browser] -->|HTTPS| FE[Frontend static host]
    FE -->|REST + cookie| BE[Spring Boot service]
    BE --> Atlas[(MongoDB Atlas)]
    BE -. optional .-> Gemini[Gemini API]
```

---

## 9. Agentic Workflow

The system is organised as a set of specialised agents, each with one responsibility, coordinated by an Orchestrator. This keeps behaviour explainable, testable, and easy to extend.

### Agent roster

| Agent | Responsibility | Input | Output | Implementation approach |
|---|---|---|---|---|
| Orchestrator | Detects what the user wants and routes to the right agents | User request | Selected pipeline | Service-level routing logic |
| Profile Agent | Validates and normalises profile data | Form values or extracted fields | Structured profile | Validation rules |
| Document Agent | Extracts possible age and income from text-based PDFs | Uploaded PDF | Suggested profile fields for user confirmation | PDF text extraction and pattern detection |
| Matching Agent | Evaluates the profile against each scheme's rules | Profile and scheme records | Ranked matches with matched and unmatched criteria | Deterministic rule engine over MongoDB |
| Advisor Agent | Explains results and answers questions in plain language | Profile, matches, question | Natural-language answer | Gemini when configured, local guidance otherwise |
| Safety and Verification Guard | Appends verification notices and prevents collection of sensitive data | Draft answer | Final answer with disclaimers and official links | Policy rules |

### Pipeline

```mermaid
flowchart LR
    U[Citizen] --> O{Orchestrator}
    O -- upload --> D[Document Agent]
    O -- form --> P[Profile Agent]
    O -- question --> A[Advisor Agent]
    D --> P
    P --> M[Matching Agent]
    M <--> S[(Scheme database)]
    M --> A
    A --> K{Gemini key set?}
    K -- yes --> G[Generated explanation]
    K -- no --> L[Local guidance fallback]
    G --> V[Safety Guard]
    L --> V
    V --> R[Matches, explanation, official link]
```

### Design principles

1. **Eligibility is never decided by the language model.** The Matching Agent is rule-based, so results are reproducible and auditable.
2. **The model is used for explanation and conversation only,** which limits hallucination risk to wording, not to the eligibility decision.
3. **The AI layer is optional.** Without an API key, the assistant falls back to local guidance and the application still works.
4. **A human confirms extracted data.** Document values are suggestions, not facts.
5. **The final step is always on the official portal.**
6. **New agents plug into the Orchestrator** without rewriting existing ones.

### State flow

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> IntentDetection: user action
    IntentDetection --> DocumentParsing: upload
    IntentDetection --> ProfileCollection: form submit
    IntentDetection --> Conversation: chat message
    DocumentParsing --> ProfileCollection: fields extracted
    ProfileCollection --> Matching: profile valid
    Matching --> Explanation: matches ready
    Conversation --> Explanation: context assembled
    Explanation --> SafetyCheck
    SafetyCheck --> Respond
    Respond --> Idle
```

---

## 10. Eligibility Matching Design

Each scheme record carries structured eligibility criteria. The Matching Agent evaluates the profile against every criterion and records the outcome per criterion.

| Criterion | Example rule | Evaluation |
|---|---|---|
| Age | 18 to 25 | Range check |
| Annual family income | Below 2,50,000 | Threshold check |
| Social category | SC, ST, OBC | Set membership |
| Gender | Female only | Equality check |
| State of residence | Andhra Pradesh | Equality or "all India" |
| Education level | Undergraduate | Level match |

**Output per scheme**

- Overall status: likely eligible, partially matched, or not matched.
- List of matched criteria.
- List of unmatched or unknown criteria.
- Official source link.

Showing the reason for each result builds trust and tells the user exactly what to verify. If a profile field is missing, the criterion is reported as "unknown" rather than silently passing or failing.

---

## 11. Sequence Flows

### Profile matching

```mermaid
sequenceDiagram
    actor U as Citizen
    participant FE as Frontend
    participant API as POST /api/schemes/match
    participant M as Matching Agent
    participant DB as MongoDB

    U->>FE: Enter profile
    FE->>API: Profile JSON
    API->>M: Validate and evaluate
    M->>DB: Load candidate schemes
    DB-->>M: Scheme records
    M->>M: Apply rules and collect reasons
    M-->>API: Ranked matches with reasons
    API-->>FE: Response
    FE-->>U: Scheme cards with official links
```

### Assistant guidance

```mermaid
sequenceDiagram
    actor U as Citizen
    participant FE as Frontend
    participant API as POST /api/assistant
    participant A as Advisor Agent
    participant DB as MongoDB
    participant G as Gemini
    participant S as Safety Guard

    U->>FE: Ask a question
    FE->>API: Question and optional profile
    API->>A: Build context
    A->>DB: Retrieve relevant schemes
    DB-->>A: Grounding data
    alt Gemini configured
        A->>G: Grounded prompt
        G-->>A: Generated answer
    else No key
        A->>A: Local guidance
    end
    A->>S: Draft answer
    S-->>API: Answer with verification notice
    API-->>FE: Response
    FE-->>U: Plain-language guidance
```

### Document parsing

```mermaid
sequenceDiagram
    actor U as Citizen
    participant FE as Frontend
    participant API as POST /api/documents/parse
    participant D as Document Agent

    U->>FE: Upload text-based PDF
    FE->>API: Multipart file
    API->>D: Extract text
    D->>D: Detect age and income patterns
    D-->>API: Suggested fields and warnings
    API-->>FE: Extracted values
    FE-->>U: Pre-filled profile to confirm or edit
```

---

## 12. Data Model

```mermaid
erDiagram
    USER {
        string id PK
        string email UK
        string passwordHash
        datetime createdAt
    }
    CATEGORY {
        string id PK
        string name
        string description
    }
    SCHEME {
        string id PK
        string name
        string categoryId FK
        string description
        string benefits
        object eligibility
        date deadline
        string officialUrl
        string level
    }
    CATEGORY ||--o{ SCHEME : groups
```

Scheme records in the repository are starter examples. Production use requires a verified, regularly refreshed dataset.

---

## 13. Security, Privacy and Trust

| Area | Approach |
|---|---|
| Passwords | Hashed with BCrypt; never stored in plain text |
| Sessions | HTTP-only cookies, not readable from JavaScript |
| Secrets | MongoDB URI and Gemini key are held on the backend only, loaded from environment variables or a git-ignored properties file |
| Sensitive data | Users are warned not to share Aadhaar numbers, bank details, passwords, or OTPs |
| Uploaded documents | Parsed for age and income suggestions only |
| Application custody | Applications are never submitted through this platform |
| Anonymous access | Browsing requires no account |
| Demo account | Created only under the local profile for testing |

**Trust measures.** Every scheme links to its official source, every AI answer carries a verification notice, and the platform states clearly that it is not a government website.

---

## 14. Non-Functional Requirements

| Attribute | Target |
|---|---|
| Cost | Runs on free tiers (Atlas free cluster, optional Gemini free quota) |
| Availability | Core browsing and matching work without any external AI service |
| Performance | Matching over the scheme set returns in under a second for the MVP data size |
| Accessibility | Plain language, responsive layout, keyboard-friendly forms |
| Maintainability | Single-purpose agents, tests for the backend, reproducible builds |
| Portability | Local run with Maven and npm; Docker Compose provided |
| Observability | Health endpoint exposed through Spring Actuator |

---

## 15. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite |
| Backend | Java 21, Spring Boot |
| Database | MongoDB Community Server or MongoDB Atlas |
| AI | Google Gemini API (optional) |
| Authentication | Spring Security, BCrypt, HTTP-only session cookies |
| Build and test | Maven, npm |
| Operations | Spring Actuator, Docker Compose |

---

## 16. Project Structure

```text
SchemeSaathiAI/
|-- frontend/              React + Vite single-page application
|-- backend/               Spring Boot REST API, agent and service layer
|-- docker-compose.yml     Local container setup
`-- README.md
```

---

## 17. Getting Started

### Prerequisites

- Java 21
- Maven
- Node.js 20 or later
- MongoDB Community Server or MongoDB Atlas

### Run the backend

```bash
cd backend
mvn spring-boot:run
```

### Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

### Demo login (local profile only)

| Field | Value |
|---|---|
| Email | demo@schemesaathi.local |
| Password | SchemeSaathiDemo! |

This account is created on first startup and is intended for local testing only.

---

## 18. Configuration

### MongoDB Atlas

1. Create an Atlas cluster.
2. Create a database user with appropriate permissions.
3. Configure Network Access so the backend can connect.
4. Copy the connection URI.
5. Set it in `backend/local-secrets.properties` or as an environment variable:

```bash
MONGODB_URI=mongodb+srv://<database-user>:<encoded-password>@<cluster-host>/schemesaathi
```

The application uses the `schemesaathi` database.

### Gemini (optional)

```bash
GEMINI_API_KEY=your-api-key
```

Keep this key on the backend. Without it, the assistant provides localized general guidance instead of AI-generated answers.

Never commit database credentials, API keys, or `.env` files to GitHub.

---

## 19. API Reference

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | /api/categories | List discovery categories | Public |
| GET | /api/schemes | Browse available schemes | Public |
| POST | /api/schemes/match | Match a user profile | Public |
| POST | /api/assistant | Get assistant guidance | Public |
| POST | /api/documents/parse | Extract information from documents | Public |
| POST | /api/auth/register | Register an account | Public |
| POST | /api/auth/login | Log in | Public |
| GET | /api/auth/me | Get current account | Session |
| POST | /api/auth/logout | Log out | Session |
| GET | /actuator/health | Application health | Public |

Illustrative match request (confirm field names against the backend DTOs):

```http
POST /api/schemes/match
Content-Type: application/json

{
  "age": 19,
  "annualIncome": 240000,
  "category": "OBC",
  "gender": "Female",
  "state": "Andhra Pradesh",
  "education": "Undergraduate"
}
```

---

## 20. Testing Strategy

| Level | Scope | Command |
|---|---|---|
| Backend unit and integration | Matching rules, auth, controllers | `mvn test` |
| Frontend build verification | Compilation and bundling | `npm run build` |
| Manual scenarios | Student, farmer, parent profiles; scanned PDF rejection; no-API-key fallback | Documented test cases |

Recommended additions: rule-engine test cases for boundary values (exact income threshold, age limits), and contract tests for each endpoint.

---

## 21. Project Plan and Phases

```mermaid
gantt
    title SchemeSaathi AI delivery plan
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y
    section Phase 1 - MVP
    Core API, auth, scheme browsing      :done, p1a, 2026-09-01, 30d
    Profile matching and assistant       :done, p1b, after p1a, 30d
    Document parsing for text PDFs       :done, p1c, after p1b, 15d
    section Phase 2 - Data and Quality
    Verified scheme dataset expansion    :p2a, 2027-01-01, 45d
    Weighted matching and test coverage  :p2b, after p2a, 30d
    section Phase 3 - Access
    Multilingual assistant               :p3a, after p2b, 45d
    OCR for scanned documents            :p3b, after p3a, 30d
    Voice-based discovery                :p3c, after p3b, 30d
    section Phase 4 - Engagement
    Saved profiles and bookmarks         :p4a, after p3c, 21d
    Deadline alerts                      :p4b, after p4a, 30d
```

Dates are indicative and should be adjusted to the team's actual schedule.

| Phase | Objective | Exit criteria |
|---|---|---|
| 1. MVP | Working end-to-end discovery flow | Browse, match, assistant, and document parse all functional locally |
| 2. Data and quality | Trustworthy, broader data | Scheme records verified against official sources; automated rule tests |
| 3. Access | Reach users who are excluded today | Regional language support, scanned document reading, voice input |
| 4. Engagement | Bring users back | Saved profiles and deadline reminders |

---

## 22. Success Metrics

| Metric | Why it matters |
|---|---|
| Time from landing to first relevant scheme | Measures the core value proposition |
| Percentage of sessions that end with an official-portal click | Measures whether discovery turns into action |
| Match precision against manually verified cases | Measures rule engine correctness |
| Share of assistant answers that include a verification notice | Measures safety compliance |
| Document parse success rate on text PDFs | Measures extraction quality |
| Coverage: number of verified schemes by state and category | Measures usefulness breadth |

---

## 23. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Outdated or incorrect scheme data | Verified dataset, last-verified date per record, prominent official-link verification notice |
| Incorrect eligibility shown as definite | Rule-based engine, "informational only" labelling, unknown criteria shown explicitly |
| Model hallucination in explanations | Ground answers in stored scheme data; eligibility never delegated to the model |
| Users share sensitive identifiers | Clear warnings, no collection of Aadhaar, bank details, or OTPs |
| API cost or quota exhaustion | Optional AI layer with a local fallback |
| Impersonation of a government site | Explicit disclaimer; links only to official portals |
| Low digital literacy of target users | Plain language, multilingual and voice support on the roadmap |

---

## 24. Limitations

- Scheme records are starter examples, not a complete or live government database.
- Eligibility matching is informational and is not an official determination.
- Document parsing supports text-based PDFs only and does not perform OCR on scanned images.
- Verify eligibility, deadlines, benefits, and application details on the linked official portals.

---

## 25. Future Scope

- Expanded, verified central and state scheme database with automated freshness checks.
- Multilingual AI assistance across major Indian languages.
- Voice-based scheme discovery for low-literacy users.
- Improved document extraction with OCR.
- More advanced, weighted eligibility matching.
- Community facilitator mode for volunteers and service centres helping many users.
- Additional state and central government scheme coverage.

---

## 26. Disclaimer

SchemeSaathi AI is an independent discovery and information platform. It is not an official government website and does not represent any government department. Eligibility results are informational only. Always verify scheme information through official portals before applying.
