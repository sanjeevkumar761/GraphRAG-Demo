# GraphRAG Workshop for Data Scientists & Developers
## 2-Hour Hands-On Session

---

## Workshop Overview

**Duration:** 2 hours  
**Audience:** Data Scientists and Developers  
**Prerequisites:** Python experience, basic understanding of LLMs and RAG concepts  
**Tools Needed:** VS Code, Python 3.10+, Azure OpenAI access

---

## Session Structure

### Part 1: Foundation (30 minutes)
- What is GraphRAG and why it matters
- GraphRAG vs Traditional RAG
- Architecture overview
- Use cases and when to use GraphRAG

### Part 2: Hands-On Setup (30 minutes)
- Environment setup
- Configuration walkthrough
- Running your first indexing
- Understanding the output

### Part 3: Query Patterns (40 minutes)
- Global Search (big picture questions)
- Local Search (specific details)
- Query optimization techniques
- Live demo with audit use case

### Part 4: Production Considerations (20 minutes)
- Performance optimization
- Cost management
- Troubleshooting common issues
- Q&A

---

## Part 1: Foundation (30 min)

### What is GraphRAG?

**Traditional RAG Problems:**
- ❌ Struggles with "big picture" questions
- ❌ Can't connect information across documents
- ❌ Misses implicit relationships
- ❌ Limited to chunk-level similarity

**GraphRAG Solution:**
- ✅ Extracts entities and relationships from documents
- ✅ Builds a knowledge graph
- ✅ Creates hierarchical community summaries
- ✅ Answers both specific AND holistic questions

### Architecture Diagram

```
Input Documents
      ↓
  Chunking (text_units)
      ↓
  Entity Extraction (NLP or LLM)
      ↓
  Knowledge Graph Building
      ↓
  Community Detection (Leiden algorithm)
      ↓
  Community Summarization (LLM)
      ↓
  Embeddings Generation
      ↓
  Query Interface (Global/Local Search)
```

### Key Components

1. **Text Units**: Chunked documents (configurable size)
2. **Entities**: Organizations, people, locations, events
3. **Relationships**: Connections between entities
4. **Communities**: Clusters of related entities
5. **Community Reports**: LLM-generated summaries of each community

### When to Use GraphRAG

**Good Fit:**
✅ Research assistance across large document collections  
✅ Knowledge discovery and pattern identification  
✅ Understanding relationships and themes  
✅ Questions requiring synthesis across multiple sources  
✅ Domain exploration (legal, medical, financial, research)

**Not Ideal:**
❌ Simple document retrieval  
❌ Exact quote finding  
❌ Real-time data requirements  
❌ Very small document sets (<5 documents)  
❌ Highly structured data (use databases instead)

### Real-World Use Cases

| Industry | Use Case | Query Example |
|----------|----------|---------------|
| **Finance** | Audit research | "What are red flags in AP fraud?" |
| **Legal** | Case law analysis | "How have privacy laws evolved?" |
| **Healthcare** | Medical research | "What treatments exist for condition X?" |
| **Research** | Literature review | "What are emerging trends in AI?" |
| **Enterprise** | Knowledge management | "What projects involve customer X?" |

---

## Part 2: Hands-On Setup (30 min)

### Prerequisites Check (5 min)

```bash
# Check Python version (need 3.10+)
python --version

# Check if Azure OpenAI access works
# Show them how to get endpoint and API key from Azure portal
```

### Step 1: Install GraphRAG (5 min)

```bash
# Create virtual environment
python -m venv .venv
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # Mac/Linux

# Install GraphRAG
pip install graphrag

# Verify installation
graphrag --version
```

### Step 2: Initialize Project (5 min)

```bash
# Create project directory
mkdir my_graphrag_project
cd my_graphrag_project

# Initialize GraphRAG
graphrag init --root .

# This creates:
# - .env (for API keys)
# - settings.yaml (configuration)
# - prompts/ (customizable prompts)
# - input/ (for your documents)
```

### Step 3: Configure Azure OpenAI (10 min)

