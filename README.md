# ML System Design

> Production-grade system designs for machine learning applications at scale.

This repository contains comprehensive system design documents for building real-world ML systems, with focus on recommendation systems, search, ranking, and personalization.

## 🎯 Purpose

Demonstrate **end-to-end ML system design** capabilities:
- **Scale**: Handle millions of users, billions of items
- **Latency**: Real-time inference (<100ms P99)
- **Quality**: Balance offline metrics ↔ online impact
- **Reliability**: Production-grade serving, monitoring, debugging
- **Trade-offs**: Explicit design decisions with rationale

## 📂 System Designs

### 1. News Feed Ranking System
**Problem**: Rank billions of posts for personalized news feeds (Facebook, Twitter, LinkedIn style)

**Challenges**:
- Real-time personalization at scale (100M+ DAU)
- Fresh content vs relevance trade-off
- Engagement metrics vs user experience
- Multi-objective optimization (engagement, safety, diversity)

[→ View Design](designs/01-newsfeed-ranking.md)

**Key Components**:
- Two-stage retrieval + ranking pipeline
- Point-wise/pair-wise/list-wise ranking models
- Feature engineering (user, item, context, interactions)
- Online learning with delayed feedback
- A/B testing framework

---

### 2. Video Recommendation System
**Problem**: Recommend videos to maximize watch time (YouTube, TikTok, Netflix style)

**Challenges**:
- Billion-scale candidate generation
- Session-based modeling (sequential behavior)
- Cold start (new users, new videos)
- Filter bubbles vs diversity
- Latency constraints (<50ms P99)

[→ View Design](designs/02-video-recommendations.md)

**Key Components**:
- Candidate generation (collaborative filtering, content-based, hybrid)
- Two-tower neural models for retrieval
- Multi-gate mixture of experts (MMoE) for ranking
- Approximate nearest neighbor search (FAISS, ScaNN)
- Online serving with caching strategies

---

### 3. Search Ranking System
**Problem**: Rank search results for relevance (Google, Amazon, Airbnb style)

**Challenges**:
- Query understanding and rewriting
- Billions of documents, sub-second latency
- Personalization vs universal relevance
- Learning to rank with sparse labels
- Position bias in click data

[→ View Design](designs/03-search-ranking.md)

**Key Components**:
- Query processing pipeline (NER, intent classification, spell correction)
- Inverted index + vector search hybrid retrieval
- Learning-to-rank models (LambdaMART, LambdaRank)
- Click model for position bias correction
- Query auto-complete and suggestions

---

### 4. Real-Time Bidding System
**Problem**: Ad auction and ranking for real-time bidding (Google Ads, Facebook Ads style)

**Challenges**:
- Sub-10ms latency for bid requests
- Multi-objective optimization (CTR, CVR, revenue)
- Budget pacing and delivery
- Cold start for new campaigns
- Fraud detection

[→ View Design](designs/04-rtb-ad-system.md)

**Key Components**:
- Real-time prediction (CTR, CVR models)
- Auction mechanism (second-price, VCG)
- Budget pacing algorithms
- Feature store with low-latency lookup
- Real-time bidding infrastructure

---

### 5. Fraud Detection System
**Problem**: Detect fraudulent transactions in real-time (Stripe, PayPal style)

**Challenges**:
- Extreme class imbalance (0.01-1% fraud rate)
- Adversarial environment (fraudsters adapt)
- Real-time decision (<100ms)
- Explainability for manual review
- False positives hurt UX

[→ View Design](designs/05-fraud-detection.md)

**Key Components**:
- Multi-model ensemble (XGBoost, neural networks, rules)
- Graph-based features (device networks, velocity checks)
- Real-time feature computation
- Feedback loop with fraud analyst labels
- A/B testing framework for model updates

---

### 6. Personalized Email Ranking
**Problem**: Rank emails to prioritize important messages (Gmail, Outlook style)

