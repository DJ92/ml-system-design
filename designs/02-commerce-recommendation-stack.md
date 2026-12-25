# Commerce Recommendation Stack

> Design a commerce recommendation stack that connects candidate generation, deep ranking, online features, ONNX serving, and rollout strategy.

## 1. Problem Statement

### Functional Requirements

- Generate relevant product candidates for each user and request context
- Rank the candidate set with a deep model that can incorporate sparse, dense, and crossed features
- Serve predictions under strict latency budgets
- Support slice analysis, experimentation, and safe rollout
- Fall back gracefully when online features or model runtimes degrade

### Non-Functional Requirements

These are design targets, not measured results.

- Scale: tens of millions of users and a catalog with millions of products
- Latency: candidate generation plus ranking within a sub-100ms P99 target
- Availability: 99.9%+ for core ranking paths
- Freshness: recent interactions and item signals reflected quickly
- Cost: inference and feature-store access must remain bounded

### Constraints

- No use of sensitive or employer-specific data
- Feature freshness and cache behavior matter as much as raw model quality
- Offline evaluation must support public datasets and portfolio-safe reproduction

---

## 2. Architecture Overview

```text
request
  -> API gateway
  -> candidate generation service
      -> user profile store
      -> item embedding index
  -> ranking service
      -> online feature store
      -> ranker model runtime (PyTorch or ONNX)
      -> business-rule / safety reranker
  -> response
```

### Core Components

1. Candidate generation
   - Two-tower retrieval narrows the catalog to a few hundred candidates.
   - ANN index supports low-latency top-k lookup.

2. Ranking
   - DCN/DCN-V2-style ranker scores the candidate set using sparse and dense features.
   - Calibration and slice metrics are tracked alongside ranking quality.

3. Feature layer
   - Offline features are generated in batch.
   - Nearline aggregates refresh user and item activity.
   - Online features fill freshness gaps for request-time context.

4. Serving runtime
   - PyTorch runtime is the development baseline.
   - ONNX Runtime is the optimized CPU-serving path.
   - Cache and fallback logic protect the tail latency budget.

---

## 3. Data Flow

### Offline

- Build the cleaned interaction table from commerce impression or interaction logs.
- Train the two-tower retrieval model and the ranker from the same feature schema.
- Export item embeddings and ranker checkpoints.

### Nearline

- Update rolling user and item aggregates such as recent clicks, product age, and recency features.
- Refresh popular-item signals and monitoring counters.

### Online

1. Request arrives with user ID and context.
2. Candidate generation fetches the user representation and retrieves top-k product IDs.
3. Ranking fetches online features for the user-candidate pairs.
4. Ranker scores candidates and returns the top results.
5. Monitoring records latency, feature freshness, and score distributions.

---

## 4. Candidate Generation

### Model

- Two-tower architecture with user and item towers
- Shared embedding dimension for ANN-friendly retrieval
- Mixed sparse and dense features

### Evaluation

- Recall@50 / Recall@100
- MRR@100
- Coverage and novelty
- Cold-start slices

### Failure Modes

- Popularity collapse toward head items
- Embedding drift after item metadata changes
- Candidate sets too small for the downstream ranker to recover relevance

---

## 5. Ranking Model

### Model

- Logistic regression and shallow MLP baselines
- DCN and DCN-V2 mainline models
- Sparse IDs embedded and concatenated with dense features
- Crossed features for user-item or user-category interactions

### Evaluation

- AUC
- Log loss
- NDCG@10
- Calibration / ECE
- CPU inference latency

### Failure Modes

- Overfitting on head users or head products
- Calibration drift while ranking metrics remain stable
- Cross features improving offline metrics but hurting serving footprint

---

## 6. Serving Infrastructure

### Runtime Options

- PyTorch
  - simplest development and debugging path
  - slower and heavier for CPU inference

- ONNX Runtime
  - optimized CPU-serving path
  - export and parity validation required

### Online Feature Access

- Cache hot user and item features to protect p99 latency
- Bound request-time feature fetches with timeouts
- Fall back to stale or default features when the live path degrades

### Fallback Strategy

1. ONNX path unavailable
   - fall back to native runtime if available
2. Feature fetch timeout
   - use cached or default features
3. Ranker unavailable
   - return heuristic or popularity-based ordering

---

## 7. Observability And Rollout

### Metrics

- Candidate-generation latency
- Ranker latency
- Feature-store latency
- Cache hit rate
- Score distribution drift
- Recall / NDCG offline dashboards

### Rollout

- Shadow mode for new checkpoints
- Canary rollout with latency and quality guardrails
- Slice-based regression checks before broader rollout
- Fast rollback to the previous checkpoint or heuristic path

---

## 8. Public Implementation Mapping

This system design is intentionally paired with the Applied-ML projects:

- `Applied-ML/recommendation-systems/01-two-tower-candidate-generation/`
  - candidate generation and ANN retrieval
- `Applied-ML/ranking-systems/01-dcnv2-commerce-ranking/`
  - deep ranking and evaluation
- `Applied-ML/serving-systems/01-onnx-latency-lab/`
  - ONNX export, latency benchmarking, and mocked feature-store serving path

Together they form one public-safe recommendation stack rather than three isolated demos.
