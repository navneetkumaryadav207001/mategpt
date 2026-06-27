Phase 0 — Research Planning
 Finalize research question
 Decide paper title (working title)
 Define hypotheses
 List contributions
 Create GitHub repository
 Create experiment logbook
 Create results spreadsheet
 Create folder structure
 Create paper outline
 Define evaluation metrics
 Decide compute budget
Phase 1 — Literature Review
Chess
 BT3 architecture
 Leela Chess Zero
 Maia
 ChessGPT
 Chess transformers
 Neural chess evaluation papers
Representation Learning
 Linear probing papers
 Latent representation papers
 Interpretability papers
Multimodal LLMs
 CLIP
 LLaVA
 Flamingo
 BLIP-2
 Q-Former
 ImageBind
RL
 GRPO
 RLHF
 RLAIF
Phase 2 — Infrastructure
 BT3 inference pipeline
 Stockfish pipeline
 Random position generator
 Dataset generator
 Embedding extraction
 Projector implementation
 Qwen loading
 LoRA setup
 GRPO pipeline
 Evaluation scripts
 Automatic logging
 Seed reproducibility
Phase 3 — Dataset
Position Generation
 Random positions
 Tactical positions
 Strategic positions
 Endgames
 Mating positions
 Opening positions
 Real-game positions
Stockfish Labels
 Centipawn
 Mate score
 Best move
 Principal variation
 Depth
Language Labels
 Template explanations
 LLM-generated explanations
 Think traces
 Short explanations
 Long explanations
Dataset
 Train split
 Validation split
 Test split
 Dataset documentation
 Dataset statistics
Phase 4 — Baselines
 Stockfish
 BT3 WDL
 ChessGPT
 FEN → Qwen
 Random baseline
 Small MLP probe
Phase 5 — Experiment 1
Representation Probing

Predict from latent:

 Material
 Pawn count
 Piece count
 Side to move
 Castling rights
 Check
 Mate threat
 Centipawn
 Opening family
 Phase of game

Document:

 Accuracy
 Failure cases
 Insights
Phase 6 — Experiment 2
Latent → Language
 Projector
 SFT
 LoRA

Evaluate:

 Evaluation accuracy
 Explanation quality
 Hallucination rate
 Chess terminology
 Human readability
Phase 7 — Experiment 3
Chain of Thought

Compare:

 Without thinking
 With thinking

Measure:

 Accuracy
 Calibration
 Length
 Hallucinations
Phase 8 — Experiment 4
GRPO

Reward:

 Evaluation
 Best move
 PV agreement

Measure

 Improvement
 Stability
 Reward hacking
 Sample efficiency
Phase 9 — Ablations

Embedding

 Mean pooled
 Full 64×768
 Random embeddings

Projector

 Linear
 2-layer MLP
 Deep projector

Training

 Frozen Qwen
 LoRA
 Different LoRA ranks

Dataset

 Small
 Medium
 Large
Phase 10 — Bonus Experiments
 Next move prediction
 PV prediction
 Explain Stockfish move
 Opening recognition
 Tactical motif detection
 Chess puzzle solving
Phase 11 — Analysis

Latent Space

 PCA
 UMAP
 t-SNE

Statistics

 Correlations
 Cluster analysis
 Failure analysis

Interpretability

 Neuron inspection
 Embedding similarity
 Layer comparison
Phase 12 — Paper
Writing
 Abstract
 Introduction
 Related Work
 Method
 Dataset
 Experiments
 Results
 Discussion
 Limitations
 Future Work
 Conclusion
Figures
 Pipeline diagram
 Architecture
 Dataset pipeline
 Training curves
 Evaluation plots
 Latent visualization
 Qualitative examples
Tables
 Baselines
 Ablations
 Main results
 Failure cases
Phase 13 — Open Source

Repository

 Clean code
 README
 Installation guide
 Examples
 Colab notebook
 Docker
 Requirements
 License
 Model weights
 Dataset release
Phase 14 — Documentation

Technical

 Architecture docs
 Training docs
 Dataset docs
 API docs

Tutorials

 Quickstart
 Training guide
 Evaluation guide
Phase 15 — Website
 Landing page
 Interactive demo
 Results gallery
 Paper link
 GitHub link
 Model download
Phase 16 — Social Media
During Development
 Project announcement
 Weekly progress posts
 Interesting failures
 Architecture diagrams
 Training clips
 Screenshots
 Latent visualizations
Release
 Paper announcement
 GitHub announcement
 Model release
 Dataset release
 Demo video
 Blog post
 Reddit posts
 Hacker News submission
 LinkedIn post
 X thread
Phase 17 — Video
 Project teaser
 Full technical walkthrough
 Dataset creation
 Training explanation
 Results analysis
 Lessons learned
Phase 18 — Publication
 Internal review
 Reproduce all experiments from scratch
 Verify figures
 Verify tables
 Grammar review
 Anonymous version (if required)
 Submit to arXiv
 Submit to conference/workshop
 Address reviewer feedback
 Camera-ready version
Phase 19 — Post-Publication
 Open-source maintenance
 Bug fixes
 Community Q&A
 Follow-up experiments
 Benchmark submissions
 Collect citations
 Plan the next paper