**Challenges**:
- Cold start for new senders
- Concept drift (importance changes over time)
- Privacy constraints (can't use email content)
- Multi-device synchronization
- User control vs automation

[→ View Design](designs/06-email-ranking.md)

**Key Components**:
- Sender reputation features
- User engagement signals (opens, replies, deletes)
- Time-decay features
- Neural ranking model
- User-controllable filters and rules

---

### 7. Recommendation System with Exploration
**Problem**: Balance exploitation (show what users like) vs exploration (discover new interests)

**Challenges**:
- Exploration/exploitation trade-off
- Filter bubbles and echo chambers
- Diversity vs relevance
- Long-term user satisfaction
- Measurement (short-term metrics vs long-term value)

[→ View Design](designs/07-explore-exploit-recsys.md)

**Key Components**:
- Multi-armed bandit algorithms (ε-greedy, Thompson sampling, UCB)
- Contextual bandits for personalization
- Diversity injection strategies
- Long-term value modeling
- A/B testing for exploration strategies

---

### 8. Embedding-Based Retrieval System
**Problem**: Build semantic search with embeddings (Semantic Scholar, Notion style)

**Challenges**:
- Training embeddings at scale
- Approximate nearest neighbor search (billion-scale)
- Embedding drift over time
- Multi-modal embeddings (text, images, code)
- Online vs offline indexing

[→ View Design](designs/08-embedding-retrieval.md)

**Key Components**:
- Two-tower model training (contrastive learning)
- Hard negative mining
- FAISS / ScaNN for ANN search
- Online index updates
- Hybrid retrieval (embeddings + keywords)

---

## 🛠 Common Components

All designs include:

### Data Pipeline
- **Offline**: Batch feature engineering (Spark, BigQuery)
- **Nearline**: Streaming aggregations (Kafka, Flink)
- **Online**: Real-time feature computation (feature store)

### Model Training
- **Data collection**: Logging, sampling strategies
- **Feature engineering**: User, item, context, cross features
- **Model architecture**: Neural networks, GBDTs, ensembles
- **Training**: Distributed training, hyperparameter tuning
- **Evaluation**: Offline metrics, online A/B tests

### Model Serving
- **Prediction service**: TensorFlow Serving, TorchServe, custom
- **Feature store**: Low-latency feature lookup
- **Caching**: Multi-level caching (model, features, predictions)
- **Fallback**: Graceful degradation on failures

### Monitoring & Debugging
- **Metrics**: Prediction latency, throughput, error rates
- **Model quality**: Online metrics (CTR, conversion, engagement)
- **Alerting**: Anomaly detection on key metrics
- **Debugging**: Logging, tracing, reproducibility

### Experimentation
- **A/B testing**: Treatment assignment, metric tracking
- **Analysis**: Statistical significance, confidence intervals
- **Iteration**: Feature launches, model updates

---

## 📊 Design Template

Each design follows this structure:

```markdown
# System Name

## 1. Problem Statement
- Functional requirements
- Non-functional requirements (scale, latency, consistency)
- Constraints

## 2. Architecture Overview
- High-level diagram
- Key components
- Data flow

## 3. Data Pipeline
- Offline batch processing
- Nearline streaming
- Online real-time

## 4. Model Design
- Candidate generation (retrieval)
- Ranking model
- Multi-objective optimization

## 5. Feature Engineering
- User features
- Item features
- Context features
- Interaction features

## 6. Training Pipeline
- Data collection
- Sampling strategies
- Training infrastructure
- Evaluation metrics

## 7. Serving Infrastructure
- Prediction service
- Feature store
- Caching strategy
- Latency optimization

## 8. Monitoring & Debugging
- Key metrics
- Alerting
- Debugging tools

## 9. A/B Testing
- Experiment design
- Metric tracking
- Launch criteria

## 10. Trade-offs & Alternatives
- Design decisions
- Considered alternatives
- Future improvements
```

---

## 🎓 Design Principles

### 1. Start with Requirements
- **Functional**: What must the system do?
- **Non-functional**: Scale, latency, consistency requirements
- **Constraints**: Budget, team size, timeline

### 2. Simple Before Complex
- Start with baselines (collaborative filtering, logistic regression)
- Add complexity only when justified by metrics
- Complexity budget: each component must earn its place

### 3. Measure Everything
- **Offline metrics**: AUC, NDCG, MRR, recall@k
- **Online metrics**: CTR, conversion, engagement, revenue
- **System metrics**: Latency, throughput, error rate

### 4. Build for Iteration
- Easy to deploy new models
- Fast experimentation cycle
- Gradual rollouts with feature flags
- Rollback mechanisms

### 5. Design for Failure
- Graceful degradation (fallback to simpler models)
- Circuit breakers
- Retries with exponential backoff
- Monitoring and alerting

---

## 💡 Interview Prep Tips

### Common Questions

**"Design a recommendation system for [X]"**
1. Clarify requirements (users, items, scale, latency)
2. Sketch two-stage pipeline (retrieval + ranking)
3. Discuss data collection and features
4. Cover online serving architecture
5. Mention monitoring and A/B testing

**"How would you handle cold start?"**
- New users: Demographics, onboarding quiz, trending items
- New items: Content-based features, creator history, exploration
- Hybrid: Blend cold-start strategies with collaborative filtering

**"How do you balance multiple objectives?"**
- Multi-task learning (shared bottom + task-specific towers)
- Weighted combination with learned/manual weights
- Constrained optimization (maximize X subject to Y > threshold)

**"How do you deal with scalability?"**
- Two-stage retrieval (cast wide net, then rank top-k)
- Approximate nearest neighbor search (FAISS, ScaNN)
- Caching at multiple levels
- Horizontal scaling with load balancing

---

## 📚 Further Reading

**Books**:
- [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) - Chip Huyen
- [Machine Learning System Design Interview](https://www.amazon.com/Machine-Learning-System-Design-Interview/dp/1736049127) - Ali Aminian
- [Designing Data-Intensive Applications](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) - Martin Kleppmann

**Papers**:
- [Deep Neural Networks for YouTube Recommendations](https://research.google/pubs/pub45530/)
- [Wide & Deep Learning for Recommender Systems](https://arxiv.org/abs/1606.07792)
- [Modeling Task Relationships in Multi-task Learning (MMoE)](https://dl.acm.org/doi/10.1145/3219819.3220007)

**Courses**:
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/)
- [Made With ML](https://madewithml.com/)

---

## 🚀 How to Use This Repository

**For Interviews**:
1. Read design docs to understand patterns
2. Practice whiteboarding the architectures
3. Focus on trade-offs and alternatives
4. Prepare to deep-dive on any component

**For Learning**:
1. Implement simplified versions
2. Benchmark against baselines
3. Measure offline → online metric correlation
4. Deploy and monitor in production

**For Work**:
1. Adapt designs to your specific use case
2. Start with MVP (minimum viable product)
3. Iterate based on metrics
4. Share learnings with team

---

## 📫 Contact

- Email: joshidheeraj1992@gmail.com
- GitHub: [@DJ92](https://github.com/DJ92)
- Blog: [dj92.github.io/interview-notes](https://dj92.github.io/interview-notes)

---

*Part of my professional portfolio demonstrating ML system design expertise. Check out my [AI Research Portfolio](https://github.com/DJ92/ai-research-portfolio) for implementation-focused projects.*
