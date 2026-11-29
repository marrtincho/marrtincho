# Hi, I'm Martín 👋

**Python & Machine Learning Developer** with 5 years of hands-on experience building end-to-end AI systems, mathematical optimization solvers, and automated workflows. 

I focus on engineering complete, production-ready solutions—from data ingestion and strict temporal validation to automated testing, self-hosted deployment, and documented architectural decisions—solving real-world problems across **hospitality operations** and **healthcare imaging**.

---

### 🛠 Tech Stack
* **Languages:** Python
* **ML & Deep Learning:** PyTorch, MONAI, nnU-Net, LightGBM, scikit-learn
* **Medical Imaging:** SimpleITK, pydicom, highdicom, DICOM SEG/SR
* **Optimization:** Google OR-Tools (CP-SAT)
* **RAG & Local LLMs:** ChromaDB, Embeddings, Ollama
* **Backend & UI:** FastAPI, Flask, Streamlit
* **Testing & Infrastructure:** pytest, Self-hosted Homelab, Cloudflare Tunnel

---

### 🚀 Featured Projects

#### 📅 [`hotel-shift-scheduler-cpsat`]([https://github.com/tu-usuario/hotel-shift-scheduler-cpsat](https://github.com/marrtincho/hotel-shift-scheduler-cpsat)) *(UI in Spanish)*
Automated front-desk shift scheduling solver built with **Google OR-Tools (CP-SAT)**, self-hosted on my homelab with a **live online demo**. Currently in final tuning ahead of permanent operational adoption.

#### 📈 [`hotel-revenue-forecast`]([https://github.com/tu-usuario/hotel-revenue-forecast](https://github.com/marrtincho/hotel-revenue-forecast))
30/60/90-day room-type occupancy forecasting system combining pickup modeling and gradient boosting.
* Built with strict temporal validation, mandatory business baseline comparisons, monotonic constraints for domain consistency, and a non-technical user interface.
* Documents two real production bugs—model overfitting to stale demand and desynchronized training logic—alongside the diagnostic methods used to catch them.

#### 🏨 [`reception-assistant-rag`]([https://github.com/tu-usuario/reception-assistant-rag](https://github.com/marrtincho/reception-assistant-rag)) *(Docs & UI in Spanish)*
Internal RAG assistant for hotel front-office teams powered by local LLMs via **Ollama**, answering operational queries directly from real hotel documentation without fine-tuning.
* **End-to-end architecture (221 tests):** Document ingestion, indexing, retrieval, Streamlit UI, semantic caching of validated answers, and an automated operational diagnostics dashboard.
* Architectural trade-offs documented in `docs/decisiones/`.

#### 🏥 [`picai-cspca-DICOM-pipeline`]([https://github.com/tu-usuario/picai-cspca-DICOM-pipeline](https://github.com/marrtincho/picai-cspca-DICOM-pipeline))
Cascaded 3D deep learning pipeline (**nnU-Net + MedicalNet + LightGBM**) for clinically significant prostate cancer detection, localization, and grading on mpMRI.
* Validated on real clinical DICOM data with PACS-compatible **DICOM SEG/SR** outputs.
* Includes honest metric reporting, explicit model limitations, and documented design rationale.

---

### 📫 Contact
* **Email:** mropero21@gmail.com
* **LinkedIn:** [linkedin.com/in/martin-ropero](https://www.linkedin.com/in/martin-ropero)
