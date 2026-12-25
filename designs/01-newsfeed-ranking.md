# News Feed Ranking System

> Design a personalized news feed ranking system (Facebook, Twitter, LinkedIn style)

## 1. Problem Statement

### Functional Requirements
- **Personalized feed**: Show most relevant posts for each user
- **Real-time**: New posts appear quickly (< 5 min latency)
- **Engagement optimization**: Maximize time spent, clicks, likes, comments
- **Diversity**: Mix content types (friends, pages, ads, groups)
- **Safety**: Filter spam, harmful content, misinformation

### Non-Functional Requirements

These are design targets, not measured results.

- **Scale**: 100M+ daily active users (DAU)
- **Load**: 10B+ posts generated daily
- **Latency**: < 100ms P99 for feed generation
- **Availability**: 99.99% uptime
- **Throughput**: 1M+ feed requests per second

### Constraints
- Budget: Inference cost < $0.001 per user per day
- Privacy: Cannot use sensitive personal data
- Fairness: Avoid filter bubbles and echo chambers

---

## 2. Architecture Overview

```
┌─────────────┐
│   Client    │ (Mobile/Web App)
└──────┬──────┘
       │ HTTP/GraphQL
       ↓
┌─────────────────────┐
│   API Gateway       │ (Load balancing, rate limiting)
└──────┬──────────────┘
       │
       ↓
┌──────────────────────────────────────┐
│   Feed Ranking Service               │
│  ┌────────────┐   ┌────────────────┐ │
│  │ Candidate  │→ │  Ranking       │ │
│  │ Generation │   │  Model         │ │
│  └────────────┘   └────────────────┘ │
└──────┬───────────────────────────────┘
       │
       ↓
┌──────────────────────────────────────┐
│   Feature Store                      │
│  (User features, post features)      │
└──────────────────────────────────────┘
```

### Data Flow

```
User request
    ↓
1. Candidate Generation (retrieve ~1000 posts)
    ↓
2. Feature Lookup (fetch user & post features)
    ↓
3. Ranking Model (score and rank candidates)
    ↓
4. Re-ranking (diversity, business rules)
    ↓
5. Return top-K posts (typically K=50)
```

---

## 3. Data Pipeline

### Offline (Batch Processing)
**Frequency**: Daily

```sql
-- User features (BigQuery/Spark)
SELECT
    user_id,
    COUNT(DISTINCT friend_id) as num_friends,
    AVG(engagement_score) as avg_engagement_last_30d,
    ARRAY_AGG(DISTINCT interest) as interests,
    user_segment  -- demographic, behavior cluster
FROM user_activity
WHERE date >= CURRENT_DATE() - 30
GROUP BY user_id
```

**Storage**: Feature store (Redis, DynamoDB)

### Nearline (Streaming)
**Frequency**: Real-time (< 1 min latency)

```python
# Kafka/Flink streaming pipeline
def process_interaction(event):
    """Update user engagement metrics in real-time"""
    user_id = event['user_id']
    post_id = event['post_id']
    action = event['action']  # 'like', 'comment', 'share', 'click'

    # Update user-level features
    increment_counter(f"user:{user_id}:interactions", action, window='1h')

    # Update post-level features
    increment_counter(f"post:{post_id}:engagement", action, window='1h')

    # Update user-author affinity
    author_id = get_author(post_id)
    increment_score(f"user:{user_id}:author_affinity:{author_id}", weight=action_weight[action])
```

### Online (Real-time)
**Computed during request**:
- Time since post created (recency)
- User-post similarity (cosine similarity on embeddings)
- Context features (time of day, device, location)

---

## 4. Candidate Generation (Retrieval)

**Goal**: Narrow 10B posts → ~1000 candidates per user

### Sources (Multi-Source Retrieval)

**1. Friend Activity** (40% weight)
```sql
SELECT post_id, created_at, author_id
FROM posts
WHERE author_id IN (SELECT friend_id FROM friendships WHERE user_id = ?)
  AND created_at > NOW() - INTERVAL '3 days'
ORDER BY created_at DESC
LIMIT 500
```

