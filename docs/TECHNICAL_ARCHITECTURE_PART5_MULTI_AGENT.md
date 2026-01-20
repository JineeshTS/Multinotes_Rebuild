# Multinotes AI - Technical Architecture Document
## Part 5: Multi-Agent System Architecture

**Version:** 1.0
**Last Updated:** January 2026
**Document Type:** Technical Specification

---

## Table of Contents
1. [Multi-Agent System Overview](#1-multi-agent-system-overview)
2. [Agent Orchestration Engine](#2-agent-orchestration-engine)
3. [Python AI Services Architecture](#3-python-ai-services-architecture)
4. [LLM Provider Integration](#4-llm-provider-integration)
5. [Solution Execution Pipeline](#5-solution-execution-pipeline)
6. [Agent Communication Protocols](#6-agent-communication-protocols)
7. [Prompt Management System](#7-prompt-management-system)
8. [Error Handling & Recovery](#8-error-handling--recovery)
9. [Performance & Scaling](#9-performance--scaling)

---

## 1. Multi-Agent System Overview

### 1.1 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                           MULTI-AGENT SYSTEM ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                           ORCHESTRATION LAYER                                    │   │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐    │   │
│  │  │   Workflow    │  │    Task       │  │   Context     │  │   Memory      │    │   │
│  │  │   Engine      │  │   Router      │  │   Manager     │  │   Store       │    │   │
│  │  └───────────────┘  └───────────────┘  └───────────────┘  └───────────────┘    │   │
│  └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                         │                                               │
│                                         ▼                                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                              AGENT LAYER                                         │   │
│  │                                                                                   │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │   │
│  │  │  Planner    │  │  Executor   │  │  Reviewer   │  │  Specialist │            │   │
│  │  │  Agent      │  │  Agent      │  │  Agent      │  │  Agents     │            │   │
│  │  │             │  │             │  │             │  │             │            │   │
│  │  │  - Analyze  │  │  - Execute  │  │  - Verify   │  │  - Content  │            │   │
│  │  │  - Plan     │  │  - Iterate  │  │  - Refine   │  │  - Code     │            │   │
│  │  │  - Decompose│  │  - Report   │  │  - Score    │  │  - Research │            │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │  - Analysis │            │   │
│  │                                                      └─────────────┘            │   │
│  └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                         │                                               │
│                                         ▼                                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                           LLM PROVIDER LAYER                                     │   │
│  │                                                                                   │   │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                  │   │
│  │  │     OpenAI      │  │    Anthropic    │  │     Google      │                  │   │
│  │  │                 │  │                 │  │                 │                  │   │
│  │  │  GPT-4 Turbo    │  │  Claude 3.5     │  │  Gemini 1.5     │                  │   │
│  │  │  GPT-4o         │  │  Claude 3 Opus  │  │  Pro            │                  │   │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘                  │   │
│  └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Agent Types

| Agent Type | Purpose | Default LLM | Temperature |
|------------|---------|-------------|-------------|
| Planner | Analyzes tasks, creates execution plans | GPT-4 Turbo | 0.3 |
| Executor | Executes individual tasks | Claude 3.5 Sonnet | 0.7 |
| Reviewer | Reviews and validates outputs | GPT-4o | 0.2 |
| Content Writer | Creates written content | GPT-4 Turbo | 0.8 |
| Code Analyst | Analyzes and reviews code | Claude 3.5 Sonnet | 0.3 |
| Research Assistant | Gathers and synthesizes information | Gemini 1.5 Pro | 0.5 |
| Data Processor | Processes and transforms data | GPT-4o | 0.2 |

### 1.3 System Components

```
ai-service/
├── src/
│   ├── main.py                      # FastAPI application entry
│   ├── config/
│   │   ├── __init__.py
│   │   ├── settings.py              # Environment configuration
│   │   └── llm_config.py            # LLM provider configurations
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── base_agent.py            # Base agent class
│   │   ├── planner_agent.py         # Planning agent
│   │   ├── executor_agent.py        # Execution agent
│   │   ├── reviewer_agent.py        # Review agent
│   │   └── specialists/
│   │       ├── content_writer.py
│   │       ├── code_analyst.py
│   │       ├── research_assistant.py
│   │       └── data_processor.py
│   ├── orchestration/
│   │   ├── __init__.py
│   │   ├── workflow_engine.py       # Main orchestration engine
│   │   ├── task_router.py           # Task routing logic
│   │   ├── context_manager.py       # Context handling
│   │   └── memory_store.py          # Conversation memory
│   ├── providers/
│   │   ├── __init__.py
│   │   ├── base_provider.py         # Base LLM provider
│   │   ├── openai_provider.py       # OpenAI integration
│   │   ├── anthropic_provider.py    # Anthropic integration
│   │   └── google_provider.py       # Google AI integration
│   ├── solutions/
│   │   ├── __init__.py
│   │   ├── solution_runner.py       # Solution execution
│   │   ├── solution_registry.py     # Solution definitions
│   │   └── handlers/
│   │       ├── blog_generator.py
│   │       ├── code_reviewer.py
│   │       ├── document_summarizer.py
│   │       └── ...
│   ├── prompts/
│   │   ├── __init__.py
│   │   ├── prompt_manager.py        # Prompt template management
│   │   ├── templates/
│   │   │   ├── planner/
│   │   │   ├── executor/
│   │   │   ├── reviewer/
│   │   │   └── specialists/
│   │   └── variables.py             # Template variables
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── token_counter.py
│   │   ├── cost_calculator.py
│   │   └── text_splitter.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── requests.py              # Request models
│   │   ├── responses.py             # Response models
│   │   └── agents.py                # Agent models
│   └── api/
│       ├── __init__.py
│       ├── routes/
│       │   ├── chat.py
│       │   ├── solutions.py
│       │   └── health.py
│       └── middleware/
│           ├── auth.py
│           └── rate_limit.py
├── tests/
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

---

## 2. Agent Orchestration Engine

### 2.1 Workflow Engine

```python
# src/orchestration/workflow_engine.py

from typing import Dict, List, Any, Optional, AsyncGenerator
from dataclasses import dataclass, field
from enum import Enum
import asyncio
import uuid
from datetime import datetime

from ..agents.base_agent import BaseAgent
from ..agents.planner_agent import PlannerAgent
from ..agents.executor_agent import ExecutorAgent
from ..agents.reviewer_agent import ReviewerAgent
from .context_manager import ContextManager
from .memory_store import MemoryStore
from .task_router import TaskRouter


class WorkflowStatus(Enum):
    PENDING = "pending"
    PLANNING = "planning"
    EXECUTING = "executing"
    REVIEWING = "reviewing"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"


@dataclass
class WorkflowStep:
    id: str
    name: str
    agent_type: str
    input_data: Dict[str, Any]
    output_data: Optional[Dict[str, Any]] = None
    status: str = "pending"
    started_at: Optional[datetime] = None
    completed_at: Optional[datetime] = None
    tokens_used: int = 0
    cost: float = 0.0
    error: Optional[str] = None


@dataclass
class WorkflowExecution:
    id: str
    solution_id: str
    user_id: str
    status: WorkflowStatus
    steps: List[WorkflowStep] = field(default_factory=list)
    total_tokens: int = 0
    total_cost: float = 0.0
    created_at: datetime = field(default_factory=datetime.utcnow)
    started_at: Optional[datetime] = None
    completed_at: Optional[datetime] = None
    result: Optional[Dict[str, Any]] = None
    error: Optional[str] = None


class WorkflowEngine:
    """
    Main orchestration engine that coordinates multi-agent workflows.
    Handles planning, execution, and review cycles for solution jobs.
    """

    def __init__(self):
        self.context_manager = ContextManager()
        self.memory_store = MemoryStore()
        self.task_router = TaskRouter()
        self.active_workflows: Dict[str, WorkflowExecution] = {}

        # Initialize core agents
        self.planner = PlannerAgent()
        self.executor = ExecutorAgent()
        self.reviewer = ReviewerAgent()

    async def execute_workflow(
        self,
        solution_id: str,
        user_id: str,
        input_data: Dict[str, Any],
        config: Optional[Dict[str, Any]] = None,
        on_progress: Optional[callable] = None,
    ) -> AsyncGenerator[Dict[str, Any], None]:
        """
        Execute a complete workflow for a solution.
        Yields progress updates and final result.
        """
        workflow_id = str(uuid.uuid4())

        # Initialize workflow execution
        workflow = WorkflowExecution(
            id=workflow_id,
            solution_id=solution_id,
            user_id=user_id,
            status=WorkflowStatus.PENDING,
        )
        self.active_workflows[workflow_id] = workflow

        try:
            # Initialize context for this workflow
            context = await self.context_manager.create_context(
                workflow_id=workflow_id,
                solution_id=solution_id,
                user_id=user_id,
                input_data=input_data,
                config=config,
            )

            # Phase 1: Planning
            workflow.status = WorkflowStatus.PLANNING
            workflow.started_at = datetime.utcnow()

            yield {
                "type": "status",
                "workflow_id": workflow_id,
                "status": "planning",
                "message": "Analyzing task and creating execution plan...",
            }

            plan = await self._execute_planning_phase(context, input_data)

            yield {
                "type": "plan",
                "workflow_id": workflow_id,
                "plan": plan,
                "total_steps": len(plan["steps"]),
            }

            # Phase 2: Execution
            workflow.status = WorkflowStatus.EXECUTING
            execution_results = []

            for i, step in enumerate(plan["steps"]):
                step_obj = WorkflowStep(
                    id=str(uuid.uuid4()),
                    name=step["name"],
                    agent_type=step["agent"],
                    input_data=step["input"],
                )
                workflow.steps.append(step_obj)

                yield {
                    "type": "step_start",
                    "workflow_id": workflow_id,
                    "step_index": i,
                    "step_name": step["name"],
                    "total_steps": len(plan["steps"]),
                }

                # Execute the step
                step_result = await self._execute_step(context, step, step_obj)
                execution_results.append(step_result)

                # Update workflow metrics
                workflow.total_tokens += step_obj.tokens_used
                workflow.total_cost += step_obj.cost

                yield {
                    "type": "step_complete",
                    "workflow_id": workflow_id,
                    "step_index": i,
                    "step_name": step["name"],
                    "result": step_result,
                    "tokens_used": step_obj.tokens_used,
                    "cost": step_obj.cost,
                }

            # Phase 3: Review and Refinement
            workflow.status = WorkflowStatus.REVIEWING

            yield {
                "type": "status",
                "workflow_id": workflow_id,
                "status": "reviewing",
                "message": "Reviewing and validating results...",
            }

            final_result = await self._execute_review_phase(
                context, plan, execution_results
            )

            # Complete workflow
            workflow.status = WorkflowStatus.COMPLETED
            workflow.completed_at = datetime.utcnow()
            workflow.result = final_result

            yield {
                "type": "complete",
                "workflow_id": workflow_id,
                "status": "completed",
                "result": final_result,
                "total_tokens": workflow.total_tokens,
                "total_cost": workflow.total_cost,
                "execution_time_ms": int(
                    (workflow.completed_at - workflow.started_at).total_seconds() * 1000
                ),
            }

        except asyncio.CancelledError:
            workflow.status = WorkflowStatus.CANCELLED
            yield {
                "type": "cancelled",
                "workflow_id": workflow_id,
                "message": "Workflow was cancelled",
            }

        except Exception as e:
            workflow.status = WorkflowStatus.FAILED
            workflow.error = str(e)
            yield {
                "type": "error",
                "workflow_id": workflow_id,
                "error": str(e),
                "total_tokens": workflow.total_tokens,
                "total_cost": workflow.total_cost,
            }
            raise

        finally:
            # Cleanup
            await self.context_manager.cleanup_context(workflow_id)
            if workflow_id in self.active_workflows:
                del self.active_workflows[workflow_id]

    async def _execute_planning_phase(
        self, context: Dict[str, Any], input_data: Dict[str, Any]
    ) -> Dict[str, Any]:
        """
        Execute the planning phase to create an execution plan.
        """
        plan_result = await self.planner.plan(
            task_description=input_data.get("description", ""),
            requirements=input_data.get("requirements", {}),
            context=context,
        )

        # Store plan in context
        await self.context_manager.set_plan(context["workflow_id"], plan_result)

        return plan_result

    async def _execute_step(
        self,
        context: Dict[str, Any],
        step: Dict[str, Any],
        step_obj: WorkflowStep,
    ) -> Dict[str, Any]:
        """
        Execute a single workflow step.
        """
        step_obj.status = "executing"
        step_obj.started_at = datetime.utcnow()

        try:
            # Get the appropriate agent for this step
            agent = self.task_router.get_agent(step["agent"])

            # Prepare step context with previous results
            step_context = await self.context_manager.get_step_context(
                context["workflow_id"], step["name"]
            )

            # Execute the step
            result = await agent.execute(
                task=step["task"],
                input_data=step["input"],
                context=step_context,
            )

            step_obj.status = "completed"
            step_obj.completed_at = datetime.utcnow()
            step_obj.output_data = result["output"]
            step_obj.tokens_used = result.get("tokens_used", 0)
            step_obj.cost = result.get("cost", 0.0)

            # Store result in context for subsequent steps
            await self.context_manager.store_step_result(
                context["workflow_id"], step["name"], result
            )

            return result["output"]

        except Exception as e:
            step_obj.status = "failed"
            step_obj.error = str(e)
            raise

    async def _execute_review_phase(
        self,
        context: Dict[str, Any],
        plan: Dict[str, Any],
        results: List[Dict[str, Any]],
    ) -> Dict[str, Any]:
        """
        Execute the review phase to validate and refine results.
        """
        review_result = await self.reviewer.review(
            plan=plan,
            results=results,
            context=context,
        )

        # If refinement needed, execute refinement steps
        if review_result.get("needs_refinement"):
            refinement_results = await self._execute_refinement(
                context, review_result["refinement_suggestions"]
            )
            return refinement_results

        return review_result["final_output"]

    async def _execute_refinement(
        self,
        context: Dict[str, Any],
        suggestions: List[Dict[str, Any]],
    ) -> Dict[str, Any]:
        """
        Execute refinement based on reviewer suggestions.
        """
        refined_results = []

        for suggestion in suggestions:
            agent = self.task_router.get_agent(suggestion["agent"])
            result = await agent.refine(
                original=suggestion["original"],
                feedback=suggestion["feedback"],
                context=context,
            )
            refined_results.append(result)

        # Final compilation
        return await self.executor.compile_results(refined_results, context)

    async def cancel_workflow(self, workflow_id: str) -> bool:
        """Cancel a running workflow."""
        if workflow_id in self.active_workflows:
            workflow = self.active_workflows[workflow_id]
            workflow.status = WorkflowStatus.CANCELLED
            return True
        return False

    def get_workflow_status(self, workflow_id: str) -> Optional[Dict[str, Any]]:
        """Get the current status of a workflow."""
        if workflow_id in self.active_workflows:
            workflow = self.active_workflows[workflow_id]
            return {
                "id": workflow.id,
                "status": workflow.status.value,
                "steps": [
                    {
                        "name": s.name,
                        "status": s.status,
                        "tokens_used": s.tokens_used,
                        "cost": s.cost,
                    }
                    for s in workflow.steps
                ],
                "total_tokens": workflow.total_tokens,
                "total_cost": workflow.total_cost,
            }
        return None
```

### 2.2 Task Router

```python
# src/orchestration/task_router.py

from typing import Dict, Type, Optional
from ..agents.base_agent import BaseAgent
from ..agents.specialists.content_writer import ContentWriterAgent
from ..agents.specialists.code_analyst import CodeAnalystAgent
from ..agents.specialists.research_assistant import ResearchAssistantAgent
from ..agents.specialists.data_processor import DataProcessorAgent


class TaskRouter:
    """
    Routes tasks to appropriate specialized agents based on task type
    and requirements.
    """

    def __init__(self):
        self._agents: Dict[str, BaseAgent] = {}
        self._agent_classes: Dict[str, Type[BaseAgent]] = {
            "content_writer": ContentWriterAgent,
            "code_analyst": CodeAnalystAgent,
            "research_assistant": ResearchAssistantAgent,
            "data_processor": DataProcessorAgent,
        }

    def get_agent(self, agent_type: str) -> BaseAgent:
        """
        Get or create an agent instance by type.
        """
        if agent_type not in self._agents:
            if agent_type not in self._agent_classes:
                raise ValueError(f"Unknown agent type: {agent_type}")
            self._agents[agent_type] = self._agent_classes[agent_type]()

        return self._agents[agent_type]

    def register_agent(
        self, agent_type: str, agent_class: Type[BaseAgent]
    ) -> None:
        """
        Register a new agent class.
        """
        self._agent_classes[agent_type] = agent_class
        # Clear cached instance if exists
        if agent_type in self._agents:
            del self._agents[agent_type]

    def determine_best_agent(
        self,
        task_description: str,
        required_capabilities: list,
    ) -> str:
        """
        Determine the best agent for a given task based on
        description and required capabilities.
        """
        # Capability mappings
        capability_to_agent = {
            "writing": "content_writer",
            "content": "content_writer",
            "blog": "content_writer",
            "article": "content_writer",
            "code": "code_analyst",
            "programming": "code_analyst",
            "debug": "code_analyst",
            "review": "code_analyst",
            "research": "research_assistant",
            "summarize": "research_assistant",
            "analyze": "research_assistant",
            "data": "data_processor",
            "transform": "data_processor",
            "extract": "data_processor",
        }

        # Check required capabilities first
        for capability in required_capabilities:
            if capability.lower() in capability_to_agent:
                return capability_to_agent[capability.lower()]

        # Analyze task description for keywords
        description_lower = task_description.lower()
        for keyword, agent_type in capability_to_agent.items():
            if keyword in description_lower:
                return agent_type

        # Default to content writer for general tasks
        return "content_writer"
```

### 2.3 Context Manager

```python
# src/orchestration/context_manager.py

from typing import Dict, Any, Optional, List
from datetime import datetime
import json
import hashlib
from ..providers.base_provider import TokenCounter


class ContextManager:
    """
    Manages workflow context, including conversation history,
    intermediate results, and shared state between agents.
    """

    def __init__(self, redis_client=None):
        self._contexts: Dict[str, Dict[str, Any]] = {}
        self.redis = redis_client
        self.token_counter = TokenCounter()

    async def create_context(
        self,
        workflow_id: str,
        solution_id: str,
        user_id: str,
        input_data: Dict[str, Any],
        config: Optional[Dict[str, Any]] = None,
    ) -> Dict[str, Any]:
        """
        Create a new workflow context.
        """
        context = {
            "workflow_id": workflow_id,
            "solution_id": solution_id,
            "user_id": user_id,
            "input": input_data,
            "config": config or {},
            "plan": None,
            "steps": {},
            "memory": [],
            "metadata": {
                "created_at": datetime.utcnow().isoformat(),
                "last_updated": datetime.utcnow().isoformat(),
            },
        }

        self._contexts[workflow_id] = context

        # Persist to Redis if available
        if self.redis:
            await self._persist_context(workflow_id)

        return context

    async def get_context(self, workflow_id: str) -> Optional[Dict[str, Any]]:
        """
        Retrieve a workflow context.
        """
        if workflow_id in self._contexts:
            return self._contexts[workflow_id]

        # Try to load from Redis
        if self.redis:
            return await self._load_context(workflow_id)

        return None

    async def set_plan(self, workflow_id: str, plan: Dict[str, Any]) -> None:
        """
        Store the execution plan in context.
        """
        if workflow_id not in self._contexts:
            raise ValueError(f"Context not found: {workflow_id}")

        self._contexts[workflow_id]["plan"] = plan
        self._contexts[workflow_id]["metadata"]["last_updated"] = (
            datetime.utcnow().isoformat()
        )

        if self.redis:
            await self._persist_context(workflow_id)

    async def store_step_result(
        self, workflow_id: str, step_name: str, result: Dict[str, Any]
    ) -> None:
        """
        Store a step's result in context for use by subsequent steps.
        """
        if workflow_id not in self._contexts:
            raise ValueError(f"Context not found: {workflow_id}")

        self._contexts[workflow_id]["steps"][step_name] = {
            "result": result,
            "completed_at": datetime.utcnow().isoformat(),
        }

        # Add to memory for context window management
        self._add_to_memory(workflow_id, step_name, result)

        if self.redis:
            await self._persist_context(workflow_id)

    async def get_step_context(
        self, workflow_id: str, current_step: str
    ) -> Dict[str, Any]:
        """
        Get context relevant for executing a specific step,
        including previous step results and relevant memory.
        """
        context = self._contexts.get(workflow_id)
        if not context:
            raise ValueError(f"Context not found: {workflow_id}")

        # Build step context with relevant information
        step_context = {
            "workflow_id": workflow_id,
            "input": context["input"],
            "config": context["config"],
            "plan": context["plan"],
            "previous_steps": {},
            "relevant_memory": [],
        }

        # Include results from previous steps
        for step_name, step_data in context["steps"].items():
            step_context["previous_steps"][step_name] = step_data["result"]

        # Get relevant memory within token budget
        step_context["relevant_memory"] = self._get_relevant_memory(
            workflow_id, current_step, max_tokens=4000
        )

        return step_context

    def _add_to_memory(
        self, workflow_id: str, step_name: str, result: Dict[str, Any]
    ) -> None:
        """
        Add step result to memory with summarization for long outputs.
        """
        context = self._contexts[workflow_id]

        # Summarize if result is too long
        output = result.get("output", "")
        if isinstance(output, str) and len(output) > 2000:
            # Store summarized version
            memory_entry = {
                "step": step_name,
                "summary": output[:500] + "...[truncated]...",
                "full_hash": hashlib.md5(output.encode()).hexdigest(),
                "timestamp": datetime.utcnow().isoformat(),
            }
        else:
            memory_entry = {
                "step": step_name,
                "content": output,
                "timestamp": datetime.utcnow().isoformat(),
            }

        context["memory"].append(memory_entry)

        # Trim memory if too large
        while len(context["memory"]) > 50:
            context["memory"].pop(0)

    def _get_relevant_memory(
        self, workflow_id: str, current_step: str, max_tokens: int
    ) -> List[Dict[str, Any]]:
        """
        Get memory entries relevant to current step within token budget.
        """
        context = self._contexts[workflow_id]
        memory = context.get("memory", [])

        # Return most recent entries within token budget
        relevant = []
        total_tokens = 0

        for entry in reversed(memory):
            content = entry.get("content") or entry.get("summary", "")
            tokens = self.token_counter.count(str(content))

            if total_tokens + tokens > max_tokens:
                break

            relevant.insert(0, entry)
            total_tokens += tokens

        return relevant

    async def cleanup_context(self, workflow_id: str) -> None:
        """
        Clean up context after workflow completion.
        """
        if workflow_id in self._contexts:
            del self._contexts[workflow_id]

        if self.redis:
            await self.redis.delete(f"workflow:context:{workflow_id}")

    async def _persist_context(self, workflow_id: str) -> None:
        """
        Persist context to Redis.
        """
        if not self.redis:
            return

        context = self._contexts.get(workflow_id)
        if context:
            await self.redis.setex(
                f"workflow:context:{workflow_id}",
                3600,  # 1 hour TTL
                json.dumps(context, default=str),
            )

    async def _load_context(self, workflow_id: str) -> Optional[Dict[str, Any]]:
        """
        Load context from Redis.
        """
        if not self.redis:
            return None

        data = await self.redis.get(f"workflow:context:{workflow_id}")
        if data:
            context = json.loads(data)
            self._contexts[workflow_id] = context
            return context

        return None
```

---

## 3. Python AI Services Architecture

### 3.1 FastAPI Application

```python
# src/main.py

from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager
import uvicorn

from .config.settings import settings
from .api.routes import chat, solutions, health
from .orchestration.workflow_engine import WorkflowEngine
from .providers.openai_provider import OpenAIProvider
from .providers.anthropic_provider import AnthropicProvider
from .providers.google_provider import GoogleProvider


# Global instances
workflow_engine: WorkflowEngine = None
llm_providers: dict = {}


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Application lifespan handler."""
    global workflow_engine, llm_providers

    # Initialize LLM providers
    llm_providers["openai"] = OpenAIProvider()
    llm_providers["anthropic"] = AnthropicProvider()
    llm_providers["google"] = GoogleProvider()

    # Initialize workflow engine
    workflow_engine = WorkflowEngine()

    print("AI Service initialized successfully")
    yield

    # Cleanup
    print("Shutting down AI Service...")


app = FastAPI(
    title="Multinotes AI Service",
    description="Multi-Agent AI Orchestration Service",
    version="1.0.0",
    lifespan=lifespan,
)

# CORS configuration
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include routers
app.include_router(health.router, prefix="/health", tags=["Health"])
app.include_router(chat.router, prefix="/api/chat", tags=["Chat"])
app.include_router(solutions.router, prefix="/api/solutions", tags=["Solutions"])


@app.get("/")
async def root():
    return {
        "service": "Multinotes AI Service",
        "version": "1.0.0",
        "status": "running",
    }


def get_workflow_engine() -> WorkflowEngine:
    """Dependency to get workflow engine."""
    return workflow_engine


def get_llm_provider(provider: str):
    """Dependency to get LLM provider."""
    if provider not in llm_providers:
        raise HTTPException(status_code=400, detail=f"Unknown provider: {provider}")
    return llm_providers[provider]


if __name__ == "__main__":
    uvicorn.run(
        "src.main:app",
        host="0.0.0.0",
        port=settings.PORT,
        reload=settings.DEBUG,
        workers=settings.WORKERS,
    )
```

### 3.2 Configuration Settings

```python
# src/config/settings.py

from pydantic_settings import BaseSettings
from typing import List, Optional
from functools import lru_cache


class Settings(BaseSettings):
    # Application
    APP_NAME: str = "Multinotes AI Service"
    DEBUG: bool = False
    PORT: int = 8000
    WORKERS: int = 4

    # CORS
    CORS_ORIGINS: List[str] = ["http://localhost:3000"]

    # API Keys
    OPENAI_API_KEY: str
    ANTHROPIC_API_KEY: str
    GOOGLE_API_KEY: str

    # Redis
    REDIS_URL: str = "redis://localhost:6379"

    # Database
    DATABASE_URL: str

    # Default Models
    DEFAULT_OPENAI_MODEL: str = "gpt-4-turbo"
    DEFAULT_ANTHROPIC_MODEL: str = "claude-3-5-sonnet-20241022"
    DEFAULT_GOOGLE_MODEL: str = "gemini-1.5-pro"

    # Rate Limits
    MAX_TOKENS_PER_REQUEST: int = 100000
    MAX_CONCURRENT_WORKFLOWS: int = 50

    # Timeouts
    LLM_REQUEST_TIMEOUT: int = 120
    WORKFLOW_TIMEOUT: int = 600

    class Config:
        env_file = ".env"
        case_sensitive = True


@lru_cache()
def get_settings() -> Settings:
    return Settings()


settings = get_settings()
```

### 3.3 Base Agent Implementation

```python
# src/agents/base_agent.py

from abc import ABC, abstractmethod
from typing import Dict, Any, Optional, AsyncGenerator
from dataclasses import dataclass
from enum import Enum

from ..providers.base_provider import BaseLLMProvider, LLMResponse
from ..prompts.prompt_manager import PromptManager


class AgentRole(Enum):
    PLANNER = "planner"
    EXECUTOR = "executor"
    REVIEWER = "reviewer"
    SPECIALIST = "specialist"


@dataclass
class AgentConfig:
    name: str
    role: AgentRole
    llm_provider: str
    model_id: str
    temperature: float = 0.7
    max_tokens: int = 4096
    system_prompt: Optional[str] = None


@dataclass
class AgentResult:
    output: Any
    tokens_used: int
    cost: float
    model_id: str
    metadata: Optional[Dict[str, Any]] = None


class BaseAgent(ABC):
    """
    Base class for all AI agents in the system.
    """

    def __init__(
        self,
        config: AgentConfig,
        llm_provider: BaseLLMProvider,
    ):
        self.config = config
        self.llm = llm_provider
        self.prompt_manager = PromptManager()

    @abstractmethod
    async def execute(
        self,
        task: str,
        input_data: Dict[str, Any],
        context: Dict[str, Any],
    ) -> AgentResult:
        """
        Execute the agent's primary function.
        """
        pass

    async def _call_llm(
        self,
        messages: list,
        temperature: Optional[float] = None,
        max_tokens: Optional[int] = None,
        stream: bool = False,
    ) -> LLMResponse:
        """
        Make a call to the LLM provider.
        """
        return await self.llm.complete(
            messages=messages,
            model=self.config.model_id,
            temperature=temperature or self.config.temperature,
            max_tokens=max_tokens or self.config.max_tokens,
            stream=stream,
        )

    async def _stream_llm(
        self,
        messages: list,
        temperature: Optional[float] = None,
        max_tokens: Optional[int] = None,
    ) -> AsyncGenerator[str, None]:
        """
        Stream response from LLM.
        """
        async for chunk in self.llm.stream(
            messages=messages,
            model=self.config.model_id,
            temperature=temperature or self.config.temperature,
            max_tokens=max_tokens or self.config.max_tokens,
        ):
            yield chunk

    def _build_messages(
        self,
        user_message: str,
        context: Optional[Dict[str, Any]] = None,
        include_system: bool = True,
    ) -> list:
        """
        Build messages array for LLM call.
        """
        messages = []

        # Add system prompt
        if include_system and self.config.system_prompt:
            messages.append({
                "role": "system",
                "content": self.config.system_prompt,
            })

        # Add context if provided
        if context:
            context_message = self._format_context(context)
            if context_message:
                messages.append({
                    "role": "system",
                    "content": f"Context:\n{context_message}",
                })

        # Add user message
        messages.append({
            "role": "user",
            "content": user_message,
        })

        return messages

    def _format_context(self, context: Dict[str, Any]) -> str:
        """
        Format context dict into a string for inclusion in prompts.
        """
        parts = []

        if context.get("previous_steps"):
            parts.append("Previous step results:")
            for step_name, result in context["previous_steps"].items():
                parts.append(f"  - {step_name}: {str(result)[:500]}")

        if context.get("relevant_memory"):
            parts.append("\nRelevant memory:")
            for memory in context["relevant_memory"]:
                content = memory.get("content") or memory.get("summary", "")
                parts.append(f"  - {memory['step']}: {content[:300]}")

        return "\n".join(parts)
```

### 3.4 Planner Agent

```python
# src/agents/planner_agent.py

from typing import Dict, Any, List
import json

from .base_agent import BaseAgent, AgentConfig, AgentRole, AgentResult
from ..providers.openai_provider import OpenAIProvider


class PlannerAgent(BaseAgent):
    """
    Agent responsible for analyzing tasks and creating execution plans.
    """

    def __init__(self):
        config = AgentConfig(
            name="Planner",
            role=AgentRole.PLANNER,
            llm_provider="openai",
            model_id="gpt-4-turbo",
            temperature=0.3,
            max_tokens=4096,
            system_prompt=self._get_system_prompt(),
        )
        super().__init__(config, OpenAIProvider())

    def _get_system_prompt(self) -> str:
        return """You are an expert task planner for an AI agent system. Your role is to:

1. Analyze the given task and requirements thoroughly
2. Break down complex tasks into manageable steps
3. Determine the best agent for each step
4. Create a detailed execution plan

Available agents:
- content_writer: Creates written content (blogs, articles, copy)
- code_analyst: Reviews and analyzes code
- research_assistant: Gathers and synthesizes information
- data_processor: Processes and transforms data

When creating plans, consider:
- Dependencies between steps
- Optimal agent selection for each task
- Resource efficiency (minimize unnecessary steps)
- Quality checkpoints

Always respond with a valid JSON execution plan."""

    async def plan(
        self,
        task_description: str,
        requirements: Dict[str, Any],
        context: Dict[str, Any],
    ) -> Dict[str, Any]:
        """
        Create an execution plan for the given task.
        """
        prompt = self._build_planning_prompt(task_description, requirements)
        messages = self._build_messages(prompt, context)

        response = await self._call_llm(messages)

        # Parse the plan from response
        plan = self._parse_plan(response.content)

        return plan

    def _build_planning_prompt(
        self,
        task_description: str,
        requirements: Dict[str, Any],
    ) -> str:
        return f"""Create an execution plan for the following task:

TASK: {task_description}

REQUIREMENTS:
{json.dumps(requirements, indent=2)}

Create a detailed execution plan with the following structure:
{{
    "task_summary": "Brief summary of what needs to be done",
    "estimated_complexity": "low|medium|high",
    "steps": [
        {{
            "name": "Step name",
            "description": "What this step does",
            "agent": "agent_type to use",
            "task": "Specific task for the agent",
            "input": {{}},
            "depends_on": ["list of step names this depends on"],
            "expected_output": "Description of expected output"
        }}
    ],
    "success_criteria": ["List of criteria for successful completion"],
    "potential_issues": ["List of potential issues to watch for"]
}}

Respond ONLY with the JSON plan, no additional text."""

    def _parse_plan(self, content: str) -> Dict[str, Any]:
        """
        Parse the LLM response into a structured plan.
        """
        # Try to extract JSON from the response
        try:
            # Handle markdown code blocks
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]

            return json.loads(content.strip())
        except json.JSONDecodeError as e:
            # Return a basic plan if parsing fails
            return {
                "task_summary": "Unable to parse detailed plan",
                "estimated_complexity": "medium",
                "steps": [
                    {
                        "name": "Execute task",
                        "description": "Execute the main task",
                        "agent": "content_writer",
                        "task": content[:500],
                        "input": {},
                        "depends_on": [],
                        "expected_output": "Task completion",
                    }
                ],
                "success_criteria": ["Task completed"],
                "potential_issues": ["Plan parsing failed"],
            }

    async def execute(
        self,
        task: str,
        input_data: Dict[str, Any],
        context: Dict[str, Any],
    ) -> AgentResult:
        """
        Execute planning (wrapper for plan method).
        """
        plan = await self.plan(
            task_description=task,
            requirements=input_data,
            context=context,
        )

        return AgentResult(
            output=plan,
            tokens_used=0,  # Updated by LLM call
            cost=0.0,
            model_id=self.config.model_id,
        )
```

### 3.5 Executor Agent

```python
# src/agents/executor_agent.py

from typing import Dict, Any, List, AsyncGenerator
import json

from .base_agent import BaseAgent, AgentConfig, AgentRole, AgentResult
from ..providers.anthropic_provider import AnthropicProvider


class ExecutorAgent(BaseAgent):
    """
    Agent responsible for executing individual tasks as defined
    in the execution plan.
    """

    def __init__(self):
        config = AgentConfig(
            name="Executor",
            role=AgentRole.EXECUTOR,
            llm_provider="anthropic",
            model_id="claude-3-5-sonnet-20241022",
            temperature=0.7,
            max_tokens=8192,
            system_prompt=self._get_system_prompt(),
        )
        super().__init__(config, AnthropicProvider())

    def _get_system_prompt(self) -> str:
        return """You are an expert task executor. Your role is to:

1. Execute the given task precisely according to instructions
2. Use provided context and previous results effectively
3. Produce high-quality, detailed outputs
4. Report any issues or blockers encountered

Guidelines:
- Follow instructions exactly
- Be thorough and comprehensive
- Maintain consistency with previous outputs
- Format outputs clearly and professionally

Always aim for excellence in task execution."""

    async def execute(
        self,
        task: str,
        input_data: Dict[str, Any],
        context: Dict[str, Any],
    ) -> AgentResult:
        """
        Execute a specific task.
        """
        prompt = self._build_execution_prompt(task, input_data, context)
        messages = self._build_messages(prompt, context)

        response = await self._call_llm(messages)

        return AgentResult(
            output=self._parse_output(response.content),
            tokens_used=response.usage.total_tokens,
            cost=response.cost,
            model_id=self.config.model_id,
            metadata={
                "prompt_tokens": response.usage.prompt_tokens,
                "completion_tokens": response.usage.completion_tokens,
            },
        )

    async def execute_streaming(
        self,
        task: str,
        input_data: Dict[str, Any],
        context: Dict[str, Any],
    ) -> AsyncGenerator[str, None]:
        """
        Execute task with streaming response.
        """
        prompt = self._build_execution_prompt(task, input_data, context)
        messages = self._build_messages(prompt, context)

        async for chunk in self._stream_llm(messages):
            yield chunk

    def _build_execution_prompt(
        self,
        task: str,
        input_data: Dict[str, Any],
        context: Dict[str, Any],
    ) -> str:
        prompt_parts = [f"TASK: {task}"]

        if input_data:
            prompt_parts.append(f"\nINPUT DATA:\n{json.dumps(input_data, indent=2)}")

        if context.get("previous_steps"):
            prompt_parts.append("\nPREVIOUS RESULTS:")
            for step_name, result in context["previous_steps"].items():
                result_str = str(result)[:1000]
                prompt_parts.append(f"  {step_name}: {result_str}")

        prompt_parts.append("\nExecute this task and provide a comprehensive output.")

        return "\n".join(prompt_parts)

    def _parse_output(self, content: str) -> Any:
        """
        Parse the output, attempting JSON if it looks like JSON.
        """
        content = content.strip()

        # Check if it looks like JSON
        if content.startswith("{") or content.startswith("["):
            try:
                return json.loads(content)
            except json.JSONDecodeError:
                pass

        return content

    async def compile_results(
        self,
        results: List[Dict[str, Any]],
        context: Dict[str, Any],
    ) -> Dict[str, Any]:
        """
        Compile multiple results into a final output.
        """
        prompt = f"""Compile the following results into a cohesive final output:

RESULTS:
{json.dumps(results, indent=2)}

Create a well-structured, comprehensive final output that:
1. Integrates all the individual results
2. Removes redundancy
3. Ensures consistency
4. Presents information clearly

Respond with the compiled output."""

        messages = self._build_messages(prompt, context)
        response = await self._call_llm(messages)

        return {
            "compiled_output": response.content,
            "source_results": results,
        }

    async def refine(
        self,
        original: Any,
        feedback: str,
        context: Dict[str, Any],
    ) -> Dict[str, Any]:
        """
        Refine a previous output based on feedback.
        """
        prompt = f"""Refine the following output based on the provided feedback:

ORIGINAL OUTPUT:
{str(original)[:3000]}

FEEDBACK:
{feedback}

Provide an improved version that addresses the feedback while maintaining
the quality and completeness of the original."""

        messages = self._build_messages(prompt, context)
        response = await self._call_llm(messages)

        return {
            "refined_output": response.content,
            "original": original,
            "feedback_addressed": feedback,
        }
```

### 3.6 Reviewer Agent

```python
# src/agents/reviewer_agent.py

from typing import Dict, Any, List
import json

from .base_agent import BaseAgent, AgentConfig, AgentRole, AgentResult
from ..providers.openai_provider import OpenAIProvider


class ReviewerAgent(BaseAgent):
    """
    Agent responsible for reviewing outputs and providing
    quality assessments and refinement suggestions.
    """

    def __init__(self):
        config = AgentConfig(
            name="Reviewer",
            role=AgentRole.REVIEWER,
            llm_provider="openai",
            model_id="gpt-4o",
            temperature=0.2,
            max_tokens=4096,
            system_prompt=self._get_system_prompt(),
        )
        super().__init__(config, OpenAIProvider())

    def _get_system_prompt(self) -> str:
        return """You are an expert quality reviewer for AI-generated content. Your role is to:

1. Evaluate outputs against the original requirements
2. Identify issues, inconsistencies, or areas for improvement
3. Provide specific, actionable feedback
4. Score outputs on multiple quality dimensions
5. Determine if refinement is needed

Be thorough, fair, and constructive in your reviews.
Always respond with structured JSON assessments."""

    async def review(
        self,
        plan: Dict[str, Any],
        results: List[Dict[str, Any]],
        context: Dict[str, Any],
    ) -> Dict[str, Any]:
        """
        Review the execution results against the plan.
        """
        prompt = self._build_review_prompt(plan, results)
        messages = self._build_messages(prompt, context)

        response = await self._call_llm(messages)

        review_result = self._parse_review(response.content)

        # Determine final output
        if review_result.get("needs_refinement", False):
            return {
                "needs_refinement": True,
                "refinement_suggestions": review_result.get("refinement_suggestions", []),
                "review": review_result,
            }
        else:
            return {
                "needs_refinement": False,
                "final_output": self._compile_final_output(results, review_result),
                "review": review_result,
            }

    def _build_review_prompt(
        self,
        plan: Dict[str, Any],
        results: List[Dict[str, Any]],
    ) -> str:
        return f"""Review the following execution results against the original plan:

ORIGINAL PLAN:
{json.dumps(plan, indent=2)}

EXECUTION RESULTS:
{json.dumps(results, indent=2)}

Provide a detailed review with the following structure:
{{
    "overall_score": 0-100,
    "quality_dimensions": {{
        "completeness": 0-100,
        "accuracy": 0-100,
        "clarity": 0-100,
        "consistency": 0-100,
        "relevance": 0-100
    }},
    "strengths": ["List of positive aspects"],
    "weaknesses": ["List of areas needing improvement"],
    "needs_refinement": true/false,
    "refinement_suggestions": [
        {{
            "agent": "agent_type",
            "original": "reference to original output",
            "feedback": "specific improvement needed"
        }}
    ],
    "success_criteria_met": {{
        "criterion_name": true/false
    }},
    "final_assessment": "Overall assessment summary"
}}

Be thorough and objective. Respond ONLY with JSON."""

    def _parse_review(self, content: str) -> Dict[str, Any]:
        """
        Parse the review response.
        """
        try:
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]

            return json.loads(content.strip())
        except json.JSONDecodeError:
            return {
                "overall_score": 70,
                "needs_refinement": False,
                "final_assessment": "Unable to parse detailed review",
            }

    def _compile_final_output(
        self,
        results: List[Dict[str, Any]],
        review: Dict[str, Any],
    ) -> Dict[str, Any]:
        """
        Compile the final output with review metadata.
        """
        # Combine all results
        combined_output = ""
        for i, result in enumerate(results):
            if isinstance(result, dict):
                combined_output += str(result.get("output", result))
            else:
                combined_output += str(result)
            if i < len(results) - 1:
                combined_output += "\n\n---\n\n"

        return {
            "content": combined_output,
            "quality_score": review.get("overall_score", 0),
            "quality_dimensions": review.get("quality_dimensions", {}),
            "assessment": review.get("final_assessment", ""),
        }

    async def execute(
        self,
        task: str,
        input_data: Dict[str, Any],
        context: Dict[str, Any],
    ) -> AgentResult:
        """
        Execute review (wrapper for review method).
        """
        plan = input_data.get("plan", {})
        results = input_data.get("results", [])

        review_result = await self.review(plan, results, context)

        return AgentResult(
            output=review_result,
            tokens_used=0,
            cost=0.0,
            model_id=self.config.model_id,
        )
```

---

## 4. LLM Provider Integration

### 4.1 Base Provider

```python
# src/providers/base_provider.py

from abc import ABC, abstractmethod
from typing import Dict, Any, List, Optional, AsyncGenerator
from dataclasses import dataclass
import tiktoken


@dataclass
class TokenUsage:
    prompt_tokens: int
    completion_tokens: int
    total_tokens: int


@dataclass
class LLMResponse:
    content: str
    usage: TokenUsage
    model: str
    cost: float
    finish_reason: str
    metadata: Optional[Dict[str, Any]] = None


class TokenCounter:
    """Utility class for counting tokens."""

    def __init__(self, model: str = "gpt-4"):
        try:
            self.encoding = tiktoken.encoding_for_model(model)
        except KeyError:
            self.encoding = tiktoken.get_encoding("cl100k_base")

    def count(self, text: str) -> int:
        return len(self.encoding.encode(text))

    def count_messages(self, messages: List[Dict[str, str]]) -> int:
        total = 0
        for message in messages:
            total += 4  # Message overhead
            for key, value in message.items():
                total += self.count(str(value))
        total += 2  # Assistant reply priming
        return total


class BaseLLMProvider(ABC):
    """
    Base class for all LLM providers.
    """

    def __init__(self):
        self.token_counter = TokenCounter()

    @abstractmethod
    async def complete(
        self,
        messages: List[Dict[str, str]],
        model: str,
        temperature: float = 0.7,
        max_tokens: int = 4096,
        stream: bool = False,
        **kwargs,
    ) -> LLMResponse:
        """
        Generate a completion from the LLM.
        """
        pass

    @abstractmethod
    async def stream(
        self,
        messages: List[Dict[str, str]],
        model: str,
        temperature: float = 0.7,
        max_tokens: int = 4096,
        **kwargs,
    ) -> AsyncGenerator[str, None]:
        """
        Stream a completion from the LLM.
        """
        pass

    @abstractmethod
    def calculate_cost(
        self,
        model: str,
        prompt_tokens: int,
        completion_tokens: int,
    ) -> float:
        """
        Calculate the cost for a given usage.
        """
        pass

    def count_tokens(self, text: str) -> int:
        """Count tokens in text."""
        return self.token_counter.count(text)

    def count_message_tokens(self, messages: List[Dict[str, str]]) -> int:
        """Count tokens in messages."""
        return self.token_counter.count_messages(messages)
```

### 4.2 OpenAI Provider

```python
# src/providers/openai_provider.py

from typing import Dict, List, Optional, AsyncGenerator
import openai
from openai import AsyncOpenAI
import asyncio

from .base_provider import BaseLLMProvider, LLMResponse, TokenUsage
from ..config.settings import settings


class OpenAIProvider(BaseLLMProvider):
    """
    OpenAI API provider implementation.
    """

    # Pricing per 1K tokens (as of 2024)
    PRICING = {
        "gpt-4-turbo": {"input": 0.01, "output": 0.03},
        "gpt-4-turbo-preview": {"input": 0.01, "output": 0.03},
        "gpt-4o": {"input": 0.005, "output": 0.015},
        "gpt-4o-mini": {"input": 0.00015, "output": 0.0006},
        "gpt-4": {"input": 0.03, "output": 0.06},
        "gpt-3.5-turbo": {"input": 0.0005, "output": 0.0015},
    }

    def __init__(self):
        super().__init__()
        self.client = AsyncOpenAI(api_key=settings.OPENAI_API_KEY)

    async def complete(
        self,
        messages: List[Dict[str, str]],
        model: str,
        temperature: float = 0.7,
        max_tokens: int = 4096,
        stream: bool = False,
        **kwargs,
    ) -> LLMResponse:
        """
        Generate a completion using OpenAI API.
        """
        try:
            response = await self.client.chat.completions.create(
                model=model,
                messages=messages,
                temperature=temperature,
                max_tokens=max_tokens,
                stream=False,
                **kwargs,
            )

            usage = TokenUsage(
                prompt_tokens=response.usage.prompt_tokens,
                completion_tokens=response.usage.completion_tokens,
                total_tokens=response.usage.total_tokens,
            )

            cost = self.calculate_cost(
                model=model,
                prompt_tokens=usage.prompt_tokens,
                completion_tokens=usage.completion_tokens,
            )

            return LLMResponse(
                content=response.choices[0].message.content,
                usage=usage,
                model=response.model,
                cost=cost,
                finish_reason=response.choices[0].finish_reason,
                metadata={
                    "id": response.id,
                    "created": response.created,
                },
            )

        except openai.APIError as e:
            raise Exception(f"OpenAI API error: {str(e)}")
        except openai.RateLimitError as e:
            # Implement retry logic
            await asyncio.sleep(1)
            return await self.complete(messages, model, temperature, max_tokens, **kwargs)

    async def stream(
        self,
        messages: List[Dict[str, str]],
        model: str,
        temperature: float = 0.7,
        max_tokens: int = 4096,
        **kwargs,
    ) -> AsyncGenerator[str, None]:
        """
        Stream a completion using OpenAI API.
        """
        try:
            stream = await self.client.chat.completions.create(
                model=model,
                messages=messages,
                temperature=temperature,
                max_tokens=max_tokens,
                stream=True,
                **kwargs,
            )

            async for chunk in stream:
                if chunk.choices[0].delta.content:
                    yield chunk.choices[0].delta.content

        except openai.APIError as e:
            raise Exception(f"OpenAI API error: {str(e)}")

    def calculate_cost(
        self,
        model: str,
        prompt_tokens: int,
        completion_tokens: int,
    ) -> float:
        """
        Calculate cost based on OpenAI pricing.
        """
        pricing = self.PRICING.get(model, self.PRICING["gpt-4-turbo"])

        input_cost = (prompt_tokens / 1000) * pricing["input"]
        output_cost = (completion_tokens / 1000) * pricing["output"]

        return input_cost + output_cost

    async def create_embedding(
        self,
        text: str,
        model: str = "text-embedding-3-small",
    ) -> List[float]:
        """
        Create an embedding for the given text.
        """
        response = await self.client.embeddings.create(
            model=model,
            input=text,
        )
        return response.data[0].embedding
```

### 4.3 Anthropic Provider

```python
# src/providers/anthropic_provider.py

from typing import Dict, List, Optional, AsyncGenerator
import anthropic
from anthropic import AsyncAnthropic

from .base_provider import BaseLLMProvider, LLMResponse, TokenUsage
from ..config.settings import settings


class AnthropicProvider(BaseLLMProvider):
    """
    Anthropic Claude API provider implementation.
    """

    # Pricing per 1K tokens
    PRICING = {
        "claude-3-5-sonnet-20241022": {"input": 0.003, "output": 0.015},
        "claude-3-sonnet-20240229": {"input": 0.003, "output": 0.015},
        "claude-3-opus-20240229": {"input": 0.015, "output": 0.075},
        "claude-3-haiku-20240307": {"input": 0.00025, "output": 0.00125},
    }

    def __init__(self):
        super().__init__()
        self.client = AsyncAnthropic(api_key=settings.ANTHROPIC_API_KEY)

    async def complete(
        self,
        messages: List[Dict[str, str]],
        model: str,
        temperature: float = 0.7,
        max_tokens: int = 4096,
        stream: bool = False,
        **kwargs,
    ) -> LLMResponse:
        """
        Generate a completion using Anthropic API.
        """
        # Extract system message if present
        system_message = None
        user_messages = []

        for msg in messages:
            if msg["role"] == "system":
                system_message = msg["content"]
            else:
                user_messages.append(msg)

        try:
            response = await self.client.messages.create(
                model=model,
                max_tokens=max_tokens,
                system=system_message,
                messages=user_messages,
                temperature=temperature,
                **kwargs,
            )

            usage = TokenUsage(
                prompt_tokens=response.usage.input_tokens,
                completion_tokens=response.usage.output_tokens,
                total_tokens=response.usage.input_tokens + response.usage.output_tokens,
            )

            cost = self.calculate_cost(
                model=model,
                prompt_tokens=usage.prompt_tokens,
                completion_tokens=usage.completion_tokens,
            )

            content = ""
            for block in response.content:
                if block.type == "text":
                    content += block.text

            return LLMResponse(
                content=content,
                usage=usage,
                model=response.model,
                cost=cost,
                finish_reason=response.stop_reason,
                metadata={
                    "id": response.id,
                },
            )

        except anthropic.APIError as e:
            raise Exception(f"Anthropic API error: {str(e)}")

    async def stream(
        self,
        messages: List[Dict[str, str]],
        model: str,
        temperature: float = 0.7,
        max_tokens: int = 4096,
        **kwargs,
    ) -> AsyncGenerator[str, None]:
        """
        Stream a completion using Anthropic API.
        """
        system_message = None
        user_messages = []

        for msg in messages:
            if msg["role"] == "system":
                system_message = msg["content"]
            else:
                user_messages.append(msg)

        try:
            async with self.client.messages.stream(
                model=model,
                max_tokens=max_tokens,
                system=system_message,
                messages=user_messages,
                temperature=temperature,
                **kwargs,
            ) as stream:
                async for text in stream.text_stream:
                    yield text

        except anthropic.APIError as e:
            raise Exception(f"Anthropic API error: {str(e)}")

    def calculate_cost(
        self,
        model: str,
        prompt_tokens: int,
        completion_tokens: int,
    ) -> float:
        """
        Calculate cost based on Anthropic pricing.
        """
        pricing = self.PRICING.get(
            model, self.PRICING["claude-3-5-sonnet-20241022"]
        )

        input_cost = (prompt_tokens / 1000) * pricing["input"]
        output_cost = (completion_tokens / 1000) * pricing["output"]

        return input_cost + output_cost
```

### 4.4 Google Provider

```python
# src/providers/google_provider.py

from typing import Dict, List, Optional, AsyncGenerator
import google.generativeai as genai

from .base_provider import BaseLLMProvider, LLMResponse, TokenUsage
from ..config.settings import settings


class GoogleProvider(BaseLLMProvider):
    """
    Google Gemini API provider implementation.
    """

    # Pricing per 1K tokens
    PRICING = {
        "gemini-1.5-pro": {"input": 0.00125, "output": 0.005},
        "gemini-1.5-flash": {"input": 0.000075, "output": 0.0003},
        "gemini-pro": {"input": 0.0005, "output": 0.0015},
    }

    def __init__(self):
        super().__init__()
        genai.configure(api_key=settings.GOOGLE_API_KEY)

    async def complete(
        self,
        messages: List[Dict[str, str]],
        model: str,
        temperature: float = 0.7,
        max_tokens: int = 4096,
        stream: bool = False,
        **kwargs,
    ) -> LLMResponse:
        """
        Generate a completion using Google Gemini API.
        """
        # Convert messages to Gemini format
        gemini_messages = self._convert_messages(messages)

        model_instance = genai.GenerativeModel(
            model_name=model,
            generation_config=genai.GenerationConfig(
                temperature=temperature,
                max_output_tokens=max_tokens,
            ),
        )

        try:
            response = await model_instance.generate_content_async(
                gemini_messages,
                stream=False,
            )

            # Estimate token counts (Gemini doesn't always provide exact counts)
            prompt_tokens = self.count_tokens(str(gemini_messages))
            completion_tokens = self.count_tokens(response.text)

            usage = TokenUsage(
                prompt_tokens=prompt_tokens,
                completion_tokens=completion_tokens,
                total_tokens=prompt_tokens + completion_tokens,
            )

            cost = self.calculate_cost(
                model=model,
                prompt_tokens=usage.prompt_tokens,
                completion_tokens=usage.completion_tokens,
            )

            return LLMResponse(
                content=response.text,
                usage=usage,
                model=model,
                cost=cost,
                finish_reason="stop",
            )

        except Exception as e:
            raise Exception(f"Google API error: {str(e)}")

    async def stream(
        self,
        messages: List[Dict[str, str]],
        model: str,
        temperature: float = 0.7,
        max_tokens: int = 4096,
        **kwargs,
    ) -> AsyncGenerator[str, None]:
        """
        Stream a completion using Google Gemini API.
        """
        gemini_messages = self._convert_messages(messages)

        model_instance = genai.GenerativeModel(
            model_name=model,
            generation_config=genai.GenerationConfig(
                temperature=temperature,
                max_output_tokens=max_tokens,
            ),
        )

        try:
            response = await model_instance.generate_content_async(
                gemini_messages,
                stream=True,
            )

            async for chunk in response:
                if chunk.text:
                    yield chunk.text

        except Exception as e:
            raise Exception(f"Google API error: {str(e)}")

    def _convert_messages(
        self, messages: List[Dict[str, str]]
    ) -> List[Dict[str, str]]:
        """
        Convert OpenAI-style messages to Gemini format.
        """
        gemini_messages = []
        system_prompt = ""

        for msg in messages:
            if msg["role"] == "system":
                system_prompt = msg["content"]
            elif msg["role"] == "user":
                content = msg["content"]
                if system_prompt and not gemini_messages:
                    content = f"{system_prompt}\n\n{content}"
                gemini_messages.append({"role": "user", "parts": [content]})
            elif msg["role"] == "assistant":
                gemini_messages.append({"role": "model", "parts": [msg["content"]]})

        return gemini_messages

    def calculate_cost(
        self,
        model: str,
        prompt_tokens: int,
        completion_tokens: int,
    ) -> float:
        """
        Calculate cost based on Google pricing.
        """
        pricing = self.PRICING.get(model, self.PRICING["gemini-1.5-pro"])

        input_cost = (prompt_tokens / 1000) * pricing["input"]
        output_cost = (completion_tokens / 1000) * pricing["output"]

        return input_cost + output_cost
```

---

## 5. Solution Execution Pipeline

### 5.1 Solution Runner

```python
# src/solutions/solution_runner.py

from typing import Dict, Any, AsyncGenerator, Optional
import asyncio
from datetime import datetime

from ..orchestration.workflow_engine import WorkflowEngine
from .solution_registry import SolutionRegistry


class SolutionRunner:
    """
    Handles the execution of AI solutions.
    """

    def __init__(self, workflow_engine: WorkflowEngine):
        self.workflow_engine = workflow_engine
        self.registry = SolutionRegistry()
        self.active_jobs: Dict[str, Dict] = {}

    async def run_solution(
        self,
        solution_id: str,
        user_id: str,
        input_data: Dict[str, Any],
        config: Optional[Dict[str, Any]] = None,
    ) -> AsyncGenerator[Dict[str, Any], None]:
        """
        Run a solution and yield progress updates.
        """
        # Get solution definition
        solution = self.registry.get_solution(solution_id)
        if not solution:
            yield {
                "type": "error",
                "error": f"Solution not found: {solution_id}",
            }
            return

        # Validate input against schema
        validation_result = self._validate_input(solution, input_data)
        if not validation_result["valid"]:
            yield {
                "type": "error",
                "error": f"Invalid input: {validation_result['errors']}",
            }
            return

        # Create job record
        job_id = f"job_{datetime.utcnow().strftime('%Y%m%d%H%M%S')}_{user_id[:8]}"
        self.active_jobs[job_id] = {
            "solution_id": solution_id,
            "user_id": user_id,
            "status": "running",
            "started_at": datetime.utcnow(),
        }

        yield {
            "type": "job_started",
            "job_id": job_id,
            "solution_id": solution_id,
        }

        try:
            # Get solution-specific handler if available
            handler = self.registry.get_handler(solution_id)

            if handler:
                # Use specialized handler
                async for update in handler.execute(
                    input_data=input_data,
                    config=config,
                    workflow_engine=self.workflow_engine,
                ):
                    yield update
            else:
                # Use generic workflow execution
                async for update in self.workflow_engine.execute_workflow(
                    solution_id=solution_id,
                    user_id=user_id,
                    input_data=input_data,
                    config=config,
                ):
                    yield update

            self.active_jobs[job_id]["status"] = "completed"
            self.active_jobs[job_id]["completed_at"] = datetime.utcnow()

        except Exception as e:
            self.active_jobs[job_id]["status"] = "failed"
            self.active_jobs[job_id]["error"] = str(e)
            yield {
                "type": "error",
                "job_id": job_id,
                "error": str(e),
            }

        finally:
            # Cleanup after delay
            asyncio.create_task(self._cleanup_job(job_id, delay=3600))

    def _validate_input(
        self, solution: Dict[str, Any], input_data: Dict[str, Any]
    ) -> Dict[str, Any]:
        """
        Validate input against solution's input schema.
        """
        schema = solution.get("input_schema", {})
        required = schema.get("required", [])
        properties = schema.get("properties", {})

        errors = []

        # Check required fields
        for field in required:
            if field not in input_data:
                errors.append(f"Missing required field: {field}")

        # Validate field types (basic validation)
        for field, value in input_data.items():
            if field in properties:
                expected_type = properties[field].get("type")
                if not self._check_type(value, expected_type):
                    errors.append(
                        f"Field '{field}' expected type {expected_type}"
                    )

        return {
            "valid": len(errors) == 0,
            "errors": errors,
        }

    def _check_type(self, value: Any, expected_type: str) -> bool:
        """
        Check if value matches expected JSON schema type.
        """
        type_mapping = {
            "string": str,
            "number": (int, float),
            "integer": int,
            "boolean": bool,
            "array": list,
            "object": dict,
        }

        if expected_type not in type_mapping:
            return True

        return isinstance(value, type_mapping[expected_type])

    async def _cleanup_job(self, job_id: str, delay: int = 3600):
        """
        Clean up job record after delay.
        """
        await asyncio.sleep(delay)
        if job_id in self.active_jobs:
            del self.active_jobs[job_id]

    def get_job_status(self, job_id: str) -> Optional[Dict[str, Any]]:
        """
        Get the status of a running job.
        """
        return self.active_jobs.get(job_id)

    async def cancel_job(self, job_id: str) -> bool:
        """
        Cancel a running job.
        """
        if job_id in self.active_jobs:
            job = self.active_jobs[job_id]
            if job["status"] == "running":
                # Cancel the workflow
                await self.workflow_engine.cancel_workflow(job_id)
                job["status"] = "cancelled"
                return True
        return False
```

### 5.2 Solution Registry

```python
# src/solutions/solution_registry.py

from typing import Dict, Any, Optional, Type
from .handlers.base_handler import BaseSolutionHandler
from .handlers.blog_generator import BlogGeneratorHandler
from .handlers.code_reviewer import CodeReviewerHandler
from .handlers.document_summarizer import DocumentSummarizerHandler


class SolutionRegistry:
    """
    Registry of available solutions and their handlers.
    """

    def __init__(self):
        self._solutions: Dict[str, Dict[str, Any]] = {}
        self._handlers: Dict[str, Type[BaseSolutionHandler]] = {}

        # Register built-in solutions
        self._register_builtin_solutions()

    def _register_builtin_solutions(self):
        """
        Register built-in solutions.
        """
        # Blog Post Generator
        self.register_solution(
            solution_id="blog-post-generator",
            definition={
                "name": "Blog Post Generator",
                "description": "Generate comprehensive, SEO-optimized blog posts",
                "category": "content",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "topic": {"type": "string"},
                        "keywords": {"type": "array"},
                        "tone": {"type": "string"},
                        "wordCount": {"type": "integer"},
                    },
                    "required": ["topic"],
                },
            },
            handler_class=BlogGeneratorHandler,
        )

        # Code Reviewer
        self.register_solution(
            solution_id="code-reviewer",
            definition={
                "name": "Code Reviewer",
                "description": "AI-powered code review and analysis",
                "category": "development",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "code": {"type": "string"},
                        "language": {"type": "string"},
                        "focusAreas": {"type": "array"},
                    },
                    "required": ["code", "language"],
                },
            },
            handler_class=CodeReviewerHandler,
        )

        # Document Summarizer
        self.register_solution(
            solution_id="document-summarizer",
            definition={
                "name": "Document Summarizer",
                "description": "Summarize documents quickly and accurately",
                "category": "productivity",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "document": {"type": "string"},
                        "summaryLength": {"type": "string"},
                        "format": {"type": "string"},
                    },
                    "required": ["document"],
                },
            },
            handler_class=DocumentSummarizerHandler,
        )

    def register_solution(
        self,
        solution_id: str,
        definition: Dict[str, Any],
        handler_class: Optional[Type[BaseSolutionHandler]] = None,
    ):
        """
        Register a solution.
        """
        self._solutions[solution_id] = definition
        if handler_class:
            self._handlers[solution_id] = handler_class

    def get_solution(self, solution_id: str) -> Optional[Dict[str, Any]]:
        """
        Get solution definition by ID.
        """
        return self._solutions.get(solution_id)

    def get_handler(
        self, solution_id: str
    ) -> Optional[BaseSolutionHandler]:
        """
        Get solution handler instance.
        """
        handler_class = self._handlers.get(solution_id)
        if handler_class:
            return handler_class()
        return None

    def list_solutions(self, category: Optional[str] = None) -> list:
        """
        List all registered solutions.
        """
        solutions = []
        for solution_id, definition in self._solutions.items():
            if category is None or definition.get("category") == category:
                solutions.append({
                    "id": solution_id,
                    **definition,
                })
        return solutions
```

---

## 6. Agent Communication Protocols

### 6.1 Inter-Agent Messaging

```python
# src/orchestration/messaging.py

from typing import Dict, Any, Optional, Callable, Awaitable
from dataclasses import dataclass, field
from enum import Enum
from datetime import datetime
import asyncio
import uuid


class MessageType(Enum):
    REQUEST = "request"
    RESPONSE = "response"
    EVENT = "event"
    ERROR = "error"


class MessagePriority(Enum):
    LOW = 0
    NORMAL = 1
    HIGH = 2
    URGENT = 3


@dataclass
class AgentMessage:
    id: str = field(default_factory=lambda: str(uuid.uuid4()))
    type: MessageType = MessageType.REQUEST
    priority: MessagePriority = MessagePriority.NORMAL
    sender: str = ""
    recipient: str = ""
    correlation_id: Optional[str] = None
    payload: Dict[str, Any] = field(default_factory=dict)
    metadata: Dict[str, Any] = field(default_factory=dict)
    created_at: datetime = field(default_factory=datetime.utcnow)
    expires_at: Optional[datetime] = None


class MessageBus:
    """
    Central message bus for inter-agent communication.
    """

    def __init__(self):
        self._handlers: Dict[str, list] = {}
        self._pending_responses: Dict[str, asyncio.Future] = {}
        self._message_queue: asyncio.Queue = asyncio.Queue()
        self._running = False

    async def start(self):
        """Start the message bus."""
        self._running = True
        asyncio.create_task(self._process_messages())

    async def stop(self):
        """Stop the message bus."""
        self._running = False

    def subscribe(
        self,
        agent_id: str,
        handler: Callable[[AgentMessage], Awaitable[None]],
    ):
        """
        Subscribe an agent to receive messages.
        """
        if agent_id not in self._handlers:
            self._handlers[agent_id] = []
        self._handlers[agent_id].append(handler)

    def unsubscribe(self, agent_id: str):
        """
        Unsubscribe an agent from messages.
        """
        if agent_id in self._handlers:
            del self._handlers[agent_id]

    async def send(self, message: AgentMessage) -> None:
        """
        Send a message to the bus.
        """
        await self._message_queue.put(message)

    async def request(
        self,
        sender: str,
        recipient: str,
        payload: Dict[str, Any],
        timeout: float = 30.0,
    ) -> AgentMessage:
        """
        Send a request and wait for response.
        """
        message = AgentMessage(
            type=MessageType.REQUEST,
            sender=sender,
            recipient=recipient,
            payload=payload,
        )

        # Create future for response
        future = asyncio.get_event_loop().create_future()
        self._pending_responses[message.id] = future

        # Send request
        await self.send(message)

        try:
            # Wait for response with timeout
            response = await asyncio.wait_for(future, timeout=timeout)
            return response
        except asyncio.TimeoutError:
            del self._pending_responses[message.id]
            raise TimeoutError(f"Request to {recipient} timed out")

    async def respond(
        self,
        original_message: AgentMessage,
        payload: Dict[str, Any],
    ):
        """
        Send a response to a request.
        """
        response = AgentMessage(
            type=MessageType.RESPONSE,
            sender=original_message.recipient,
            recipient=original_message.sender,
            correlation_id=original_message.id,
            payload=payload,
        )
        await self.send(response)

    async def broadcast(
        self,
        sender: str,
        event_type: str,
        payload: Dict[str, Any],
    ):
        """
        Broadcast an event to all subscribers.
        """
        message = AgentMessage(
            type=MessageType.EVENT,
            sender=sender,
            recipient="*",
            payload={"event_type": event_type, **payload},
        )
        await self.send(message)

    async def _process_messages(self):
        """
        Process messages from the queue.
        """
        while self._running:
            try:
                message = await asyncio.wait_for(
                    self._message_queue.get(),
                    timeout=1.0,
                )

                # Handle response messages
                if message.type == MessageType.RESPONSE:
                    if message.correlation_id in self._pending_responses:
                        future = self._pending_responses.pop(message.correlation_id)
                        if not future.done():
                            future.set_result(message)
                    continue

                # Route to recipient(s)
                if message.recipient == "*":
                    # Broadcast to all
                    for handlers in self._handlers.values():
                        for handler in handlers:
                            asyncio.create_task(handler(message))
                else:
                    # Route to specific recipient
                    if message.recipient in self._handlers:
                        for handler in self._handlers[message.recipient]:
                            asyncio.create_task(handler(message))

            except asyncio.TimeoutError:
                continue
            except Exception as e:
                print(f"Error processing message: {e}")


# Global message bus instance
message_bus = MessageBus()
```

---

## 7. Prompt Management System

### 7.1 Prompt Manager

```python
# src/prompts/prompt_manager.py

from typing import Dict, Any, Optional, List
from pathlib import Path
import json
import yaml
from jinja2 import Environment, FileSystemLoader, select_autoescape


class PromptManager:
    """
    Manages prompt templates for agents.
    """

    def __init__(self, templates_dir: str = "src/prompts/templates"):
        self.templates_dir = Path(templates_dir)
        self._templates: Dict[str, str] = {}
        self._variables: Dict[str, Any] = {}

        # Initialize Jinja2 environment
        self.env = Environment(
            loader=FileSystemLoader(str(self.templates_dir)),
            autoescape=select_autoescape(["html", "xml"]),
        )

        # Load all templates
        self._load_templates()

    def _load_templates(self):
        """
        Load all prompt templates from directory.
        """
        for path in self.templates_dir.rglob("*.txt"):
            key = str(path.relative_to(self.templates_dir)).replace("/", ".").replace(".txt", "")
            self._templates[key] = path.read_text()

        for path in self.templates_dir.rglob("*.yaml"):
            key = str(path.relative_to(self.templates_dir)).replace("/", ".").replace(".yaml", "")
            content = yaml.safe_load(path.read_text())
            if "template" in content:
                self._templates[key] = content["template"]
                self._variables[key] = content.get("variables", {})

    def get_template(self, template_key: str) -> Optional[str]:
        """
        Get a raw template by key.
        """
        return self._templates.get(template_key)

    def render(
        self,
        template_key: str,
        variables: Optional[Dict[str, Any]] = None,
    ) -> str:
        """
        Render a prompt template with variables.
        """
        template_str = self._templates.get(template_key)
        if not template_str:
            raise ValueError(f"Template not found: {template_key}")

        # Merge with default variables
        default_vars = self._variables.get(template_key, {})
        all_vars = {**default_vars, **(variables or {})}

        # Render with Jinja2
        template = self.env.from_string(template_str)
        return template.render(**all_vars)

    def render_chain(
        self,
        template_keys: List[str],
        variables: Optional[Dict[str, Any]] = None,
    ) -> str:
        """
        Render multiple templates in sequence.
        """
        result = []
        for key in template_keys:
            rendered = self.render(key, variables)
            result.append(rendered)
        return "\n\n".join(result)

    def register_template(
        self,
        key: str,
        template: str,
        variables: Optional[Dict[str, Any]] = None,
    ):
        """
        Register a new template programmatically.
        """
        self._templates[key] = template
        if variables:
            self._variables[key] = variables

    def list_templates(self, prefix: Optional[str] = None) -> List[str]:
        """
        List all available templates.
        """
        templates = list(self._templates.keys())
        if prefix:
            templates = [t for t in templates if t.startswith(prefix)]
        return sorted(templates)
```

### 7.2 Prompt Templates

```yaml
# src/prompts/templates/planner/task_analysis.yaml

template: |
  Analyze the following task and create a detailed execution plan:

  ## Task Description
  {{ task_description }}

  ## Requirements
  {% for key, value in requirements.items() %}
  - {{ key }}: {{ value }}
  {% endfor %}

  ## Available Agents
  {% for agent in available_agents %}
  - {{ agent.name }}: {{ agent.description }}
  {% endfor %}

  ## Instructions
  1. Break down the task into logical steps
  2. Assign the most appropriate agent for each step
  3. Define dependencies between steps
  4. Estimate complexity and resource requirements

  Respond with a structured JSON plan.

variables:
  available_agents:
    - name: content_writer
      description: Creates written content
    - name: code_analyst
      description: Reviews and analyzes code
    - name: research_assistant
      description: Gathers and synthesizes information
    - name: data_processor
      description: Processes and transforms data
```

```yaml
# src/prompts/templates/executor/task_execution.yaml

template: |
  Execute the following task precisely:

  ## Task
  {{ task }}

  ## Input Data
  ```json
  {{ input_data | tojson(indent=2) }}
  ```

  {% if context.previous_steps %}
  ## Previous Step Results
  {% for step_name, result in context.previous_steps.items() %}
  ### {{ step_name }}
  {{ result[:1000] }}
  {% endfor %}
  {% endif %}

  ## Guidelines
  - Be thorough and comprehensive
  - Follow the specified format if any
  - Ensure consistency with previous outputs
  - Report any issues encountered

  Execute the task and provide your output:

variables:
  context:
    previous_steps: {}
```

```yaml
# src/prompts/templates/reviewer/quality_review.yaml

template: |
  Review the following outputs for quality and completeness:

  ## Original Requirements
  {{ requirements }}

  ## Outputs to Review
  {% for output in outputs %}
  ### Output {{ loop.index }}
  {{ output[:2000] }}
  {% endfor %}

  ## Review Criteria
  1. Completeness: Does the output fully address the requirements?
  2. Accuracy: Is the information correct and reliable?
  3. Clarity: Is the output clear and well-organized?
  4. Consistency: Is the output consistent with other outputs?
  5. Quality: Does the output meet professional standards?

  Provide your review as a structured JSON assessment with:
  - overall_score (0-100)
  - scores for each criterion
  - strengths and weaknesses
  - specific improvement suggestions
  - needs_refinement (boolean)

variables: {}
```

---

## 8. Error Handling & Recovery

### 8.1 Error Handler

```python
# src/utils/error_handler.py

from typing import Dict, Any, Optional, Callable, Awaitable
from functools import wraps
from enum import Enum
import asyncio
import traceback
from datetime import datetime


class ErrorSeverity(Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"


class AgentError(Exception):
    """Base exception for agent errors."""

    def __init__(
        self,
        message: str,
        severity: ErrorSeverity = ErrorSeverity.MEDIUM,
        recoverable: bool = True,
        context: Optional[Dict[str, Any]] = None,
    ):
        super().__init__(message)
        self.severity = severity
        self.recoverable = recoverable
        self.context = context or {}
        self.timestamp = datetime.utcnow()


class LLMError(AgentError):
    """Error from LLM provider."""
    pass


class WorkflowError(AgentError):
    """Error in workflow execution."""
    pass


class ValidationError(AgentError):
    """Input validation error."""

    def __init__(self, message: str, field: str = None, **kwargs):
        super().__init__(message, severity=ErrorSeverity.LOW, **kwargs)
        self.field = field


class RetryableError(AgentError):
    """Error that can be retried."""

    def __init__(self, message: str, retry_after: int = 5, **kwargs):
        super().__init__(message, recoverable=True, **kwargs)
        self.retry_after = retry_after


class ErrorHandler:
    """
    Centralized error handling for the agent system.
    """

    def __init__(self):
        self._error_handlers: Dict[type, Callable] = {}
        self._global_handlers: list = []

    def register_handler(
        self,
        error_type: type,
        handler: Callable[[Exception], Awaitable[Optional[Any]]],
    ):
        """Register an error handler for a specific error type."""
        self._error_handlers[error_type] = handler

    def register_global_handler(
        self,
        handler: Callable[[Exception], Awaitable[None]],
    ):
        """Register a global error handler."""
        self._global_handlers.append(handler)

    async def handle(
        self,
        error: Exception,
        context: Optional[Dict[str, Any]] = None,
    ) -> Optional[Any]:
        """
        Handle an error using registered handlers.
        """
        # Call global handlers first
        for handler in self._global_handlers:
            await handler(error)

        # Find specific handler
        for error_type, handler in self._error_handlers.items():
            if isinstance(error, error_type):
                return await handler(error)

        # Re-raise if no handler found
        raise error


def with_retry(
    max_retries: int = 3,
    delay: float = 1.0,
    backoff: float = 2.0,
    exceptions: tuple = (RetryableError,),
):
    """
    Decorator for automatic retry with exponential backoff.
    """

    def decorator(func: Callable):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            last_error = None
            current_delay = delay

            for attempt in range(max_retries + 1):
                try:
                    return await func(*args, **kwargs)
                except exceptions as e:
                    last_error = e
                    if attempt < max_retries:
                        await asyncio.sleep(current_delay)
                        current_delay *= backoff
                    continue

            raise last_error

        return wrapper

    return decorator


def with_fallback(fallback_value: Any = None):
    """
    Decorator to provide fallback value on error.
    """

    def decorator(func: Callable):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            try:
                return await func(*args, **kwargs)
            except Exception as e:
                print(f"Error in {func.__name__}: {e}, using fallback")
                return fallback_value

        return wrapper

    return decorator


# Global error handler instance
error_handler = ErrorHandler()
```

---

## 9. Performance & Scaling

### 9.1 Resource Allocation

```yaml
# docker-compose.ai-service.yml

version: '3.8'

services:
  ai-service:
    build:
      context: ./ai-service
      dockerfile: Dockerfile
    deploy:
      resources:
        limits:
          cpus: '8'
          memory: 8G
        reservations:
          cpus: '4'
          memory: 4G
    environment:
      - WORKERS=4
      - MAX_CONCURRENT_WORKFLOWS=50
      - LLM_REQUEST_TIMEOUT=120
    ports:
      - "8000:8000"
    networks:
      - ai_net
    depends_on:
      - redis
      - postgres
```

### 9.2 Performance Metrics

```python
# src/utils/metrics.py

from prometheus_client import Counter, Histogram, Gauge
import time
from functools import wraps
from typing import Callable


# Counters
llm_requests_total = Counter(
    'llm_requests_total',
    'Total LLM API requests',
    ['provider', 'model', 'status']
)

workflow_executions_total = Counter(
    'workflow_executions_total',
    'Total workflow executions',
    ['solution_id', 'status']
)

agent_tasks_total = Counter(
    'agent_tasks_total',
    'Total agent tasks executed',
    ['agent_type', 'status']
)

# Histograms
llm_request_duration = Histogram(
    'llm_request_duration_seconds',
    'LLM request duration',
    ['provider', 'model'],
    buckets=[0.5, 1, 2, 5, 10, 30, 60, 120]
)

workflow_duration = Histogram(
    'workflow_duration_seconds',
    'Workflow execution duration',
    ['solution_id'],
    buckets=[1, 5, 10, 30, 60, 120, 300, 600]
)

# Gauges
active_workflows = Gauge(
    'active_workflows',
    'Number of active workflows'
)

active_llm_requests = Gauge(
    'active_llm_requests',
    'Number of active LLM requests',
    ['provider']
)

tokens_used_total = Counter(
    'tokens_used_total',
    'Total tokens used',
    ['provider', 'model', 'type']  # type: prompt/completion
)


def track_llm_request(provider: str, model: str):
    """Decorator to track LLM request metrics."""

    def decorator(func: Callable):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            active_llm_requests.labels(provider=provider).inc()
            start_time = time.time()

            try:
                result = await func(*args, **kwargs)
                llm_requests_total.labels(
                    provider=provider,
                    model=model,
                    status='success'
                ).inc()
                return result

            except Exception as e:
                llm_requests_total.labels(
                    provider=provider,
                    model=model,
                    status='error'
                ).inc()
                raise

            finally:
                duration = time.time() - start_time
                llm_request_duration.labels(
                    provider=provider,
                    model=model
                ).observe(duration)
                active_llm_requests.labels(provider=provider).dec()

        return wrapper

    return decorator


def track_workflow(solution_id: str):
    """Decorator to track workflow metrics."""

    def decorator(func: Callable):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            active_workflows.inc()
            start_time = time.time()

            try:
                result = await func(*args, **kwargs)
                workflow_executions_total.labels(
                    solution_id=solution_id,
                    status='success'
                ).inc()
                return result

            except Exception as e:
                workflow_executions_total.labels(
                    solution_id=solution_id,
                    status='error'
                ).inc()
                raise

            finally:
                duration = time.time() - start_time
                workflow_duration.labels(
                    solution_id=solution_id
                ).observe(duration)
                active_workflows.dec()

        return wrapper

    return decorator
```

---

## Summary

This Multi-Agent System Architecture document covers:

1. **Agent Orchestration**: Workflow engine, task router, and context management
2. **Python AI Services**: FastAPI application, configuration, and agent implementations
3. **LLM Provider Integration**: OpenAI, Anthropic, and Google providers
4. **Solution Execution**: Solution runner and registry for executing AI solutions
5. **Agent Communication**: Inter-agent messaging and coordination
6. **Prompt Management**: Template system for managing agent prompts
7. **Error Handling**: Comprehensive error handling with retry and recovery
8. **Performance Metrics**: Monitoring and observability

**Next Part:** Real-time & WebSocket Architecture (Part 6)

---

*Document Version: 1.0 | Last Updated: January 2026*
