# ML System Design

> Production-grade system designs for ranking, retrieval, recommendation, and ML platform workflows.

This repository focuses on end-to-end ML system design: how models, features, serving paths, observability, and rollout strategies fit together when the target is a real product rather than a notebook demo.

## Current Designs

### 1. News Feed Ranking System

Personalized feed ranking at 100M+ DAU scale with two-stage retrieval, ranking, feature stores, and experimentation loops.

[→ View Design](designs/01-newsfeed-ranking.md)

### 2. Commerce Recommendation Stack

Companion architecture for the first-wave applied systems projects: two-tower candidate generation, DCN/DCN-V2 ranking, online features, ONNX serving, and rollout strategy.

[→ View Design](designs/02-commerce-recommendation-stack.md)

## What These Designs Emphasize

- Scale and latency budgets that force concrete design trade-offs
- Separation of retrieval, ranking, and serving responsibilities
- Feature freshness, online inference, and fallback behavior
- Evaluation paths that connect offline metrics to launch decisions
- Observability, rollout, and operational safety for ML systems

## Planned Next Designs

- Search ranking
- Real-time bidding
- Fraud and risk decisioning
- Explore/exploit recommendation systems
- Embedding-based retrieval

These are intentionally listed as planned until the design documents are fully written and reviewed.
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