**2. Interest-Based** (30% weight)
```python
# Vector search: Find posts similar to user interests
user_embedding = get_user_embedding(user_id)  # [300-d vector]

# ANN search in FAISS index
candidate_post_ids, distances = faiss_index.search(
    user_embedding.reshape(1, -1),
    k=300
)
```

**3. Trending Posts** (20% weight)
```python
# Top engaging posts globally in last 6 hours
trending_posts = redis.zrevrange(
    'trending:global:6h',
    start=0,
    end=200,
    withscores=True
)
```

**4. Followed Pages** (10% weight)
```sql
SELECT post_id FROM posts
WHERE page_id IN (SELECT page_id FROM page_follows WHERE user_id = ?)
  AND created_at > NOW() - INTERVAL '2 days'
LIMIT 100
```

**Deduplication**: Remove posts user has already seen (bloom filter)

---

## 5. Feature Engineering

### User Features (50+ features)
```python
user_features = {
    # Demographics
    'age_bucket': 25-34,
    'country': 'US',
    'language': 'en',

    # Engagement history
    'avg_session_duration_7d': 1200.0,  # seconds
    'num_posts_liked_7d': 45,
    'num_comments_7d': 12,
    'num_shares_7d': 3,

    # Interests (embedding)
    'interest_embedding': [0.12, -0.34, ...],  # 128-d

    # Temporal patterns
    'most_active_hour': 19,  # 7 PM
    'weekday_vs_weekend_ratio': 1.3,

    # Social graph
    'num_friends': 342,
    'num_pages_followed': 28,
    'graph_centrality': 0.0043,
}
```

### Post Features (40+ features)
```python
post_features = {
    # Content
    'post_type': 'photo',  # photo, video, link, text
    'post_length': 250,  # characters
    'has_link': True,
    'num_hashtags': 3,
    'content_embedding': [0.23, 0.11, ...],  # 128-d

    # Author
    'author_id': 123456,
    'author_follower_count': 5000,
    'author_verified': False,

    # Engagement
    'num_likes_1h': 45,
    'num_comments_1h': 12,
    'num_shares_1h': 3,
    'engagement_rate': 0.023,  # (likes+comments+shares)/impressions

    # Recency
    'minutes_since_posted': 42,
}
```

### Interaction Features (Cross Features)
```python
interaction_features = {
    # User-Author affinity
    'user_author_past_interactions': 12,
    'user_author_affinity_score': 0.73,

    # User-Post similarity
    'embedding_similarity': 0.65,  # cosine(user_emb, post_emb)
    'interest_match_score': 0.81,

    # Context
    'hour_of_day': 19,
    'day_of_week': 5,  # Friday
    'device_type': 'mobile',
    'is_weekend': True,
}
```

---

## 6. Ranking Model

### Architecture: Multi-Task Deep Neural Network

```python
import torch.nn as nn

class FeedRankingModel(nn.Module):
    def __init__(self, num_user_features=50, num_post_features=40,
                 num_interaction_features=20, embedding_dim=128):
        super().__init__()

        # Shared bottom (learns common representations)
        self.shared_bottom = nn.Sequential(
            nn.Linear(num_user_features + num_post_features + num_interaction_features, 512),
            nn.ReLU(),
            nn.BatchNorm1d(512),
            nn.Dropout(0.3),

            nn.Linear(512, 256),
            nn.ReLU(),
            nn.BatchNorm1d(256),
            nn.Dropout(0.3),

            nn.Linear(256, embedding_dim)
        )

        # Task-specific towers (Multi-Task Learning)
        self.click_tower = nn.Sequential(
            nn.Linear(embedding_dim, 64),
            nn.ReLU(),
            nn.Linear(64, 1),
            nn.Sigmoid()
        )

        self.like_tower = nn.Sequential(
            nn.Linear(embedding_dim, 64),
            nn.ReLU(),
            nn.Linear(64, 1),
            nn.Sigmoid()
        )

        self.comment_tower = nn.Sequential(
            nn.Linear(embedding_dim, 64),
            nn.ReLU(),
            nn.Linear(64, 1),
            nn.Sigmoid()
        )

        self.dwell_time_tower = nn.Sequential(
            nn.Linear(embedding_dim, 64),
            nn.ReLU(),
            nn.Linear(64, 1)  # Regression (seconds)
        )

    def forward(self, user_features, post_features, interaction_features):
        # Concatenate all features
        x = torch.cat([user_features, post_features, interaction_features], dim=1)

        # Shared representation
        shared_repr = self.shared_bottom(x)

        # Multi-task predictions
        p_click = self.click_tower(shared_repr)
        p_like = self.like_tower(shared_repr)
        p_comment = self.comment_tower(shared_repr)
        dwell_time = self.dwell_time_tower(shared_repr)

        return {
            'p_click': p_click,
            'p_like': p_like,
            'p_comment': p_comment,
            'dwell_time': dwell_time
        }
```

