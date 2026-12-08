# Hi, I'm Wajd Al-Akeel 👋

Artificial Intelligence (BSc Hons) student at **King's College London** (2025 – 2028). I build data and retrieval systems, machine learning models and robots, mostly in Python.

- 🔍 Interested in: retrieval and vector search, machine learning, robotics and autonomy
- 🌍 Based in London · English and Arabic
- 📫 [LinkedIn](https://www.linkedin.com/in/wajd-al-akeel-ab135a29a/) · wajdalakeel@icloud.com

---

## Projects

### AI Archive: event-driven RAG backend
`Python` `FastAPI` `ChromaDB` `LangChain` `Ollama` `RabbitMQ` `Redis` `Docker Compose`

Backend, AI pipeline and infrastructure for a text-adventure game where an LLM gives players hints.

- Retrieval-augmented generation: knowledge files are chunked, embedded and stored in ChromaDB. Each hint is grounded in the top 3 matching chunks plus validated game state.
- Benchmarked local LLMs and chose qwen2.5:1.5b (4.9 s per hint vs 12.9 s for llama3.2:3b), with a fallback when the model fails.
- 13 Docker Compose services connected through 4 RabbitMQ queues, deployable with two commands.
- Firebase authentication, role-based access control, rate limiting and parameterised SQL queries.
- 63 pytest tests; Prometheus metrics and a Grafana dashboard.

### Leaf image classification (group project)
`Python` `PyTorch` `ResNet18` `MobileNetV3` `ClearML`

- Benchmarked five classifiers on a multi-class leaf dataset, from a majority-class baseline (0.005 macro F1) to pretrained ResNet18 and MobileNetV3 (0.998).
- A CNN trained from scratch reached 0.995 macro F1 at 11.3 ms per image on CPU, 2–5× faster than the pretrained models.

### Autonomous TidyUp robot
`ROS Noetic` `Python` `YOLO` `SMACH` `move_base`

- A ROS action server that detects objects with YOLO and navigates to them, with the task logic built as SMACH state machines. Run on TurtleBot3 simulation.

### SO-101 robot arm (KCL Robotics Society)
`LeRobot` `servo motors` `3D printing`

- Assembled, wired and calibrated the 6-joint Hugging Face LeRobot arm and controlled it from a laptop.

### Predator–prey simulation with a genetic algorithm
`Java` `JavaFX`

- A five-species ecosystem where each animal carries a 14-digit gene for six traits, with crossover, mutation and disease.

---

## Skills

**Languages:** Python · C++ · Java · Rust · SQL
**ML and data:** PyTorch · CNNs · transfer learning · RAG · vector search · LangChain · YOLO · ClearML
**Infrastructure:** FastAPI · Docker · RabbitMQ · Redis · Prometheus · Grafana · Linux · Git
**Robotics:** ROS · SO-101 / LeRobot

---

> 🔒 Most of these projects are university coursework, so the code is kept private under King's College London's rules. I'm happy to walk through any of it on request.
