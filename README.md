# Ngo Huu Dat

Final-year Artificial Intelligence student at FPT University, Ho Chi Minh City, and undergraduate researcher at AiTA Lab.

I work on applied deep learning, mainly **speech processing** and **biological sequence modeling** with foundation models. I also build the software that turns research models into usable applications.

## Research Interests
- Speech and speaker processing: speaker verification, self-supervised speech representations
- Bio-sequence modeling: DNA and protein foundation models, variant pathogenicity, splice-site prediction
- Multimodal fusion of pretrained embeddings with handcrafted features
- Deploying ML models as web applications

## Featured Projects

### [TriMVPP: Missense Variant Pathogenicity Prediction](https://github.com/datngo196/Missense_variant_pathogenicity_prediction)
*Capstone project, team of 4 · Jul 2026 – Dec 2026*

A multimodal model that predicts whether a missense variant is pathogenic. It combines DNA and protein foundation-model embeddings (Nucleotide Transformer, ESM) with biological features.

My part:
- Built the full-stack web platform (React + TypeScript, FastAPI, PostgreSQL, Docker), covering variant annotation with Ensembl VEP, batch inference with live progress, and prediction explanation with Integrated Gradients
- Added a PostgreSQL cache so repeated predictions return in about 18 ms instead of 4.78 s
- Sourced and processed 4 external test sets (ClinVar-HQ, ProteinGym, UniProt, MaveDB)
- Wrote the system design and project management chapters of the thesis

### [V-FUSE: Vietnamese Speaker Verification](https://github.com/datngo196/SpeechVeri_MultiFeatures)
*Research project, team lead (5 members) · Jan 2026 – Apr 2026*

Gated fusion of multi-layer self-supervised speech embeddings (WavLM, HuBERT) with spectral and pitch features for Vietnamese speaker verification.

- Led the team and built the data pipeline for a training corpus of 258k utterances from 2,380 speakers (WhisperX filtering and segmentation, fbank/MFCC/pitch extraction)
- Reached 2.99% EER on the Vietnamese test set, lower than re-benchmarked state-of-the-art models such as ReDimNet (4.00%) and CAM++ (4.94%)
- First-author paper at EAI FISAT 2026 (Springer), which I presented
- First Prize, IT Track, FPT University HCMC Student Research Competition 2026

### [IHNSplice: Splice-Site Prediction Under Class Imbalance](https://github.com/datngo196/Bio_sequence_Research_AITALAB)
*AiTA Lab, Bio-sequence team · Dec 2025 – Mar 2026*

An ensemble built on Nucleotide Transformer embeddings for splice-site prediction under heavy class imbalance.

- Benchmarked state-of-the-art models (SpliceTransformer, SpliceFormer, SpliceBERT, MaxEntScan) against the team's ensemble across 5 class-imbalance ratios
- Created the figures for the paper (ATC 2026)

### [HDS-ViPSV: Hybrid Dual-Stream Speaker Verification](https://github.com/datngo196/SpeakerVeri_ECAPA)
*Research project · Mar 2026 – Apr 2026*

An earlier speaker verification model combining ECAPA-TDNN with prosodic and spectral features; the starting point for V-FUSE. Second-author paper at ATC 2026.

## Other Projects
- **DNA foundation models across context lengths**: benchmarked HyenaDNA and DNABERT-2 for splice-site prediction with 300–10,000 bp windows (ECTI-CON 2026)
- **Transformer fine-tuning comparison**: Transformer, RoBERTa, LoRA-RoBERTa and DistilBERT on emotion classification; DistilBERT reached 90.5% accuracy, LoRA trained only 0.94% of parameters
- **Speech Emotion Recognition** (team project): 3D-CNN on a merged emotional speech corpus, with a PyQt desktop app

## Publications
1. **D. H. Ngo** et al., "V-FUSE: Dynamic Gating Fusion of Multi-layer Self-Supervised Embeddings and Spectral Features for Vietnamese Speaker Verification," *EAI FISAT 2026*, Springer.
2. Q. T. Do, A. T. M. Tran, **D. H. Ngo** et al., "Multimodal Fusion of DNA and Protein Foundation Models with Biological Features for Missense Variant Pathogenicity Prediction," *TAIMMA 2027* (accepted).
3. Q. T. Do, **D. H. Ngo** et al., "HDS-ViPSV: A Hybrid Dual-Stream Approach to Vietnamese Speaker Verification Using Spectral and Prosodic Features," *ATC 2026*.
4. …, **D. H. Ngo** et al., "IHNSplice: Improving Robustness of Splice Site Prediction Under Class Imbalance via Nucleotide Transformer Embeddings and Multi-Distribution Ensemble Learning," *ATC 2026*.
5. D. T. Nguyen, …, **D. H. Ngo** et al., "Benchmarking DNA Foundation Models for Splice Site Prediction Across Varying Context Lengths," *ECTI-CON 2026*.

## Experience
- **Undergraduate Researcher**, AiTA Lab, FPT University HCMC (Bio-sequence team) · Dec 2025 – Present
- **Cloud Intern**, AWS First Cloud Journey, Amazon Web Services Vietnam · Sep 2025 – Dec 2025

## Awards
- **First Prize, IT Track**: FPT University HCMC Student Research Competition 2026 (V-FUSE, team leader)
- **Honorable Student of Trimester**: FPT University, Summer 2025, Spring 2026, Summer 2026

## Skills
- **Languages:** Python, TypeScript/JavaScript, SQL
- **Machine learning:** PyTorch, Hugging Face Transformers and PEFT, TensorFlow/Keras, scikit-learn, XGBoost
- **Models:** Nucleotide Transformer, ESM, DNABERT-2, HyenaDNA, WavLM, HuBERT, ECAPA-TDNN
- **Data and audio:** NumPy, Pandas, librosa, WhisperX, pyannote, Ensembl VEP
- **Engineering:** FastAPI, React, PostgreSQL/pgvector, Docker, Git, GitHub Actions

## Contact
- Email: [datngo2005@gmail.com](mailto:datngo2005@gmail.com)
- LinkedIn: [linkedin.com/in/huudatngo196](https://www.linkedin.com/in/huudatngo196)
