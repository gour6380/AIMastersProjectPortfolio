# Agentic AI

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects build agentic workflows for travel planning, technical project management, game research, and paper-supply operations. Across these repositories, the work emphasizes tool use, structured schemas, retrieval from local knowledge bases, specialist-agent routing, evaluation loops, and deterministic business logic around LLM-driven planning.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/AgentsVilleTripPlanner) | Plans and revises itineraries with structured agent workflows. |
| Project 2 | [Repository](https://github.com/gour6380/AgenticProjectManagementWorkflow) | Turns a product specification into delivery-ready planning artifacts. |
| Project 3 | [Repository](https://github.com/gour6380/UdaPlayAgent) | Answers video-game research questions with local retrieval and web fallback. |
| Project 4 | [Repository](https://github.com/gour6380/PaperOperationsMultiAgentSystem) | Coordinates inventory, quoting, and fulfillment agents for paper-supply requests. |

### Project Details

#### Project 1: AgentsVille Trip Planner

**High-level goal:** Generate, evaluate, and revise a June 10-12, 2025 AgentsVille itinerary that respects dates, budget, traveler interests, weather, activity availability, and later traveler feedback.

**Technologies used:** Python, Jupyter Notebook, GPT-4.1 Mini, OpenAI API, Pydantic `VacationInfo`/`Traveler`/`TravelPlan` schemas, pandas, numexpr, json_repair, mocked weather and activity data, ReAct-style tools

**Scope:** The notebook retrieves mocked weather forecasts and dated activity listings from `project_lib.py`, prompts an itinerary agent for structured JSON, and evaluates date alignment, total cost, budget compliance, interest coverage, event fidelity, and weather suitability. A second ReAct-style agent uses calculator, activity lookup, evaluation, and final-answer tools to repair the initial weather conflict and satisfy feedback requiring at least two activities per day.

#### Project 2: Agentic Project Management Workflow

**High-level goal:** Convert an Email Router product specification into user stories, grouped product features, and detailed engineering tasks through a reusable technical-project-management agent workflow.

**Technologies used:** Python 3.13, OpenAI chat completions and embeddings APIs, python-dotenv, pandas, NumPy, direct prompt agents, RAG knowledge agents, routing agents, evaluation agents, action-planning agents

**Scope:** Phase 1 implements and tests reusable agent classes in `workflow_agents/base_agents.py`, including direct, augmented, knowledge-augmented, RAG, evaluation, routing, and action-planning patterns. Phase 2 applies those agents to `Product-Spec-Email-Router.txt`, routes work across Product Manager, Program Manager, and Development Engineer roles, and saves workflow evidence in the `outcomes/` directory.

#### Project 3: UdaPlay Agent

**High-level goal:** Build a video-game research assistant that answers questions from a local knowledge base when possible and falls back to live web search when internal retrieval is insufficient.

**Technologies used:** Python, Jupyter Notebook, ChromaDB persistent vector store, Tavily web search, local structured game dataset, retrieval tools, reasoning tools, custom agent loop

**Scope:** The project is split into an ingestion stage that embeds a small structured game dataset into ChromaDB and an agent stage that uses local retrieval, reasoning, and web-search tools. The workflow is designed for questions about game release dates, publishers, platforms, and related metadata, returning sourced answers while escalating to Tavily when the vector store does not contain enough context.

#### Project 4: Paper Operations Multi-Agent System

**High-level goal:** Process paper-supply customer requests by coordinating inventory checks, restock planning, quote generation, fulfillment decisions, and transaction logging.

**Technologies used:** Python 3.10+, pydantic-ai, Pydantic models, SQLite, SQLAlchemy, pandas, NumPy, python-dotenv, seeded CSV quote requests and quotes

**Scope:** The single-file implementation loads 100 historical requests and 100 quote records into SQLite, seeds inventory and transactions, and routes each request through an orchestrator plus inventory, quote, and fulfillment agents. It supports item normalization, supplier delivery estimates, deterministic markup and discount rules, restock recording, fulfillment logging, workflow diagram documentation, and `test_results.csv` output for 20 sample scenarios.

## Certificate

![Certificate](../../certificates/images/agentic-ai.png)
