## Hi, I'm Sameeksha

I'm finishing my master's in Applied Data Science at the University of Chicago.

I build ML models and love seeing how people end up using them. At ANAROCK that was lead scoring for a sales team, at Rocket Mortgage it's been forecasting missed opportunities, and for my Adobe Research capstone it's getting LLMs to write the way a specific person does and checking whether the output is actually good.

**I'm looking for ML and applied scientist roles starting January 2027.** 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/sameeksha-kini-9a12211b1/)

---

## Projects

- **[StylePrism: writing like a specific person](https://github.com/jenithapatel/what-drives-personalization):** Most personalized writing models know what someone writes about, not how they write. StylePrism is a taxonomy of 28 style aspects, and SP-Refine fills it in from a person's past texts, drafts from them, then revises twice against the profile. Across three LLMs on LongLaMP it beat the retrieval baseline in 25 of 27 comparisons. This was my capstone with Adobe Research, and the [paper](https://arxiv.org/abs/2611.27211) is under review at ACL.

- **[Spotting AI-generated images](https://github.com/Devanshu1503/CV_project_genimage-detection):** Can a detector trained on one image generator catch fakes from ones it has never seen? A ResNet-50 and CLIP/DINOv2 linear probes, trained on Stable Diffusion 1.4 only, were tested on seven other generators, and CLIP generalized best (0.839 mean AUROC vs 0.728, with bootstrap confidence intervals). Grad-CAM showed what the ResNet actually looks at, and the project caught a JPEG vs PNG shortcut that let a decision tree score 100% from file metadata alone. Augmentation fixed most of the damage from compression and blur. The second half compares SDXL-Turbo and SD-Turbo as generators on realism (KID), prompt match (CLIP) and speed, and how often the detectors catch their fakes.

- **[Clinical knowledge graphs from doctor-patient transcripts](https://github.com/SameekshaKini/clinical-kg-multiagent-pipeline):** A multi-agent pipeline (extractor, completeness sweep, critic, refiner) on Qwen3 and DeepSeek-R1-distill. A fixed schema, a fallback model and BGE-M3 entity merging lifted the composite score against a human-curated graph from 0.562 to 0.822. Built for the UChicago AI + Science Hackathon.

- **[Predicting job failures in a compute cluster](https://github.com/djdhawal/bayesian-failure-prediction-on-cluster-traces)** · Jobs in Google's Borg cluster traces drift through degraded states before they fail, so a row by row classifier misses the path. A Bayesian hidden Markov model with three latent states, written in NumPyro and JAX and fitted with stochastic variational inference on 724 job sequences, learns those regimes from CPU and memory usage alone. Decoded with the forward algorithm and Viterbi, one state holds about 81% of all kill events.

- **[Fraud detection, from CSV to monitored service](https://github.com/jenithapatel/fraud-detection-mlops):** DVC versions the data, an Airflow DAG trains logistic regression, XGBoost and AutoML candidates, and MLflow tracks the runs and keeps the champion in its registry. On 0.17% fraud, class weights beat SMOTE. The model is served with FastAPI in Docker (about 3 ms per transaction), with Prometheus and Evidently watching for drift and GitHub Actions running CI.

- **[Commodity futures pairs trading](https://github.com/SameekshaKini/commodity-pairs-trading):** A market-neutral strategy on 22 futures. I screened 190 pairs with cointegration tests, kept four, and compared static OLS, rolling OLS and VECM with walk-forward validation and a held-out 2020 to 2023 stretch. Only soybeans against soybean meal held up (Sharpe 0.81), and the README explains why the others didn't. Granger causality and Ornstein-Uhlenbeck forecasts round it out.

- **[Athlete lift feature store and AutoML](https://github.com/SameekshaKini/athlete-lift-feature-store-automl):** Predicts an athlete's total lift, though the point was the pipeline: two feature versions in Feast, four MLflow runs with CodeCarbon energy tracking, and FLAML and H2O AutoML benchmarked against my own model (AutoML was only 1.4% better and trained 6.5× faster). The README is upfront about a cut-off upload that lowered the scores.

- **[A chatbot for the MS-ADS program](https://github.com/SameekshaKini/uchicago-msads-rag):** Answers questions using only the program's public website, and cites the pages it used. A crawler, 150-word chunks, bge-small-en-v1.5 embeddings and ChromaDB feed GPT-4.1-mini through LangChain, with memory for follow-ups, guardrails and a Streamlit UI. Evaluated with BLEU/ROUGE, LLM-as-judge and RAGAS.

---

## Technical Skills

**Languages & Data**<br>
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4169E1?logo=postgresql&logoColor=white) ![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Spark](https://img.shields.io/badge/Spark-E25A1C?logo=apachespark&logoColor=white)

**ML & LLMs**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)<br>
RAG, multi-agent workflows, LLM-as-judge evaluation, LoRA/QLoRA fine-tuning, time series forecasting, A/B testing

**MLOps & Cloud**<br>
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E) ![GCP](https://img.shields.io/badge/GCP-4285F4?logo=googlecloud&logoColor=white)<br>
DVC, Feast, Prometheus, CI/CD, drift monitoring

---

## Let's Connect!

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/sameeksha-kini-9a12211b1/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/SameekshaKini)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:sameekshakini@uchicago.edu)