**Edit `.env` file:**

```bash
GRAPHRAG_API_KEY=your_azure_openai_key
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_VERSION=2024-12-01-preview
AZURE_OPENAI_MODEL=gpt-4
AZURE_OPENAI_DEPLOYMENT=gpt-4
AZURE_OPENAI_MODEL_EMBEDDING=text-embedding-3-small
AZURE_OPENAI_DEPLOYMENT_EMBEDDING=text-embedding-3-small
```

**Key settings in `settings.yaml`:**

```yaml
models:
  default_chat_model:
    type: azure_openai_chat
    api_base: ${AZURE_OPENAI_ENDPOINT}
    model: ${AZURE_OPENAI_MODEL}
    deployment_name: ${AZURE_OPENAI_DEPLOYMENT}
    
chunks:
  size: 600              # Smaller = faster indexing
  overlap: 50            # Context overlap between chunks
  
extract_graph:
  max_gleanings: 1       # For POC, use 1 (faster)
  
cluster_graph:
  max_cluster_size: 10   # Larger = fewer communities
```

**Performance Tips:**
- **Fast POC**: `chunks.size: 600`, `max_gleanings: 1`, `max_cluster_size: 10`
- **Production**: `chunks.size: 1200`, `max_gleanings: 10`, `max_cluster_size: 5`

### Step 4: Add Sample Data (5 min)

```bash
# Copy your documents to input folder
cp /path/to/documents/*.txt input/

# For demo, use Wikipedia articles:
# - Financial_audit.txt
# - Fraud.txt
# - Money_laundering.txt
```

**Exercise:** Have participants download 3-5 articles related to their domain

---

## Part 3: Query Patterns (40 min)

### Running Indexing (10 min)

```bash
# Fast mode (NLP-based extraction - faster)
graphrag index --root . -m fast --verbose

# Standard mode (LLM-based extraction - better quality)
graphrag index --root . --verbose
```

**What's happening during indexing:**

1. ⏳ Loading documents
2. ⏳ Creating text chunks
3. ⏳ Extracting entities & relationships (slowest part)
4. ⏳ Building graph
5. ⏳ Detecting communities
6. ⏳ Generating community summaries (LLM calls)
7. ⏳ Creating embeddings
8. ✅ Done!

**Time estimates:**
- 10 documents, fast mode: 5-10 minutes
- 10 documents, standard mode: 20-40 minutes
- 100 documents, standard mode: 2-4 hours

### Understanding Output (5 min)

**Generated files in `output/`:**

```
entities.parquet           # Extracted entities with descriptions
relationships.parquet      # Entity connections with weights
text_units.parquet         # Chunked text with metadata
communities.parquet        # Community assignments
community_reports.parquet  # LLM-generated summaries
documents.parquet          # Original document metadata
```

**Quick inspection:**

```python
import pandas as pd

# Load entities
entities = pd.read_parquet("output/entities.parquet")
print(f"Total entities: {len(entities)}")
print(entities.head())

# Load communities
communities = pd.read_parquet("output/communities.parquet")
print(f"Total communities: {communities['community'].nunique()}")

# Load community reports
reports = pd.read_parquet("output/community_reports.parquet")
print(reports[['title', 'summary']].head())
```

### Global Search (15 min)

**Best for:** Holistic questions, themes, patterns, big picture

```python
import graphrag.api as api
from graphrag.config.load_config import load_config
from pathlib import Path
import pandas as pd

# Load configuration
config = load_config(Path("."))

# Load index
entities = pd.read_parquet("output/entities.parquet")
communities = pd.read_parquet("output/communities.parquet")
community_reports = pd.read_parquet("output/community_reports.parquet")

# Global search
response, context = await api.global_search(
    config=config,
    entities=entities,
    communities=communities,
    community_reports=community_reports,
    community_level=2,  # 0=most detailed, higher=more general
    query="What are the main themes in fraud detection?"
)

print(response)
```

**Example queries for Global Search:**
- "What are the main themes in this dataset?"
- "How do different concepts relate to each other?"
- "What are the emerging trends?"
- "Summarize the key findings across all documents"

