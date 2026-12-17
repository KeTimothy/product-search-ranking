# Product Search Ranking

A product search ranking system built on the Home Depot Product Search Relevance dataset. The project explores lexical and dense retrieval, hybrid search, and Learning-to-Rank to improve product search relevance.

## Overview

Given a search query, the system retrieves and ranks relevant products from a catalog of over 86,000 items.

The project compares several retrieval and ranking approaches:

- **BM25** — lexical retrieval
- **Dense Retrieval** — semantic search using Sentence-Transformers
- **Hybrid Retrieval** — combines lexical and dense rankings using Reciprocal Rank Fusion (RRF)
- **LambdaMART** — Learning-to-Rank model enhanced with query–product relevance features

## Pipeline

The following diagram illustrates the retrieval approaches and the Learning-to-Rank workflow.

```mermaid
flowchart TD
    A["Search Query"] --> B["Product Catalog"]

    B --> C["BM25 Retrieval"]
    B --> D["Dense Retrieval"]

    C --> E["BM25 Ranking"]
    D --> F["Dense Ranking"]

    E --> G["RRF"]
    F --> G

    E --> H["LambdaMART"]
    F --> H

    I["Token Overlap"] --> H
    J["BM25 × Dense Score"] --> H
    K["All Query Terms in Title"] --> H

    G --> L["Hybrid Ranking"]
    H --> M["Feature-Enhanced Ranking"]

    E --> N["Compare Ranking Performance"]
    F --> N
    L --> N
    H --> N
    M --> N

    N --> O["NDCG@3 / NDCG@5"]
```

## Dataset

The dataset comes from the [Home Depot Product Search Relevance Kaggle competition](https://www.kaggle.com/competitions/home-depot-product-search-relevance/data).

It includes:

- Over 86,000 products, with titles, descriptions, and attributes
- Over 11,000 unique search queries
- Query–product relevance labels rated by human annotators, ranging from 1 (least relevant) to 3 (most relevant)

## Retrieval Methods

### BM25

Used as the lexical retrieval baseline, BM25 scores products based on query-term matches across product titles, descriptions, and attributes.

### Dense Retrieval

Sentence-Transformers encode queries and product information into vector representations. Products are retrieved based on cosine similarity between their embeddings, allowing the system to capture semantic relevance beyond exact keyword matches.

### Hybrid Retrieval

Combines BM25 and dense retrieval rankings using Reciprocal Rank Fusion (RRF), bringing together lexical matching and semantic similarity into a single ranked list.

## Learning-to-Rank

LambdaMART is trained using BM25 and dense retrieval scores to improve the ordering of candidate products.

Three additional query–product features are introduced:

- **Token overlap** — measures the proportion of query terms appearing in the product title
- **BM25–Dense interaction** — captures the interaction between lexical and semantic retrieval scores
- **Title term coverage** — indicates whether all query terms appear in the product title

These features provide additional relevance signals to help the model distinguish between candidate products.

## Results

Ranking performance is evaluated using NDCG@3 and NDCG@5.

| Method | NDCG@3 | NDCG@5 |
|---|---:|---:|
| BM25 | 0.882096 | 0.910985 |
| Dense Retrieval | 0.881252 | 0.910517 |
| RRF | 0.881259 | 0.910541 |
| LambdaMART | 0.880931 | 0.908926 |
| **LambdaMART + Features** | **0.896605** | **0.920452** |

The feature-enhanced LambdaMART model achieved the best ranking performance, improving over the BM25 baseline:

- **NDCG@3:** 0.882096 → 0.896605 (+1.65%)
- **NDCG@5:** 0.910985 → 0.920452 (+1.04%)

The results demonstrate that combining retrieval scores with additional query–product relevance features can improve the final ranking of search results.