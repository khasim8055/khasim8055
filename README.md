# Khasim Bin Saleh

AI and ML engineer | Agentic AI | LLM and RAG systems | Computer vision for robots
M.Sc. Computer Science (Big Data and AI), SRH Berlin

I build AI systems end to end: data pipelines, retrieval, LLM agents, and the perception a robot needs to recognise the person it lives with. Most of my work sits where AI has to be trustworthy, in clinical documentation, health data, and robots around people.

[Portfolio](https://khasimsaleh.com) | [LinkedIn](https://linkedin.com/in/khasim-bin-saleh)

## About

- M.Sc. Computer Science (Big Data and AI), SRH Berlin University of Applied Sciences, 2025 to 2027
- B.Tech Computer Science and Engineering, Lovely Professional University, India, 2020 to 2024, IoT specialisation
- Research Assistant at SRH Berlin (June to October 2026), research on agentic AI in enterprise settings
- Machine Learning Intern at Coschool, Hyderabad (2023), where I helped ship an AI tutor to 1,000+ beta users and built its RAG pipelines
- Researcher at Barycenter Lab, a self-funded physical AI lab in Berlin, working on the AI side of our first robot, Kiko
- Co-inventor on Indian patent application 202311073080, an IoT pet food dispenser (filed 2023)
- Research interest: making LLM agents reliable enough to trust, especially in healthcare
- Based in Berlin. Open to junior and working student roles in ML, applied AI and healthcare AI

## Research

**Master's thesis (starting October 2026)**
*Agentic Privacy Auditing of Synthetic Health Data: Evaluating LLM Audit Agents against Attack-Based Re-identification Metrics*

Synthetic health data is one of the few ways to share medical data under GDPR, but it is only useful if it is actually safe. My thesis asks how far an LLM audit agent can find re-identification risks that standard attack-based privacy metrics score as low risk, and where in its reasoning the agent fails. The method is domain neutral, with healthcare as the test case. Code and results will be open source.

**Agentic AI in the enterprise (Research Assistant, SRH Berlin)**
Compared recent industry surveys on enterprise agent adoption and worked out why their figures disagree so widely (different definitions of "agent", different respondents, vendor sponsorship). Reviewed the five core agent design patterns (reflection, tool use, ReAct, planning, multi-agent) from the original papers and mapped them to systems running in finance and healthcare. The open question I took away, whether human review of AI drafted clinical notes is a real safeguard or a formality, fed into my thesis direction. Also prepared teaching material on convolutional neural networks with a Keras walkthrough.

## Robotics

**Kiko | Barycenter Lab | build in progress**
A companion robot that recognises its owner, follows them and helps them film content, built by a small team. I work on the AI features in Python.

- Owner recognition, built in stages: person tracking (YOLO + ByteTrack), face detection and recognition (OpenCV YuNet + SFace), and body re-identification (OSNet) so Kiko knows its owner from any angle, not only face on
- Next: testing the robot in simulation (Gazebo, MuJoCo)
- Code is private while the build is in progress

## Applied AI

**[RAG pipeline demo](https://github.com/khasim8055/rag-pipeline-demo)**
Retrieval augmented question answering built from scratch: sentence aware chunking, TF-IDF embeddings, cosine similarity search and source attribution. 88% hit rate and 0.79 MRR on its evaluation set, 12 pytest cases, Docker deployment, swappable modules so retrieval can move to FAISS and sentence-transformers.

**[Predictive maintenance ML pipeline](https://github.com/khasim8055/predictive-ml-pipeline)**
22 engineered features from 8 sensor streams, 5 models compared with stratified cross validation, best model chosen by F1 because failures are rare. 14 pytest tests and a one command Docker run.

**NeuraCare**
An offline, privacy first tool that drafts German doctor's letters (Arztbriefe) on the practice PC. Encrypted local storage, role based access for admins and doctors, and an audit log of every patient level action for GDPR Article 30.

**AI tutor at Coschool**
RAG pipelines behind an AI tutor that reached 1,000+ beta users.

## Stack

**Languages:** Python, SQL

**Machine learning:** PyTorch, scikit-learn, pandas, NumPy

**LLMs and agents:** LangChain, LangGraph, RAG, retrieval evaluation

**Computer vision:** OpenCV, YOLO, ByteTrack, face recognition, person re-identification

**Engineering:** FastAPI, Docker, Git, GitHub Actions, pytest, MongoDB

## Now

- Starting my thesis on LLM audit agents for synthetic health data
- Building Kiko's owner recognition pipeline
- Learning German, now at B1

Reach me through [LinkedIn](https://linkedin.com/in/khasim-bin-saleh) or [khasimsaleh.com](https://khasimsaleh.com).