### Final Ranking Score

Weighted combination of predictions:

```python
def compute_ranking_score(predictions):
    """
    Weighted combination with learned/manual weights

    Optimize for: engagement, time spent, long-term retention
    """
    score = (
        0.3 * predictions['p_click'] +
        0.3 * predictions['p_like'] +
        0.2 * predictions['p_comment'] +
        0.2 * (predictions['dwell_time'] / 60.0)  # Normalize to ~0-1 range
    )
    return score
```

**Optimization**: Can learn weights via multi-objective optimization

---

## 7. Training Pipeline

### Data Collection

**Positive samples**: User interacted with post (click, like, comment)
**Negative samples**: Post shown but not interacted

**Sampling strategy**:
```python
def sample_training_data(user_id, date):
    """
    Sample positives + hard negatives for training

    Hard negatives: Posts shown but not interacted (more informative)
    """
    # Positives: All interactions
    positives = get_user_interactions(user_id, date)

    # Hard negatives: Shown but not clicked
    impressions = get_user_impressions(user_id, date)
    hard_negatives = impressions - positives

    # Sample ratio: 1 positive : 10 negatives
    sampled_negatives = random.sample(hard_negatives, k=len(positives) * 10)

    return positives + sampled_negatives
```

### Training Configuration

```python
# Hyperparameters
BATCH_SIZE = 2048
LEARNING_RATE = 0.001
EPOCHS = 10
OPTIMIZER = Adam
LOSS_FUNCTIONS = {
    'click': BinaryCrossEntropy,
    'like': BinaryCrossEntropy,
    'comment': BinaryCrossEntropy,
    'dwell_time': MSELoss
}

# Distributed training
NUM_GPUS = 8
STRATEGY = 'data_parallel'
```

### Offline Evaluation Metrics

Example values to show the format, not measured results:

```python
metrics = {
    'AUC': 0.78,           # Area under ROC curve
    'Precision@10': 0.42,  # Precision in top 10 results
    'NDCG@10': 0.65,       # Normalized discounted cumulative gain
    'MRR': 0.58,           # Mean reciprocal rank
}
```

---

## 8. Serving Infrastructure

### Prediction Service

```python
class FeedRankingService:
    def __init__(self):
        self.model = load_model('feed_ranking_v42.pt')
        self.feature_store = FeatureStore(redis_client)
        self.candidate_generator = CandidateGenerator()

    def rank_feed(self, user_id, num_posts=50):
        """
        End-to-end feed ranking

        Latency budget: 100ms
        - Candidate generation: 30ms
        - Feature lookup: 20ms
        - Model inference: 30ms
        - Re-ranking: 10ms
        - Buffer: 10ms
        """
        # 1. Candidate generation (30ms)
        candidates = self.candidate_generator.generate(user_id, top_k=1000)

        # 2. Batch feature lookup (20ms)
        user_features = self.feature_store.get_user_features(user_id)
        post_features_batch = self.feature_store.get_post_features_batch(
            [c.post_id for c in candidates]
        )

        # 3. Model inference (30ms)
        predictions = self.model.predict_batch(
            user_features=[user_features] * len(candidates),
            post_features=post_features_batch
        )

        # 4. Rank by score
        ranked_posts = sorted(
            zip(candidates, predictions),
            key=lambda x: x[1]['score'],
            reverse=True
        )

        # 5. Re-ranking for diversity (10ms)
        final_posts = self.diversify(ranked_posts[:100], top_k=num_posts)

        return final_posts
```

