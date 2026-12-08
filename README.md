# Hi, I'm Gevher Büşra Yetişen 👋

**Computer Engineering Senior @ Erciyes University** | **Front-End Developer & Aspiring UX/UI Designer**

I build user-centered digital products that bridge **software engineering rigor**, **human-computer interaction (HCI)**, and **applied machine learning**. Currently working on my senior graduation thesis focused on comparative CNN architectures and allergen-aware LLM recipe generation.

---

### 🚀 Featured Project: SmartRecipe Ecosystem
**Graduation Thesis (Project ID: 27111402)** — *Comparative Analysis of CNN Architectures and LLM-Based Intelligent Recipe Assistant*

SmartRecipe is a modular full-stack AI platform that identifies food dishes from images using fine-tuned deep learning models and generates personalized, allergen-adapted recipes with bilingual (EN/TR) support.

```text
[ Food Image ] ──▶ [ SmartRecipe-CNN-Evaluator ] ──▶ [ SmartRecipe-Backend ] ──▶ [ SmartRecipe-Dashboard ]
                    (PyTorch / EfficientNet-B1)       (FastAPI / PostgreSQL)      (Angular / Tailwind UI)

Module,Repository,Tech Stack,Role
Frontend UI,SmartRecipe-Dashboard,"Angular, TypeScript, Tailwind CSS","Interactive dashboard, EN/TR i18n, allergen filtering, CNN model selector"
Backend API,SmartRecipe-Backend,"Python, FastAPI, PostgreSQL","RESTful API, user dietary profile persistence, LLM recipe orchestration"
AI & Vision,SmartRecipe-CNN-Evaluator,"PyTorch, Torchvision, Matplotlib","Food-101 benchmarking (ResNet-50, EfficientNet-B1, MobileNetV3, DenseNet-121, VGG-16)"
