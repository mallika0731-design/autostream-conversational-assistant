# Autostream_Agent_Dashboard

A local-first conversational ML dashboard for intent detection, stateful lead qualification, and retrieval-backed product responses.

## Overview

Autostream_Agent_Dashboard is a notebook-based conversational machine learning system designed to simulate a production-style sales assistant. It combines intent routing, conversation state tracking, and structured lead capture to create a realistic product discovery workflow.

Unlike a generic chatbot demo, this project is engineered around a clear machine learning interaction loop:
1. detect user intent,
2. route the request to the correct response path,
3. preserve state across turns,
4. qualify high-intent users,
5. and return contextual product information.

The full experience runs locally in a Jupyter notebook using Python and `ipywidgets`, with no external API dependency.

## Problem Statement

Most chatbot demos only generate static or repetitive replies and fail to model real product workflows. They do not show how a conversational system can preserve context, track state, and transition from information delivery to lead qualification.

This project addresses that gap by implementing a lightweight but realistic conversational ML pipeline that behaves like a business-facing sales assistant. The assistant responds differently to greetings, pricing questions, feature requests, policy questions, and signup intent, making the notebook suitable for portfolio, interview, and recruiter review.

## ML Framing

This project is intentionally structured like an applied ML system rather than a simple rules demo.

### 1. Intent detection
User messages are mapped into intent categories such as:
- greeting,
- pricing,
- features,
- policies,
- high-intent signup,
- fallback.

The routing is keyword-driven in the current version, but the architecture is designed so it can later be replaced with a trained classifier.

### 2. Stateful dialogue management
The notebook uses a persistent state object to track:
- current intent,
- lead capture progress,
- conversation history,
- captured name,
- captured email,
- captured platform,
- and lead completion status.

This allows the assistant to behave consistently across turns instead of resetting after each query.

### 3. Retrieval-backed response flow
The assistant provides contextual product information when users ask about pricing, features, or policies. This makes the demo feel more realistic and closer to a retrieval-augmented assistant, even though it remains fully local and lightweight.

### 4. Sequential lead qualification
When the assistant detects strong purchase intent, it enters a structured lead collection state and asks for:
- name,
- email,
- platform.

This simulates a practical conversion funnel often used in real sales and support systems.

## Technical Architecture

The notebook is organized into a clean ML-style pipeline:

### Data flow
1. User enters a message.
2. The message is normalized.
3. Intent is detected.
4. The conversation manager selects the appropriate response path.
5. The state object is updated.
6. The UI is refreshed with the latest conversation and lead status.

### Core components
- `ConversationState`: stores all dynamic interaction data.
- `process_turn()`: main response and routing function.
- `retrieve_context()`: returns product knowledge snippets.
- `ipywidgets` UI: renders a notebook-based interactive dashboard.
- HTML/CSS styling: creates a polished recruiter-friendly presentation layer.

### Design philosophy
The system is deliberately simple at the algorithmic level but strong in product structure. That makes it useful for demonstrating:
- applied ML thinking,
- modular code design,
- conversational workflow logic,
- and deployment-aware notebook engineering.

## Key Features

### Intent-aware responses
The assistant can distinguish between different user goals and respond appropriately:
- greeting path,
- pricing path,
- feature path,
- policy path,
- signup path.

### Conversation state persistence
State is preserved across multiple turns so the assistant can remember whether it has already collected the user’s name, email, or platform.

### Lead capture workflow
The assistant switches from informational mode to qualification mode when the user expresses interest in trying the Pro plan.

### Local-only execution
The project does not depend on external APIs, making it reproducible, inspectable, and easy to demo offline.

### Recruiter-friendly UI
The dashboard highlights:
- conversation history,
- current intent,
- lead capture stage,
- and interaction progress.

## Why This Is ML-Grade

This project is ML-grade because it demonstrates the **full interaction logic** of a real conversational system, not just the output text.

It includes:
- structured intent handling,
- stateful dialogue management,
- contextual retrieval behavior,
- user journey progression,
- and product-oriented system design.

Even though the current implementation is lightweight and rule-based, the architecture reflects real ML product patterns and can easily evolve into a more advanced intent classifier or embedding-based assistant.

## Demo Behavior

A typical interaction looks like this:

- `hi` → greeting response.
- `pricing` → plan details and pricing context.
- `features` → feature breakdown.
- `policies` → refund and support policy context.
- `I want to try the Pro plan` → lead qualification starts.
- `name` → assistant asks for email.
- `email` → assistant asks for platform.
- `platform` → lead is captured successfully.

This makes the notebook suitable for showcasing conversational flow, business logic, and structured user capture.

## Tech Stack

- Python
- Jupyter Notebook
- ipywidgets
- HTML/CSS
- Rule-based intent routing
- Stateful conversation management
- Lightweight context retrieval

## Notebook Workflow

The notebook typically follows this order:
1. Import libraries.
2. Define the conversation state class.
3. Define helper functions.
4. Implement `process_turn()`.
5. Build the dashboard UI.
6. Run the live interaction demo.

This structure keeps the project easy to read and easy to extend.

## Extensions For Future Versions

This project can be upgraded into a stronger ML system by adding:
- a trained intent classification model,
- semantic search with embeddings,
- RAG over product documentation,
- lead persistence in CSV or SQLite,
- analytics for user behavior,
- and a Streamlit deployment layer.

## Recruiter Value

This project is useful for recruiters because it shows more than code execution. It shows that you can:
- design a machine learning workflow,
- manage conversation state,
- build a usable interface,
- think like a product engineer,
- and present a clean end-to-end demo.

That combination makes it stronger than a basic chatbot notebook.

## How To Run

1. Open the notebook.
2. Run the setup cells.
3. Run the state and helper function cells.
4. Run the `process_turn()` cell.
5. Run the UI cell.
6. Start chatting with the assistant.

## Suggested Prompts

Try:
- `hi`
- `pricing`
- `features`
- `policies`
- `I want to try the Pro plan`

## Author

Mallika Bhardwaj