### Caching Strategy

**Multi-level caching**:

```python
# L1: In-memory cache (TTL: 5 min)
@cache(ttl=300)
def get_user_features(user_id):
    return feature_store.get(f"user:{user_id}")

# L2: Redis cache (TTL: 1 hour)
@redis_cache(ttl=3600)
def get_candidate_posts(user_id):
    return candidate_generator.generate(user_id)

# L3: CDN caching for popular posts
@cdn_cache(ttl=600)
def get_post_metadata(post_id):
    return db.query_post(post_id)
```

### Latency Optimization

1. **Batch inference**: Process 100 candidates in single forward pass
2. **Feature pre-computation**: Cache frequently accessed features
3. **Model quantization**: INT8 inference (2× faster, minimal quality loss)
4. **Parallel fetching**: Concurrent feature lookups
5. **Circuit breaker**: Fallback to simpler model on timeout

---

## 9. Re-Ranking for Diversity

**Problem**: Top-K results might all be similar (filter bubble)

**Solution**: Maximal Marginal Relevance (MMR)

```python
def diversify(ranked_posts, top_k=50, lambda_param=0.7):
    """
    MMR: Balance relevance and diversity

    score = λ * relevance - (1-λ) * max_similarity_to_selected

    λ=1: Pure relevance (no diversity)
    λ=0: Pure diversity (no relevance)
    λ=0.7: Balanced (recommended)
    """
    selected = []
    remaining = ranked_posts.copy()

    while len(selected) < top_k and remaining:
        # Compute MMR score for each remaining post
        mmr_scores = []
        for post, pred in remaining:
            relevance = pred['score']

            # Similarity to already selected posts
            if selected:
                max_sim = max(
                    compute_similarity(post, s_post)
                    for s_post, _ in selected
                )
            else:
                max_sim = 0

            mmr_score = lambda_param * relevance - (1 - lambda_param) * max_sim
            mmr_scores.append((post, pred, mmr_score))

        # Select post with highest MMR score
        best = max(mmr_scores, key=lambda x: x[2])
        selected.append((best[0], best[1]))
        remaining.remove((best[0], best[1]))

    return selected
```

---

## 10. Monitoring & Debugging

### Key Metrics Dashboard

Example values to show the format, not measured results.

**Online Metrics** (Real-time):
```python
metrics = {
    # Engagement
    'ctr': 0.045,                  # Click-through rate
    'like_rate': 0.023,            # Likes per impression
    'comment_rate': 0.008,         # Comments per impression
    'avg_dwell_time': 45.2,        # Seconds per post

    # User experience
    'session_duration': 1250.0,    # Seconds
    'posts_viewed_per_session': 28,
    'bounce_rate': 0.12,           # Left after one post

    # System health
    'p50_latency': 45,             # ms
    'p99_latency': 95,             # ms
    'error_rate': 0.0002,          # 0.02%
    'cache_hit_rate': 0.87,
}
```

### Alerting Rules

```yaml
alerts:
  - name: high_latency
    condition: p99_latency > 150ms
    severity: critical
    notify: #ml-platform-oncall

  - name: engagement_drop
    condition: ctr < 0.040  # 10% drop
    severity: high
    notify: #feed-ranking-team

  - name: model_drift
    condition: prediction_distribution_shift > 0.2
    severity: medium
    notify: #ml-models
```

### Debugging Tools

**1. Post Inspector**:
```python
def inspect_post_ranking(user_id, post_id):
    """
    Debug why a post was ranked at position X

    Returns: Feature values, model scores, ranking factors
    """
    features = extract_features(user_id, post_id)
    predictions = model.predict(features)
    ranking_score = compute_ranking_score(predictions)

    return {
        'features': features,
        'predictions': predictions,
        'final_score': ranking_score,
        'position': get_position_in_feed(user_id, post_id)
    }
```

