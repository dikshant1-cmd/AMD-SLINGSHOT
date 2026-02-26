Overview
This project implements an autonomous multi-agent swarm system for distributed task allocation and coordination. Each agent operates independently, communicates with peers, bids for tasks, and adapts dynamically to workload, distance, and capability constraints.

The system supports:

Distributed auction-based task allocation
Fault tolerance and reassignment
Bandwidth-aware communication
Vision-assisted decision making (YOLO or simulated)
Optional LLM-based semantic reasoning using GROQ
The implementation is evaluated using Scenario S6 and Scenario S7.

Repository Structure
. ├── elite swarm code/ │ └── elite_swarm_force_complete_groq.py # Main executable (entry point) │ ├── performance report/ │ └── evaluator metrics / logs │ ├── README.md

How to Run (Deliverable 4.1)
Requirements
Python 3.9+
Optional:
ultralytics (for YOLO vision)
GROQ API key (for LLM reasoning)
If optional dependencies are missing, the system runs using safe fallbacks.

Run from Terminal
python elite_swarm_force_complete_groq.py --nodes 5 --time 12 --tasks 25
 run With parameters:

await app(nodes=5, run_seconds=12, tasks_count=25, source="0", use_groq=False)
## Code Structure (Detailed)

### Main Components (Single File)

- **InMemoryTransport**  
  Simulates inter-agent network communication using async callbacks.

- **RateLimiter**  
  Enforces bandwidth limits and drops messages when limits are exceeded.

- **MetricsCollector**  
  Tracks task completion, distance traveled, bandwidth usage, and generates performance summaries.

- **SmartAllocator**  
  Implements fast auction-based task allocation. Collects bids, assigns tasks based on scores, and forces assignment to ensure progress.

- **VisionModule**  
  Uses YOLO for object detection when available, otherwise falls back to simulated detections.

- **GroqReasoner**  
  Optional LLM-based reasoning module that provides semantic boosts to task scoring. Fully non-blocking with timeout protection.

- **OptimizedAgent**  
  Core autonomous agent that computes task scores based on distance, capabilities, load, task value, and vision/LLM hints. Agents move toward tasks and complete them autonomously.

- **demo_swarm_run**  
  Creates agents, generates tasks, runs the simulation, and prints aggregate performance results.

- **app()**  
  Async entry point used for both CLI execution and Jupyter/Colab notebooks.

---

## Scenarios Demonstrated (Deliverable 4.2)

- **Scenario S6**  
  Normal multi-agent task allocation and execution.

- **Scenario S7**  
  Fault tolerance with reassignment and guaranteed task completion.

Both scenarios are demonstrated in the submitted **5-minute video**.

---

## Performance Report (Deliverable 4.4)

Auto-generated performance metrics include:
- Tasks completed  
- Total value earned  
- Bandwidth usage  
- Distance traveled  
- Per-agent task distribution  

Detailed results are available in the **`performance report/`** directory.
