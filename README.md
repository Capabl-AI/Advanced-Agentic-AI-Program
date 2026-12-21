# Advanced Agentic AI Program

**One semester · 40 hours · 7 on-campus days**

The program moves from Python and a first model call to a tested, explainable AI portfolio. Students build two individual projects and one team project, and complete three AI mock interviews. The Python and environment setup guide (3–4 hours) is pre-work, outside the 40 hours.

Start with the seven-day teaching plan below. Use the repository map to find the code for each lesson. The reference backend includes a teaching assistant, homework generator and MCP-powered research assistant; students apply those patterns to build their own projects.

## Contents

- [Program arc](#program-arc)
- [Day-by-day mentor runbook](#day-by-day-mentor-runbook)
- [Mock interviews and assessment](#mock-interviews-and-assessment)
- [Repository map](#repository-map)
- [Run the reference backend locally](#run-the-reference-backend-locally)
- [Mentor delivery guidelines](#mentor-delivery-guidelines)

## Program arc

Six 6-hour days plus one 4-hour day. Run them weekly across a semester or adapt the cadence to the academic calendar. Allow 15 minutes each training day for interview questions on the day's topic.

| Day | What students learn and practise | Deliverable |
| --- | --- | --- |
| **1 · Python and LLMs (6 h)** | Functions, classes, decorators, exceptions, JSON and APIs; Git/GitHub; first local and hosted model calls with Ollama and Gemini; structured output with Pydantic. | A résumé and job-description matcher published on GitHub. |
| **2 · Ground: RAG (6 h)** | Load and chunk documents, generate embeddings, retrieve with LangChain and Chroma, cite sources, handle missing answers, and use a 20-question test set to improve retrieval. | **Project 1:** Company Research Assistant with citations and a measured accuracy score. |
| **3 · Act: tools and agents (6 h)** | Design tool schemas, trace a ReAct-style tool loop, call a real jobs API, and use SQL to track applications. | First version of the Job Search Agent using a résumé and live job data. |
| **4 · Control: reliable agents (6 h)** | LangGraph state, nodes and routing; guardrails and prompt injection awareness; human approval gates; build an MCP tool server; introduce multi-agent handoffs and A2A. | A controlled agent workflow with an MCP tool and an approval step. |
| **5 · Ship: deployment and observability (6 h)** | Serve the agent through FastAPI, add a simple interface, protect API keys, review and test generated code, and inspect traces with LangSmith. | **Project 2:** A working Job Search Agent with an interface, SQL tracking, and a runnable README. Share a hosted URL only if hosting is arranged. |
| **6 · Compete: hackathon (6 h)** | Teams of 3–4 scope a real problem, divide work, combine retrieval and tools, and defend the design in a live demo. | **Project 3:** A working team agent and technical presentation. |
| **7 · Present: portfolio and interviews (4 h)** | Write evidence-based résumé bullets, clean up GitHub repos, deliver a two-minute project pitch, and practise explaining design decisions. | A GitHub portfolio, project pitch, and final AI mock interview. |

## Day-by-day mentor runbook

### Day 1: Python and LLMs

1. **Open with a model call.** Run a short prompt locally in Ollama and against Gemini. Show where the prompt, response and errors appear.
2. **Apply Python to the workflow.** Revisit functions, classes, decorators and exceptions in the context of a small model client. Read a JSON fixture, build a request and handle an invalid response.
3. **Build the matcher.** Take a synthetic résumé and job description, ask for matched skills, missing evidence and a short explanation, and validate the result with Pydantic. Keep model credentials outside Git.
4. **Wrap up.** Each student shows a valid result, demonstrates one failure case and commits their code and run instructions to their workshop repo.

### Day 2: Retrieval-augmented generation

1. **Draw the pipeline first.** Start with a question the model cannot answer from the prompt alone. Trace loading, chunking, embedding, indexing, retrieval and answer generation on the board.
2. **Build the retrieval path.** Walk through the [embedding service](App/service/embedding_service.py), then have students index a small set of company documents with LangChain and Chroma.
3. **Make answers verifiable.** Return source references and explicitly say when the documents do not support an answer. Run the same 20 questions before and after one retrieval change; record the scores and explain one remaining miss.
4. **Wrap up.** Demo the Company Research Assistant and run the baseline mock interview after the session.

### Day 3: Tools and agents

1. **Demo a tool in isolation.** Define arguments and a return shape, then execute the tool before connecting it to a model. Use the [teaching assistant](App/agents/ta_agent.py) as the reference for local retrieval and web search tools.
2. **Build the agent loop.** Follow the [routing workflow](App/service/ta_workflow_service.py) to see how a model requests a tool, receives the result and decides whether to continue.
3. **Build the Job Search Agent.** Connect a live jobs API, use the résumé to filter results and store application-tracking entries in SQL. Let students inspect an empty result or API failure rather than hiding it.
4. **Wrap up.** Show a complete search and verify that a saved tracking entry is still there after restarting the app.

### Day 4: Reliable agent workflows

1. **Map the decisions.** Draw the LangGraph state, nodes and routes. Use the [homework workflow](App/service/homework_workflow_service.py) to explain a question-to-answer handoff.
2. **Put approval in the workflow.** Make an important action wait for an explicit decision. Verify that approval continues the workflow and rejection does not perform the action.
3. **Add a tool through MCP.** Inspect how the [reference backend](App/main.py) discovers tools from an MCP server. In the lab, expose a small tool and connect a client to it. Discuss prompt-injection awareness, multi-agent handoffs and where A2A fits.
4. **Wrap up.** Demo a normal run, a rejected action and a tool failure without losing track of workflow state.

### Day 5: Deployment and observability

1. **Turn the agent into an app.** Serve it through FastAPI and connect a simple browser interface. Start from the [reference entry point](App/main.py) and use the local run instructions below.
2. **Make it diagnosable.** Inspect a successful LangSmith trace and a failing trace. Identify which step went wrong, then review and test the code that handles it.
3. **Prepare it for someone else to run.** Keep keys server-side and write a short setup guide. Demo locally by default; publish a URL only if the campus has an approved hosting environment.
4. **Wrap up.** Demo the finished Job Search Agent and run the technical mock interview after the session.

### Day 6: Hackathon

1. **Scope the build.** Form teams of three or four. Pick a real problem, name the user, and agree on one journey the team can demo before the day ends.
2. **Build and test.** Split ownership of data, tools, workflow and interface. Have mentors review the first end-to-end attempt before teams polish individual pieces.
3. **Submit and defend.** Show the working agent, explain where its information comes from, and describe a trade-off or limitation. Submit the repo and instructions needed to run it.

### Day 7: Portfolio and interviews

1. **Package the work.** Clean up the project repos, write accurate résumé bullets and make each README explain what the app does and how to run it.
2. **Practise the two-minute pitch.** Cover the user problem, the design, one difficult decision and the result. Then answer a follow-up about how the work was tested.
3. **Finish the interview loop.** Run the final mock interview. Compare it with the earlier attempts and have each learner rewrite and practise one weak answer.

## Mock interviews and assessment

Browser-based voice practice; no phone call is needed. Each interview produces a scorecard, identifies three answers to improve, and has the learner rewrite and rehearse one answer.

| Interview | When | Duration | Focus |
| --- | --- | --- | --- |
| Baseline | After Day 2 | 15 min | Introduction, Python, SQL, OOP, and Project 1 |
| Technical | After Day 5 | 20 min | RAG, agents, and explaining your code |
| Full interview | Day 7 | 25 min | Target role, both individual projects, and HR questions |

**Assessment (100 marks):** RAG project 20; Job Search Agent 25; hackathon 30; mock interviews 15; core-concepts quiz 10. Evaluate what runs, how well students can explain it, and how they improve between interviews.

**Campus setup:** reliable internet, projector and power; laptops with at least 8 GB RAM (Colab is the fallback for low-spec machines); headsets with microphones; a faculty coordinator. Plan for 60 students per trainer, or up to 120 with an additional support trainer. BCA can use starter code and extra Python practice; other engineering branches can choose domain-specific hackathon problems; multi-agent builds are a stretch goal for CSE, IT and MCA.

## Repository map

| Day | Start here | What this example demonstrates |
| --- | --- | --- |
| 1 | [Teaching assistant agent](App/agents/ta_agent.py) | An example model configuration. The standalone matcher, Ollama/Gemini labs, and Pydantic exercise are not bundled here. |
| 2 | [Embedding and retrieval service](App/service/embedding_service.py), [sample C curriculum PDF](assets/Let%20us%20c%20-%20Summary.pdf) | Split, embed, index and retrieve text. Students supply company documents, citations, missing-answer behaviour and their 20-question evaluation set. |
| 3 | [Teaching assistant tools](App/agents/ta_agent.py), [tool-routing workflow](App/service/ta_workflow_service.py) | A model that can retrieve from documents or use web search. The jobs API, résumé handling and SQL tracker are student project work. |
| 4 | [Homework workflow](App/service/homework_workflow_service.py), [Research assistant workflow](App/service/ra_workflow_service.py), [MCP client setup](App/main.py) | A sequential question-to-answer handoff and a client that discovers tools over MCP. The MCP server implementation, approval gates and A2A are instructional work, not bundled features. |
| 5 | [FastAPI entry point](App/main.py), [Dockerfile](Dockerfile) | Local HTTP and container delivery. A dedicated UI, LangSmith integration, and a hosted classroom environment are not bundled here. |
| 6–7 | Reuse patterns from Days 2–5 | Teams bring their own data and problem statement. Portfolio and interview guidance is in the schedule above; no interview client is included. |

## Run the reference backend locally

Use **Python 3.11** from the repository root. The current reference uses **Groq**; Ollama and Gemini are curriculum tools, not credentials for this service.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, run `.\.venv\Scripts\Activate.ps1` instead of the `source` line.

Create a local `.env` file with `GROQ_API_KEY=your_key_here`. The teaching assistant uses DuckDuckGo for web search; Tavily is a dependency of the separate research tool server, not a key the local API requires. Do not commit this file. The first embedding run may download a model.

```bash
python -m uvicorn App.main:app --host 127.0.0.1 --port 8000
```

With the server running, open [OpenAPI docs](http://127.0.0.1:8000/docs) or try these in a second terminal:

```bash
curl --fail http://127.0.0.1:8000/test-api
curl --fail http://127.0.0.1:8000/embed_pdf
curl --fail 'http://127.0.0.1:8000/generate-homework/Pointers'
```

Index the sample PDF once before trying retrieval on a new local database; this reference ingestion route adds documents on each run. The homework endpoint demonstrates the sequential workflow; `/run-llm/{query}` is the teaching assistant route. `/generate_research_summary/{query}` uses tools from the remote MCP server configured in `App/main.py`; verify tool availability at startup before a live class. The server's source is not part of this repository.

For an optional local container demo:

```bash
docker build -t advanced-agentic-ai .
docker run --rm --env-file .env -p 127.0.0.1:8080:8080 advanced-agentic-ai
```

Use [the container API docs](http://127.0.0.1:8080/docs) to check it. The reference endpoints are for classroom development, not open public access. Before hosting, protect inference and ingestion, restrict browser origins, and set spending limits on model keys.

## Mentor delivery guidelines

- **Start from a working example.** Demo the smallest useful version, then give learners time to build their own version before adding another tool.
- **Keep the reference and student builds distinct.** This repo demonstrates patterns with curriculum documents. Students choose their own fixtures and implement the résumé matcher, company research and job search exercises in their workshop repositories.
- **Close each training day with a walkthrough.** Reserve the planned 15 minutes for interview questions about that day's work. Ask students to explain one choice they made, not just show the final screen.
- **Have a fallback.** Prepare starter code or Colab for setup problems. If a hosted API or campus deployment is unavailable, use a local demo or sample fixture and say which part wasn't exercised live.
