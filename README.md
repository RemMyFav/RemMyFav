# 👋 Hi, I’m Haike Yu (Henry)

**M.S. in Computer Science, Machine Learning Specialization** · Georgia Tech (OMSCS), in progress  
**Honours B.Sc., Computer Science Specialist and Mathematics Major** · University of Toronto

I study how machine learning can help us ask better questions about human behavior. At Georgia Tech, I build adaptive surveys that decide when to follow up on someone’s answer. At the Vector Institute, I study how speech recognition affects what we can learn from clinical interviews.

[Personal website](https://haikeyu.com) · [LinkedIn](https://www.linkedin.com/in/haike-yu) · [Email](mailto:haike.yu@outlook.com)

## 🧠 What I’d like to understand

**Why does a response that once helped someone cope persist after their circumstances change?**

Stepping away from a confrontation can keep someone safe. Years later, a disagreement with someone they trust might bring back the same urge to leave. I’m interested in what a person learns when a response repeatedly brings relief, even if that relief lasts only a moment. I’d like to test how far this idea extends to responses such as emotional numbing, which can happen without a conscious choice.

That question draws me to **computational psychiatry**, especially the use of **reinforcement learning** to study trauma and adaptation. I’m equally interested in the other half of the problem: what changes in someone’s environment give them a chance to learn that a different response can work?

## 🔬 Current research

### Adaptive psychological assessment · Georgia Tech
*Research Assistant with Prof. Tansu Celikel · Jan 2026–present*

If a participant reports feeling isolated, should the next question ask more about that experience or explore another aspect of their social wellbeing? I built a web-based survey system around this exploration–exploitation decision.

- Designed **eight Q-learning agents**, one per wellbeing dimension, that use response history to choose between following up on the current topic and exploring a new one.
- Combined LLM-based question generation with a **multi-label classifier** trained on **3,465 human judgments across 145 survey items** to estimate which dimensions each question addresses.

### Speech enhancement and depression prediction · Vector Institute
*Research Intern with Prof. Frank Rudzicz · Jun 2026–present*

Does cleaning up interview audio produce a more useful transcript for predicting depression? I compared raw and denoised speech across **275 E-DAIC clinical interviews**, tracking both Whisper’s transcription errors and downstream predictions of PHQ-8 depression status.

- After trimming repeated text, denoising reduced word insertions but increased deletions. Overall word error rate fell by **1.5 percentage points**.
- Test ROC-AUC rose from **0.819 to 0.864**, while F1 stayed near **0.65**. The bootstrap confidence intervals for both downstream differences included zero.

## 🛠️ Selected projects

- **DeepPHQ** — How much of a conversation does a model need to predict a PHQ-8 score? I compared word-, sentence-, and dialogue-level models on DAIC-WOZ interview transcripts to study what each level of context contributes.
- **Handy-the-Mystic-Hand** — I built a webcam interface for clicking, dragging, switching applications, and adjusting volume with hand gestures. A random forest trained on MediaPipe hand landmarks achieved **82% validation accuracy**.

## 💼 Industry experience

- **Machine Learning Intern · [Vosyn](https://vosyn.com) · May–Dec 2025** — Integrated DiarizationLM into a FasterWhisper and NeMo speech pipeline, built an evaluation platform to track words assigned to the wrong speaker, and deployed inference services with Docker and FastAPI on Google Cloud Run.
- **Data Analyst Intern · People’s Bank of China · Jul–Aug 2023** — Used Oracle SQL to improve high-risk loan identification and built APIs for cross-department analytics.
- **Data Processing Intern · Bank of Guiyang · May–Jun 2023** — Built a Scrapy pipeline that collected over 100,000 job postings for workforce analysis and made the cleaned data available through Flask on Alibaba Cloud.

## 🌱 Looking ahead

I hope to start a **PhD in computational psychiatry in 2028**. I’m open to research collaborations and applied ML roles involving speech, language, or mental health.

Outside of research, I enjoy skiing, gaming, and figuring out how things work from first principles.