**Live Demo Exercise:**
- Query: "What are things I should think about when conducting an accounts payable audit?"
- Show how it synthesizes across multiple documents
- Highlight how it identifies patterns humans might miss

### Local Search (10 min)

**Best for:** Specific details, targeted questions, entity-focused queries

```python
# Local search
response, context = await api.local_search(
    config=config,
    entities=entities,
    text_units=pd.read_parquet("output/text_units.parquet"),
    relationships=pd.read_parquet("output/relationships.parquet"),
    community_reports=community_reports,
    query="What specific audit procedures are mentioned for accounts payable?"
)

print(response)
```

**Example queries for Local Search:**
- "What is mentioned about [specific entity]?"
- "What are the details of [specific process]?"
- "Who is involved in [specific activity]?"
- "What documents mention [specific concept]?"

### Query Optimization Tips

**1. Response Type Parameter:**
```python
# Global search supports different response types
response_type="Multiple Paragraphs"  # Default, detailed
response_type="Single Paragraph"     # Concise
response_type="List of 3-7 Points"   # Bullet points
```

**2. Community Level:**
```python
community_level=0  # Most detailed (leaf communities)
community_level=2  # Mid-level (balanced)
community_level=4  # High-level (overview)
```

**3. Dynamic Community Selection:**
```python
dynamic_community_selection=True  # Automatically select relevant communities
dynamic_community_selection=False # Use fixed community level
```

---

## Part 4: Production Considerations (20 min)

### Performance Optimization

**1. Chunk Size Strategy**

| Use Case | Chunk Size | Reasoning |
|----------|-----------|-----------|
| Long documents | 1200+ tokens | Better context |
| Short snippets | 300-600 tokens | Avoid over-chunking |
| POC/Demo | 600 tokens | Faster processing |

**2. Extraction Mode**

```yaml
# Fast Mode (-m fast): NLP-based extraction
extract_graph_nlp:
  text_analyzer:
    extractor_type: regex_english
# Pros: 5-10x faster, no LLM costs
# Cons: Less accurate entity recognition

# Standard Mode: LLM-based extraction  
extract_graph:
  max_gleanings: 1  # Number of refinement passes
# Pros: Better quality, custom entity types
# Cons: Slower, more expensive
```

**3. Disable Optional Features for POC**

```yaml
embed_graph:
  enabled: false  # Skip graph embeddings (save 20-30% time)
  
umap:
  enabled: false  # Skip UMAP visualization
  
extract_claims:
  enabled: false  # Skip claim extraction
```

### Cost Management

**Estimated costs (Azure OpenAI, GPT-4):**

| Documents | Tokens | Indexing Cost | Query Cost |
|-----------|--------|---------------|------------|
| 10 docs | 50K | $1-2 | $0.10-0.30/query |
| 100 docs | 500K | $10-20 | $0.20-0.50/query |
| 1000 docs | 5M | $100-200 | $0.30-1.00/query |

**Cost optimization strategies:**

1. **Use cheaper models for embeddings:**
   ```yaml
   default_embedding_model:
     model: text-embedding-3-small  # vs text-embedding-3-large
   ```

2. **Reduce max_gleanings:**
   ```yaml
   extract_graph:
     max_gleanings: 1  # Instead of 10
   ```

3. **Use fast mode for POC:**
   ```bash
   graphrag index --root . -m fast
   ```

4. **Shorter community reports:**
   ```yaml
   community_reports:
     max_length: 1000  # Instead of 2000
   ```

### Troubleshooting Common Issues

**Issue 1: "KeyError: 'load_input_documents'"**
- **Cause:** GraphRAG 2.7.0 API bug
- **Solution:** Use CLI instead of Python API
  ```bash
  graphrag index --root . --verbose
  ```

**Issue 2: Indexing hangs with no output**
- **Cause:** Missing `--verbose` flag
- **Solution:** Always use `--verbose` to see progress
  ```bash
  graphrag index --root . --verbose
  ```

