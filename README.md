## Hi, I'm Sameeksha

I'm finishing my master's in Applied Data Science at the University of Chicago. I like machine learning that ends up in someone's hands, like a sales team deciding who to call first. Before grad school that was lead scoring at ANAROCK, and this year it's been forecasting at Rocket Mortgage.

Lately I've been drawn to LLMs: how to make a model write the way a specific person does (my Adobe Research capstone, on arXiv and under review at ACL), and how to check that a pipeline is actually right. I also try to be honest in my repos. If a result didn't hold up or an upload got cut off, the README says so.

**I'm looking for ML and applied scientist roles starting January 2027.** · [LinkedIn](https://www.linkedin.com/in/sameeksha-kini-9a12211b1/)

---

## Projects

- **[StylePrism: writing like a specific person](https://github.com/jenithapatel/what-drives-personalization):** Most personalized writing models know what someone writes about but not how they write. StylePrism is a taxonomy of 28 style aspects, and SP-Refine fills it in from a person's past texts, drafts from those samples, then revises twice against the profile. On LongLaMP, across three LLMs, it beat the retrieval baseline in 25 of 27 ROUGE/METEOR comparisons, and judges preferred it in 88% of decided pairs. One cheap style-aware call gets most of the way there at about an eighth of the cost. This was my capstone with Adobe Research, and the [paper](https://arxiv.org/abs/2611.27211) is under review at ACL.

- **[Spotting AI-generated images](https://github.com/Devanshu1503/CV_project_genimage-detection):** Can you tell a real photo from a fake when the fake comes from a generator you've never seen? Detectors (a fine-tuned ResNet-50 against frozen CLIP and DINOv2 with linear probes) are trained on Stable Diffusion 1.4 only and tested on seven other generators. CLIP generalizes best, 0.839 mean AUROC against 0.728. Along the way the project caught a dataset shortcut: real images are all JPEG and fakes all PNG, so a decision tree on file metadata alone scores 100%. Re-encoding everything fixed it. One JPEG 50 re-save halves fake detection (0.96 to 0.48), and augmentation retraining brings it back to 0.93. The second half flips the question and compares SDXL-Turbo and SD-Turbo as generators on realism (KID), prompt match (CLIP), speed, and how often the detectors catch them. There's also Grad-CAM, a FastAPI and Gradio demo, and PSI drift monitoring.

- **[Clinical knowledge graphs from doctor-patient transcripts](https://github.com/SameekshaKini/clinical-kg-multiagent-pipeline):** A multi-agent pipeline of an extractor, a completeness sweep, a critic and a refiner, running on Qwen3 and DeepSeek-R1-distill. Forcing a fixed schema (7 node types, 6 edge types) did the most for the score, along with a fallback model for failed runs and BGE-M3 to merge duplicate entities. The composite score against a human-curated graph went from 0.562 to 0.822. Built for the UChicago AI + Science Hackathon, it also has a GraphRAG question-answering demo and a Whisper speech-to-text bonus.

- **[Fraud detection, from CSV to monitored service](https://github.com/jenithapatel/fraud-detection-mlops):** DVC versions the data, an Airflow DAG validates, preprocesses and trains logistic regression, XGBoost and FLAML AutoML candidates, and MLflow tracks the runs and keeps a champion model in its registry. The data is only 0.17% fraud, so models are judged on PR-AUC and recall at 90% precision, and class weights turned out to beat SMOTE. The champion is served with FastAPI in Docker (p95 of 3.2 ms for one transaction), while Prometheus, Evidently and Grafana watch for drift and schema changes under simulated shifts. GitHub Actions runs CI.

- **[Commodity futures pairs trading](https://github.com/SameekshaKini/commodity-pairs-trading):** A market-neutral strategy on 22 futures from 2000 to 2023. I tested every series for stationarity (ADF and KPSS), screened all 190 pairs with Engle-Granger cointegration, kept four that made economic sense, and sized each rolling window from that pair's own mean-reversion half-life. Static OLS, rolling OLS and VECM were compared with walk-forward validation and a held-out 2020 to 2023 stretch. Only soybeans against soybean meal held up (Sharpe 0.81), and the README explains why the other three didn't. Granger causality and Ornstein-Uhlenbeck forecasts round it out.

- **[Athlete lift feature store and AutoML](https://github.com/SameekshaKini/athlete-lift-feature-store-automl):** Predicts an athlete's total lift, though the real point was the pipeline around it. Two versions of the features (body measurements only, then with BMI, region and training-history flags) live in a Feast feature store with point-in-time joins. Four random forest runs are tracked in MLflow, with CodeCarbon recording the energy each one used. Then FLAML and H2O AutoML go up against my own model: AutoML's XGBoost was only 1.4% better in RMSE but trained 6.5× faster. The README is upfront that a Colab upload got cut off and lowered the scores.

- **[Distillation and quantization, fixed](https://github.com/SameekshaKini/model-compression-distillation-quantization):** Two course notebooks that didn't run. I tracked down why the distillation loss was `nan` and why quantization failed on the standard ResNet-18. Once fixed, the quantized PyTorch model came out about 4× smaller and 1.3× faster with little change in accuracy.

- **[A chatbot for the MS-ADS program](https://github.com/SameekshaKini/uchicago-msads-rag):** Answers questions about the program using only what's on its public website, and cites the pages it used. A crawler collects the pages, which get split into 150-word chunks, embedded with bge-small-en-v1.5 and stored in ChromaDB. The top 8 chunks go to GPT-4.1-mini through LangChain, with 10 turns of memory so follow-ups work, guardrails for off-topic questions and PII, and a Streamlit UI. I evaluated it four ways: heuristics, BLEU/ROUGE, LLM-as-judge and RAGAS.

---

## Technical Skills

- **Languages & Libraries:** Python, SQL, R, PySpark, PyTorch, scikit-learn, pandas, FastAPI
- **LLMs & NLP:** RAG (LangChain, FAISS, ChromaDB), multi-agent workflows, LLM-as-judge evaluation, LoRA/QLoRA fine-tuning, distillation, Hugging Face, CLIP
- **ML & Forecasting:** XGBoost, Random Forest, time series forecasting, walk-forward backtesting, A/B testing, Bayesian methods
- **MLOps & Cloud:** MLflow, DVC, Feast, Airflow, Docker, GitHub Actions, Prometheus, AWS, GCP, Snowflake, Spark

---

## Let's Connect!

- [LinkedIn](https://www.linkedin.com/in/sameeksha-kini-9a12211b1/)
- ✉️: sameekshakini@gmail.com