**2. A/B Test Analysis**:
```python
def analyze_ab_test(test_id):
    """Statistical analysis of A/B test results"""
    control = get_metrics(test_id, variant='control')
    treatment = get_metrics(test_id, variant='treatment')

    # T-test for significance
    p_value = ttest_ind(control['ctr'], treatment['ctr']).pvalue

    return {
        'control_ctr': control['ctr'],
        'treatment_ctr': treatment['ctr'],
        'lift': (treatment['ctr'] - control['ctr']) / control['ctr'],
        'p_value': p_value,
        'significant': p_value < 0.05
    }
```

---

## 11. A/B Testing Framework

### Experiment Design

```python
class ABTest:
    def __init__(self, name, variants, allocation, duration_days):
        self.name = name
        self.variants = variants
        self.allocation = allocation  # {'control': 0.5, 'treatment': 0.5}
        self.duration_days = duration_days

    def assign_variant(self, user_id):
        """Consistent hashing for user assignment"""
        hash_val = hash(f"{self.name}:{user_id}") % 100
        cumulative = 0
        for variant, pct in self.allocation.items():
            cumulative += pct * 100
            if hash_val < cumulative:
                return variant
        return 'control'
```

### Example Experiment

**Hypothesis**: Adding comment predictions to ranking score will increase engagement

```python
experiment = ABTest(
    name="add_comment_prediction_v1",
    variants=['control', 'treatment'],
    allocation={'control': 0.5, 'treatment': 0.5},
    duration_days=14
)

# Control: Existing ranking (no comment prediction)
# Treatment: Include comment prediction in score
```

**Success Criteria**:
- Primary: CTR lift > 1% AND statistically significant (p < 0.05)
- Secondary: Session duration increase, comment rate increase
- Guardrails: Bounce rate does not increase, latency < 100ms P99

---

## 12. Trade-offs & Alternatives

### Design Decisions

**1. Two-stage retrieval vs End-to-end ranking**
- ✅ **Chosen**: Two-stage (candidate generation → ranking)
- **Why**: Computationally infeasible to rank 10B posts
- **Trade-off**: Might miss great posts not in candidates
- **Mitigation**: Diverse retrieval sources, periodic refresh

**2. Multi-task learning vs Separate models**
- ✅ **Chosen**: Multi-task (shared bottom, task-specific towers)
- **Why**: Shared representations, data efficiency
- **Trade-off**: Single model failure affects all tasks
- **Mitigation**: Gradual rollout, circuit breakers

**3. Real-time vs Batch features**
- ✅ **Chosen**: Hybrid (batch + streaming + online)
- **Why**: Balance freshness and cost
- **Trade-off**: Complexity in data pipeline
- **Mitigation**: Clear ownership, monitoring

### Considered Alternatives

**Collaborative Filtering (Matrix Factorization)**:
- ❌ Doesn't scale to 100M users × 10B posts
- ❌ Cold start problem for new users/posts
- ✅ Simple baseline for early iterations

**Contextual Bandits**:
- ✅ Handles exploration/exploitation naturally
- ❌ Complex to implement at scale
- 🔄 Future consideration for exploration

**Graph Neural Networks (GNN)**:
- ✅ Leverages social graph structure
- ❌ Expensive inference (message passing)
- 🔄 Possible for candidate generation

---

## 13. Future Improvements

### Short-term (3-6 months)
1. **Online learning**: Update model with streaming data (< 1 hour lag)
2. **Improved embeddings**: Train post embeddings with contrastive learning
3. **Better diversity**: Implement clustering-based diversity
4. **Explainability**: Show users why posts were recommended

### Long-term (6-12 months)
1. **Contextual bandits**: Adaptive exploration/exploitation
2. **Sequence modeling**: Model user session as sequence (Transformers)
3. **Multi-modal**: Incorporate images, videos in ranking
4. **Long-term value**: Optimize for user retention, not just engagement

---

## 14. References

- [Deep Neural Networks for YouTube Recommendations](https://research.google/pubs/pub45530/)
- [Wide & Deep Learning for Recommender Systems](https://arxiv.org/abs/1606.07792)
- [Recommending What Video to Watch Next (YouTube)](https://daiwk.github.io/assets/youtube-multitask.pdf)

---

*This design document is part of my [ML System Design repository](https://github.com/DJ92/ml-system-design). For implementation-focused projects, see my [AI Research Portfolio](https://github.com/DJ92/ai-research-portfolio).*