**Issue 3: "Tiktoken encoding error"**
- **Cause:** Missing encoding_model
- **Solution:** Add to settings.yaml
  ```yaml
  models:
    default_chat_model:
      encoding_model: cl100k_base
  ```

**Issue 4: Rate limit errors**
- **Cause:** Too many concurrent requests
- **Solution:** Reduce concurrency
  ```yaml
  models:
    default_chat_model:
      concurrent_requests: 10  # Instead of 25
      requests_per_minute: 50  # Lower limit
  ```

**Issue 5: Out of memory**
- **Cause:** Large dataset, too many embeddings
- **Solution:** 
  - Increase chunk size to reduce chunks
  - Disable graph embeddings
  - Process in batches

### Monitoring and Logging

```python
# Check logs
!Get-Content "logs/indexing-engine.log" -Tail 50

# Monitor in real-time (Windows PowerShell)
!Get-Content "logs/indexing-engine.log" -Tail 20 -Wait
```

### Production Deployment Checklist

- [ ] Use managed identity instead of API keys
- [ ] Store sensitive data in Azure Key Vault
- [ ] Enable logging and monitoring
- [ ] Set up automated index refresh pipeline
- [ ] Implement query result caching
- [ ] Configure appropriate rate limits
- [ ] Test with representative query load
- [ ] Document data refresh frequency
- [ ] Set up alerting for failures
- [ ] Plan for index versioning

---

## Hands-On Exercise

**Scenario:** Build an audit research assistant

**Step 1:** Download 5-7 Wikipedia articles about auditing, fraud, accounting

**Step 2:** Configure for fast POC mode

**Step 3:** Run indexing

**Step 4:** Try these queries:
1. Global: "What are the main types of financial fraud?"
2. Global: "What are common audit procedures across different audit types?"
3. Local: "What is mentioned about accounts payable fraud?"
4. Local: "What organizations are involved in fraud prevention?"

**Step 5:** Discuss results and patterns discovered

---

## Key Takeaways

✅ **GraphRAG excels at holistic questions** requiring synthesis across documents  
✅ **Two extraction modes:** Fast (NLP) for POC, Standard (LLM) for production  
✅ **Global Search** for themes/patterns, **Local Search** for specific details  
✅ **Performance tuning** is essential: chunk size, gleanings, cluster size  
✅ **CLI approach** is more stable than Python API in current version  
✅ **Cost management** through model selection and parameter tuning  

---

## Additional Resources

- **Official Docs:** https://microsoft.github.io/graphrag/
- **GitHub:** https://github.com/microsoft/graphrag
- **Config Reference:** https://microsoft.github.io/graphrag/config/yaml/
- **Prompt Customization:** https://microsoft.github.io/graphrag/prompts/overview/

---

## Q&A Session

Common questions to prepare for:

1. **"How does GraphRAG compare to traditional RAG?"**
   - Traditional RAG: Better for specific retrieval, faster, cheaper
   - GraphRAG: Better for synthesis, discovery, holistic understanding

2. **"When should we use which search type?"**
   - Global: "What are...", "How do...", "Summarize..."
   - Local: "What is [entity]...", "Who...", "Where..."

3. **"How often should we refresh the index?"**
   - Depends on data update frequency
   - Daily: News, social media
   - Weekly: Research papers, reports
   - Monthly: Knowledge bases, documentation

4. **"Can we customize entity types?"**
   - Yes! Edit `prompts/extract_graph.txt`
   - Add domain-specific entities (e.g., "transaction_type", "risk_factor")

5. **"How do we handle multi-language documents?"**
   - Use appropriate spaCy model for NLP mode
   - LLM mode handles multiple languages naturally

---

## Follow-Up Exercise (Homework)

Build a GraphRAG system for your own use case:

1. Collect 10-20 documents from your domain
2. Configure with optimal settings for your use case
3. Run indexing and document the time/cost
4. Create 5 test queries (3 global, 2 local)
5. Evaluate results and iterate on configuration

Share findings in team meeting next week!

