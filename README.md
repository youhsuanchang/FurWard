# 🐾 FurWard
**Turning daily pet care into urgent, transparent shelter relief.**

[![Kaggle Competition](https://img.shields.io/badge/Kaggle-PetFinder.my%20AI%20Fur%20Good-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/competitions/petfinder-ai-fur-good)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Inference Cost](https://img.shields.io/badge/Inference%20Cost-~%240%20%2F%201k%20users-success)](#unit-economics--low-cost-architecture)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**FurWard** is a lightweight, NLP-driven digital fundraising and pet care triage platform built for the **[PetFinder.my - AI Fur Good](https://www.kaggle.com/competitions/petfinder-ai-fur-good)** hackathon. Instead of relying on a static *"Donate Now"* button, FurWard turns everyday pet-owner health check-ins into empathy-driven micro-donations (**Health-Twin Matching**) while giving resource-strapped shelters an automated tool to triage medical urgency, estimate funding gaps, and generate high-converting fundraising campaigns.

---

## 🎯 Problem & Motivation

1. **For Pet Owners**: Owners frequently notice subtle changes in their pet's weight, appetite, energy, or stool quality, but struggle to describe them in clinical terms or know whether to adjust diet vs. visit a vet immediately.
2. **For Shelters & Individual Rescuers**: Rescuers have their hands full caring for animals—they lack time to write compelling fundraising stories, struggle to estimate realistic medical/care budgets, and cannot afford expensive LLM API fees to keep AI tools running.
3. **The Fundraising Gap**: Traditional donation buttons lack emotional urgency and transparency. Donors want to know *who* they are helping, *why* it is urgent, and *how close* the animal is to its funding goal.

---

## 💡 How FurWard Works (The Dual-Sided Loop)

FurWard unifies **Pet Owner Care** and **Shelter Fundraising** under a single, ultra-low-cost **Multimodal (NLP + Tabular) Triage Engine**:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    CORE ENGINE: NLP + Tabular Fusion                    │
│  Inputs: Weight, Age, Neuter Status, Appetite, Energy, Stool Score (1-7) │
│          + Free-Text Symptom Notes (MiniLM / TF-IDF + LightGBM)         │
└───────────────┬─────────────────────────────────────────┬───────────────┘
                │                                         │
                ▼                                         ▼
┌───────────────────────────────┐         ┌───────────────────────────────┐
│      1. PET OWNER PORTAL      │         │     2. SHELTER DASHBOARD      │
│ • Free Traffic-Light Triage   │         │ • Auto-Urgency Ranking        │
│   (Green / Yellow / Red)      │         │ • Care & Medical Gap ($ USD)  │
│ • Zero-Hallucination Advice   │         │ • Live Progress Bars          │
│ • $3 Charity Unlock: 7-Day    │         │ • Auto-Generated Campaign     │
│   Feeding Plan + Vet Checklist│         │   Copy from Care Logs         │
└───────────────┬───────────────┘         └───────────────▲───────────────┘
                │                                         │
                └──────────► HEALTH-TWIN MATCHING ────────┘
                  "Your tabby has mild weight/GI sensitivity.
                   Meet 'Oyen' at the shelter recovering from
                   pancreatitis—$18 away from his prescription diet!"
