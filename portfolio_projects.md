---
documentclass: article
papersize: letter
pdf-engine: xelatex
mainfont: "Helvetica Neue"
geometry:
  - top=0.32in
  - bottom=0.32in
  - left=0.42in
  - right=0.42in
fontsize: 9pt
linestretch: 1.08
pagestyle: empty
colorlinks: true
linkcolor: NavyBlue
urlcolor: NavyBlue
header-includes:
  - \usepackage{titlesec}
  - \usepackage{enumitem}
  - \titlespacing*{\section}{0pt}{4pt}{1.5pt}
  - \titlespacing*{\subsection}{0pt}{2.5pt}{0.5pt}
  - \titleformat{\section}{\normalsize\bfseries\uppercase}{}{0em}{}[\titlerule]
  - \titleformat{\subsection}{\small\bfseries}{}{0em}{}
  - \setlist[itemize]{noitemsep, topsep=1pt, parsep=0pt, partopsep=0pt, leftmargin=1.1em}
  - \setlength{\parskip}{1pt}
---

# AI/ML & Systems Projects

## 1. `ann-foundation` — Autograd Engine & MLP from Scratch

- **Overview:** A pure-Python automatic differentiation (autograd) engine and Multi-Layer Perceptron (MLP) built without relying on high-level ML frameworks.
- **Tech Stack:** Python, reverse-mode automatic differentiation, computational graph primitives, custom optimization loops.
- **Real-World Use:**
  - Debugging vanishing/exploding gradients, numerical instability, and silent training failures in production neural networks.
  - Serving as a lightweight, zero-dependency educational or embedded inference reference.
- **ROI:**
  - **Faster root-cause debugging:** Engineers who understand backpropagation at the graph level spend less time guessing hyperparameter fixes and more time resolving actual model bottlenecks, saving GPU compute spend.
  - **Lower framework lock-in:** Easier migration and custom layer/loss implementation when off-the-shelf PyTorch/TensorFlow modules fall short.

## 2. `cnn-foundation` — NumPy-Backed Autograd Engine & CNN

- **Overview:** A convolutional neural network framework implemented from scratch in pure Python and NumPy, including `im2col`-based convolutions, max pooling, and custom optimizers.
- **Tech Stack:** Python, NumPy, vectorized tensor operations (`im2col`), custom autodiff engine.
- **Real-World Use:**
  - Optimizing computer vision pipelines where memory layout, stride arithmetic, and tensor vectorization dictate latency.
  - Prototyping custom vision operators before moving to C++/CUDA kernels.
- **ROI:**
  - **Reduced inference & memory costs:** Deep intuition for memory-to-compute trade-offs translates directly into leaner vision models and smaller cloud GPU instances.
  - **Higher code quality in ML pipelines:** Eliminates naive Python loops in favor of vectorized, production-grade numerical code.

## 3. `NCF-Recommender-System` — Neural Collaborative Filtering

- **Overview:** A Neural Collaborative Filtering (NCF) recommender system built from scratch in NumPy and benchmarked directly against a PyTorch implementation.
- **Tech Stack:** Python, NumPy, PyTorch, ranking/recommendation evaluation workflows.
- **Real-World Use:**
  - Personalized product, course, or content feeds for e-commerce, edtech, and media platforms.
  - Cold-start and sparse user-item interaction modeling.
- **ROI:**
  - **Direct revenue lift:** Even single-digit improvements in click-through rate (CTR), conversion, or average order value (AOV) from better recommendations compound into substantial recurring revenue.
  - **Retention & engagement:** Keeps users active longer, reducing churn and customer acquisition cost (CAC) pressure.

# Production Engineering & Full-Stack Projects

## 4. `phishguard` — Phishing URL Detection API

- **Overview:** A production-ready machine learning microservice that detects phishing URLs in real time using 28 engineered URL features, backed by automated testing and cloud-native deployment.
- **Tech Stack:** Python, Flask, Scikit-learn (Random Forest), feature engineering (28 URL features), Pytest (**98%+ test coverage**), Docker, Kubernetes, GitHub Actions (CI/CD).
- **Real-World Use:**
  - Inline email gateways, enterprise browser extensions, payment/fintech onboarding checks, and SOC (Security Operations Center) threat-triage pipelines.
- **ROI:**
  - **Risk & fraud reduction:** Automated phishing screening prevents costly credential leaks, financial fraud, and incident-response downtime.
  - **Low operational risk:** 98%+ test coverage plus containerized CI/CD (Docker, Kubernetes, GitHub Actions) means faster, safer releases with fewer production regressions.

## 5. `rankscript` — Full-Stack Learning Management System (LMS)

- **Overview:** A full-stack LMS supporting role-based access control, quizzes, assignments, and competitive leaderboards.
- **Tech Stack:** FastAPI, Next.js, PostgreSQL, Redis, Docker, RBAC authentication.
- **Real-World Use:**
  - Internal corporate upskilling, bootcamps, university course delivery, and cohort-based online education platforms.
- **ROI:**
  - **End-to-end delivery speed:** One engineer capable of shipping database schema, cached backend APIs, and a modern React/Next.js frontend minimizes handoff delays between teams.
  - **Scalability & cost efficiency:** Redis caching reduces PostgreSQL read load under concurrent quiz/leaderboard spikes, lowering infrastructure bills as user count grows.

## 6. `taskflow` — Full-Stack Kanban & Task Management Platform

- **Overview:** A MERN-stack collaborative task management platform featuring Kanban boards, JWT authentication, and role-based permissions.
- **Tech Stack:** MongoDB, Express.js, React, Node.js (MERN), JWT authentication, RBAC, Docker, CI pipelines.
- **Real-World Use:**
  - Agile sprint tracking, operations dashboards, agency client portals, and internal workflow tooling.
- **ROI:**
  - **Operational efficiency:** Replaces fragmented spreadsheets and manual status updates with structured, role-gated workflows.
  - **Production readiness:** Built-in auth, containerization, and CI reduce the time required to move from MVP to a secure multi-team tool.
