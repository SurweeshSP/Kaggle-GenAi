# 🤖 GenAI Kaggle 5-Day Agents Program  

Welcome to my project documentation for the **Kaggle GenAI 5-Day Agents Program**, where I explore how to build intelligent **AI Agents** using Google’s **Agent Development Kit (ADK)** powered by the **Gemini model**.  

This repository includes daily updates, learnings, and mini-projects that reflect my progress in understanding and implementing **autonomous AI systems**.  

---

## 📘 Overview  

The **Kaggle 5-Day Agents Course** introduces participants to the foundations of **Agentic AI** — where models don’t just respond to prompts, but **take actions, make decisions, and collaborate** with other agents.  

Each day covers a specific theme:  
- Day 1 → Building your first AI Agent  
- Day 1b → Multi-Agent Systems & Workflow Patterns  
- Upcoming days → Memory, Context, Custom Tools, Evaluation, and Real-world Deployment  

---

## 🗓️ Daily Progress & Learnings  

### 🧩 **Day 1a — Your First AI Agent: From Prompt to Action**  

#### 🔍 Description  
This was my first step into building AI agents — going beyond static prompts to **dynamic, action-oriented systems**. Using the **Agent Development Kit (ADK)**, I built an agent that can reason, plan, and execute actions like performing web searches.  

#### 💡 Key Learnings  
- Installed and configured **ADK** for the first time.  
- Set up the **Gemini API key** securely in the environment.  
- Created my **first working agent** capable of taking external actions.  
- Used a **tool (Google Search)** through the agent to fetch live data.  
- Understood the difference between traditional LLM responses and **agentic workflows**.  

#### 🧠 Concept Highlights  
- Agent = “LLM + actions + reasoning ability.”  
- Agents can use external tools to accomplish tasks autonomously.  
- The ADK framework simplifies agent orchestration and communication.  

#### 🧾 Outcome  
Successfully deployed a minimal AI agent capable of performing an autonomous search and returning contextual results.  
```
https://www.kaggle.com/code/surweeshsp/day-1a-from-prompt-to-action
```

---

### 🤝 **Day 1b — Multi-Agent Systems & Workflow Patterns**  

#### 🔍 Description  
Moving ahead from a single agent, this session focused on designing **multi-agent systems** — a setup where several agents coordinate and share responsibilities, much like a real-world team.  

#### 💡 Key Learnings  
- Explored **why multi-agent systems** are essential for scaling complex tasks.  
- Learned how to design a **manager-agent hierarchy** where one agent delegates tasks to others.  
- Implemented **three workflow patterns** in ADK:
  1. **Sequential:** Agents perform tasks one after another.  
  2. **Parallel:** Multiple agents work simultaneously on independent tasks.  
  3. **Loop:** Agents iteratively refine results through feedback cycles.  
- Observed how communication, reasoning, and parallelization can be achieved among AI agents.  

#### 🧠 Concept Highlights  
- Multi-agent systems = **collaboration + specialization**.  
- Workflow patterns define **how agents interact and sequence their actions**.  
- Introduced **LLM as a manager** — a supervisory role for orchestrating agent behavior.  

#### 🧾 Outcome  
Built a prototype of a **multi-agent team**, demonstrating coordination between specialized agents to complete a unified task.  

> 💬 *Learned that complex problem-solving benefits when AI agents collaborate — not just compute.*  
```
https://www.kaggle.com/code/surweeshsp/day-1b-agent-architectures
```
---
### 🛠️ **Day 2a — Agent Tools: From Isolated LLMs to Actionable Systems**  

#### 🔍 Description  
Without tools, an agent’s knowledge is **frozen in time** — it can’t access today’s data, company systems, or take meaningful actions. This day focused on transforming static models into **dynamic, tool-empowered agents**.  

#### 💡 Key Learnings  
- ✅ Turned **Python functions into agent tools** that extend capabilities.  
- ✅ Built an **agent that can use another agent as a tool** (agent chaining).  
- ✅ Created a **multi-tool agent** that can select and use tools contextually.  
- ✅ Explored different **tool types** in ADK and their integration patterns.  

#### 🧠 Concept Highlights  
- **Tools = bridges** between LLM reasoning and real-world action.  
- ADK simplifies tool registration and execution.  
- Agents can use multiple tools based on context and task type.  

#### 🧾 Outcome  
Developed a **multi-tool agent** capable of switching tools dynamically — enabling more complex and useful interactions.  

> “Tools are what transform your isolated LLM into a capable agent that can actually help you get things done.”
```
https://www.kaggle.com/code/surweeshsp/day-2a-agent-tools
```

---

### ⚙️ **Day 2b — Advanced Tools: MCP Services & Long-Running Operations**  

#### 🔍 Description  
Building on the previous day’s concepts, this notebook explored **external service integration** and **resumable workflows** — crucial for real-world AI systems that need persistence, state, and asynchronous behavior.  

#### 💡 Key Learnings  
- ✅ Connected to **external MCP servers** to consume live services.  
- ✅ Implemented **long-running operations** that pause agent execution for external inputs.  
- ✅ Built **resumable workflows** that maintain state across conversation breaks.  
- ✅ Learned when and how to use these advanced patterns effectively.  

#### 🧠 Concept Highlights  
- MCP (Model Context Protocol) enables cross-system connectivity.  
- Long-running workflows simulate real application interactions.  
- State preservation allows agents to continue tasks seamlessly after interruptions.  

#### 🧾 Outcome  
Created an agent capable of connecting to external systems, waiting for asynchronous input, and resuming operations intelligently — laying the foundation for **real-world deployable AI workflows**.  

> “This stage bridges the gap between conversational intelligence and operational autonomy.”
```
https://www.kaggle.com/code/surweeshsp/day-2b-agent-tools-best-practices
```
## 🧰 Tech Stack  

| Component | Description |
|------------|-------------|
| **Programming Language** | Python 3.11+ |
| **Framework** | Google’s Agent Development Kit (ADK) |
| **Model** | Gemini 1.5 via API |
| **Environment** | Kaggle Notebooks |
| **Tools Used** | Google Search API, ADK utilities, system tools |

---

## ✨ Reflections  

> “Day 1 taught me to build intelligence that acts.  
> Day 1b taught me to build intelligence that collaborates.  
> True progress in AI is not just about thinking — it’s about *doing and coordinating.*”  

---

## 🤝 Acknowledgments  

Special thanks to:  
- **Kaggle** for hosting the GenAI 5-Day program.  
- **Google DeepMind & Gemini Team** for making agentic AI accessible through ADK.  

---

## 📜 License  

This repository is released under the **MIT License** — feel free to use and extend it for your own learning.  

---

## 📫 Connect  

If you’re exploring GenAI agents too, feel free to connect and share insights!  
**Author:** Surweesh SP  
**Project:** [GenAI 5-Day Agents Course](#)

---
