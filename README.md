# Undersea Fiber-Optic Cable Repair & ROV Mission Dispatch using Agentic AI

An intelligent, multi-agent underwater mission planning and safety management system designed to investigate submarine fiber-optic cable faults and coordinate Remotely Operated Vehicle (ROV) repair missions.

This project simulates a real-world offshore marine control center scenario where a seabed sensor detects a sudden signal drop in an undersea internet cable. The AI-powered workflow processes fault alerts, validates marine zones, evaluates live ocean conditions, selects suitable ROVs, and generates a safe underwater repair mission plan.

The system uses **LangChain and LangGraph** to build a stateful, graph-based agent workflow with tool calling, structured outputs, independent safety evaluation, bounded revision cycles, persistent memory, and human-in-the-loop approval.

## Key Features

- **Fault Alert Ingestion:** Receives seabed sensor alerts containing depth, cable kilometer markers, and water pressure readings.
- **Prompt Chain Processing:** Uses LangChain prompt templates, chat models, and runnable sequences to normalize and summarize incoming fault alerts.
- **Marine Zone Guardrails:** Identifies protected coral sanctuaries and active shipping lanes, routing restricted locations to an abort or hold decision.
- **Live Telemetry Integration:** Uses tools to retrieve ocean currents, ROV battery and tether status, and nearest support vessel information.
- **Intelligent Mission Planning:** Selects an appropriate ROV and generates a structured repair mission plan.
- **Safety Critic Agent:** Independently evaluates underwater currents, tether entanglement risks, and return-battery reserves.
- **Bounded Revision Loop:** Sends unsafe plans back for correction, with a maximum of three revision cycles.
- **Persistent Memory & Checkpointing:** Stores mission state, previous current spikes, and conversation history using a unique mission thread ID.
- **Human-in-the-Loop Approval:** Pauses high-risk missions or missions exceeding 1,200m depth for Chief Marine Engineer review.
- **Workflow Resumption:** Resumes mission execution after human approval or necessary updates.

## Technologies & Concepts Used

- LangChain
- LangGraph
- Large Language Models (LLMs)
- Chat Models
- Prompt Templates
- Runnable Sequences
- AI Tool Calling
- Agent Executors
- Structured Output Parsing
- StateGraph
- Conditional Routing
- Graph-Based Multi-Agent Workflows
- Cycles and Termination
- Memory & Checkpointing
- Human-in-the-Loop (HITL)
- Interrupts and Workflow Resumption

## Workflow Architecture

1. **Alert Ingestion:** Receives and summarizes the undersea cable fault alert using a LangChain prompt chain.
2. **Marine Zone Validation:** Checks whether the fault location is inside restricted marine zones.
3. **Telemetry & Mission Planning:** Retrieves live marine conditions and generates a structured ROV mission plan.
4. **Independent Safety Review:** A separate Critic node evaluates the proposed mission for underwater operational risks.
5. **Revision & Re-verification:** Unsafe plans return to the planner for correction, with a maximum of three retries.
6. **Memory & Human Approval:** Persists mission information and pauses high-risk missions for Chief Marine Engineer approval before proceeding.

## Project Objective

To develop an intelligent underwater mission coordination system that combines autonomous investigation, real-time telemetry analysis, multi-agent collaboration, safety verification, and human supervision to support safer and more reliable submarine fiber-optic cable
