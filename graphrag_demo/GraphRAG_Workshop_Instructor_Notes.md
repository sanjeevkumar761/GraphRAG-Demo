# GraphRAG Workshop - Instructor Notes & Presentation Flow

## Pre-Workshop Setup (Send 1 week before)

### Email to Participants

**Subject:** GraphRAG Workshop - Setup Instructions

Hi team,

Please complete the following setup before our 2-hour GraphRAG workshop:

**Required:**
1. Install Python 3.10 or higher: https://www.python.org/downloads/
2. Install VS Code: https://code.visualstudio.com/
3. Confirm you have access to Azure OpenAI (we'll use GPT-4 and embeddings)
4. Install Git: https://git-scm.com/downloads

**Optional but helpful:**
- Familiarity with RAG (Retrieval Augmented Generation) concepts
- Basic understanding of graph theory
- Experience with pandas for data analysis

**Bring to the session:**
- 5-10 documents from your domain (PDFs, Word docs, or text files)
- Questions about your potential GraphRAG use cases

See you at the workshop!

---

## Presentation Flow

### Opening (5 min) - Build Context

**Hook with a problem:**
"How many of you have tried to answer a question like 'What are the main themes across these 100 research papers?' or 'How do these concepts relate across all our documentation?'"

**Traditional RAG limitations:**
- Show example: Ask traditional RAG "What are the overall themes?" 
- Result: Gets random chunks, no synthesis
- Point: RAG is great for "find this specific thing" but terrible at "tell me about everything"

**GraphRAG solution preview:**
- "What if we could map ALL the concepts, relationships, and themes first?"
- "Then answer both specific AND holistic questions?"
- "That's GraphRAG."

### Part 1: Foundation (25 min)

#### Slide 1: The RAG Evolution (5 min)

**Traditional RAG:**
```
Query → Embedding → Vector Search → Top K Chunks → LLM → Answer
```

**Problems with this approach:**
- ❌ Each chunk is isolated
- ❌ Can't connect information across documents
- ❌ Misses implicit relationships
- ❌ "Big picture" questions fail

**Demo this live:**
```python
# Show traditional RAG query: "What are the main fraud types?"
# Result: Gets 3-5 chunks, each mentioning one type
# Problem: No synthesis, no relationships, no priorities
```

**GraphRAG Approach:**
```
Documents → Extract Entities & Relationships → Build Graph → 
Detect Communities → Summarize Communities → Query
```

**Key insight:**
"We do the hard work ONCE during indexing, then queries are fast and comprehensive"

#### Slide 2: Architecture Deep Dive (10 min)

**Walk through the pipeline with visual:**

```
1. CHUNKING
   "Audit procedures include..." → text_units
   
2. ENTITY EXTRACTION
   "Audit procedures" → ENTITY
   "Internal controls" → ENTITY
   "procedure TESTS controls" → RELATIONSHIP
   
3. GRAPH BUILDING
   [Entity1] --relationship--> [Entity2]
   
4. COMMUNITY DETECTION
   Leiden algorithm groups related entities
   Community 1: Audit concepts
   Community 2: Fraud concepts
   Community 3: Compliance concepts
   
5. COMMUNITY SUMMARIZATION
   LLM writes summary of each community
   
6. EMBEDDINGS
   Everything gets embedded for search
```

**Live demo of output files:**
```python
# Show entities.parquet
print(entities[['name', 'type', 'description']].head())

# Show relationships.parquet  
print(relationships[['source', 'target', 'description']].head())

# Show communities.parquet
print(communities.groupby('community').size())

# Show community_reports.parquet
print(reports[['title', 'summary']].iloc[0])
```

**Discussion point:**
"Notice how the LLM has already done the synthesis work? This is why global search is so powerful."

#### Slide 3: Use Cases - When to Use GraphRAG (10 min)

**Framework for decision:**

| Question Type | Traditional RAG | GraphRAG |
|--------------|----------------|----------|
| "What is X?" | ✅ Excellent | ✅ Good |
| "Find all mentions of X" | ✅ Excellent | ⚠️ Overkill |
| "What are the main themes?" | ❌ Poor | ✅ Excellent |
| "How does X relate to Y?" | ⚠️ Hit or miss | ✅ Excellent |
| "Summarize everything about X" | ❌ Poor | ✅ Excellent |

**Real-world examples from different domains:**

**Finance/Audit:**
- ✅ "What are red flags for AP fraud across all audit guidelines?"
- ✅ "How do different fraud types relate to each other?"
- ✅ "What patterns emerge in financial crime?"

**Legal:**
- ✅ "How has contract law evolved in our case history?"
- ✅ "What precedents relate to privacy issues?"
- ✅ "Identify all parties involved in cases with X characteristic"

**Healthcare:**
- ✅ "What treatment combinations are mentioned for condition X?"
- ✅ "How do different symptoms cluster together?"
- ✅ "What are contraindications across all medications?"

**Research:**
- ✅ "What are emerging themes in AI papers?"
- ✅ "Who are the key researchers in this field?"
- ✅ "How have methodologies evolved?"

**Group exercise (5 min):**
"Turn to your neighbor and discuss: What's one question in YOUR domain that traditional RAG struggles with?"
- Take 2-3 examples from the room
- Show how GraphRAG would handle it

### Part 2: Hands-On Setup (30 min)

#### Live Coding - Follow Along (30 min)

**Setup checklist on screen:**
```
[ ] Python 3.10+ installed
[ ] Virtual environment created
[ ] GraphRAG installed
[ ] Project initialized
[ ] Azure OpenAI configured
[ ] Sample data added
```

**Step-by-step with pauses:**

```bash
# PAUSE: "Everyone open VS Code, create a folder called 'graphrag_workshop'"

# Step 1: Virtual environment (2 min)
python -m venv .venv
.venv\Scripts\activate  # Show Mac equivalent too

# PAUSE: "Wait for everyone to see (.venv) in their terminal"

# Step 2: Install GraphRAG (3 min)
pip install graphrag
graphrag --version

# PAUSE: "Shout out your version number"

# Step 3: Initialize project (3 min)
graphrag init --root .

# PAUSE: "You should see: .env, settings.yaml, prompts/, input/"
# Walk around to help

# Step 4: Configure Azure OpenAI (10 min)
# PROJECT ON SCREEN - show your .env file
```

**Critical teaching moment - settings.yaml:**

Show side-by-side comparison:

```yaml
# POC/DEMO Settings (Fast)
chunks:
  size: 600
  overlap: 50
extract_graph:
  max_gleanings: 1
cluster_graph:
  max_cluster_size: 10
embed_graph:
  enabled: false

# PRODUCTION Settings (Quality)
chunks:
  size: 1200
  overlap: 100
extract_graph:
  max_gleanings: 10
cluster_graph:
  max_cluster_size: 5
embed_graph:
  enabled: true
```

**Explain tradeoffs:**
- "max_gleanings: LLM refinement passes. 1=fast, 10=thorough"
- "chunk size: Smaller=more chunks=slower. Larger=fewer chunks=faster"
- "cluster_size: Larger clusters=fewer summaries=faster"

```bash
# Step 5: Add data (5 min)
# PAUSE: "Copy 3-5 text files into the input/ folder"
# Provide sample files on shared drive or GitHub

# Quick verification
ls input/
# Should see: file1.txt, file2.txt, etc.
```

**Common troubleshooting during setup:**
- Python not found → Check PATH
- Permission denied → Run as admin or use `--user` flag
- Module not found → Did you activate venv?
- Azure auth fails → Check .env file formatting (no spaces around =)

### Part 3: Query Patterns (40 min)

#### Run Indexing Together (10 min)

```bash
# Start indexing
graphrag index --root . -m fast --verbose

# WHILE IT'S RUNNING, explain what's happening:
```

**Narrate the log output:**
```
✓ "Loading input documents" - Reading your text files
✓ "Creating text units" - Chunking into 600-token pieces
✓ "Extract graph NLP" - Finding entities with spaCy (this is the slow part)
✓ "Prune graph" - Removing low-quality entities
✓ "Create communities" - Leiden clustering
✓ "Create community reports" - LLM summarization (watch the API calls!)
✓ "Generate embeddings" - Embedding everything
✓ Done!
```

**Time management tip:**
If indexing takes >10 min, have pre-indexed output ready and switch to that.

#### Understanding Output (5 min)

**Live exploration:**

```python
import pandas as pd

# PROJECT ON SCREEN
entities = pd.read_parquet("output/entities.parquet")

# Ask class: "How many entities do you think we found?"
print(f"Total entities: {len(entities)}")

# Show entities
print(entities[['name', 'type', 'description']].head(10))

# "Notice the types: organization, person, geo, event"
# "These are configurable - you can add your own!"

# Show community structure
communities = pd.read_parquet("output/communities.parquet")
print(communities['community'].value_counts())

# "See how entities are grouped? This is the foundation of global search"

# Read one community report
reports = pd.read_parquet("output/community_reports.parquet")
print("\nCommunity Report Example:")
print(reports.iloc[0]['title'])
print(reports.iloc[0]['summary'])

# "The LLM wrote this summary. This is what global search uses!"
```

#### Global Search Demo (15 min)

**Set up the scenario:**
"We have audit documents. Let's ask questions a traditional RAG would struggle with."

```python
import graphrag.api as api
from graphrag.config.load_config import load_config
from pathlib import Path

# Load config
config = load_config(Path("."))

# Load index
entities = pd.read_parquet("output/entities.parquet")
communities = pd.read_parquet("output/communities.parquet")
community_reports = pd.read_parquet("output/community_reports.parquet")
```

**Query 1: Holistic question**

```python
# PROJECT THIS
query = "What are things I should think about when conducting an accounts payable audit?"

response, context = await api.global_search(
    config=config,
    entities=entities,
    communities=communities,
    community_reports=community_reports,
    community_level=2,
    response_type="Multiple Paragraphs",
    query=query
)

print(response)
```

**Teaching moment:**
"Notice how it's synthesizing across multiple documents? It's not just retrieving chunks - it's reasoning over the community summaries."

**Show the context:**
```python
print("\nContext used:")
print(context['reports'])  # Show which community reports were used
```

**Query 2: Pattern identification**

```python
query = "What are the main types of fraud mentioned and how do they relate?"

response, context = await api.global_search(
    config=config,
    entities=entities,
    communities=communities,
    community_reports=community_reports,
    community_level=2,
    query=query
)

print(response)
```

**Discussion:**
"Could traditional RAG do this? It would need to find chunks mentioning fraud types, then find chunks mentioning relationships, then synthesize. GraphRAG has already mapped these relationships!"

#### Local Search Demo (10 min)

```python
# Load additional data for local search
text_units = pd.read_parquet("output/text_units.parquet")
relationships = pd.read_parquet("output/relationships.parquet")

query = "What specific procedures are mentioned for testing internal controls?"

response, context = await api.local_search(
    config=config,
    entities=entities,
    text_units=text_units,
    relationships=relationships,
    community_reports=community_reports,
    query=query
)

print(response)
```

**Compare with global search:**
- "Local search: More detail, specific to entities in the query"
- "Global search: Broader themes, synthesis across communities"

**Interactive exercise:**
"What's a question YOU want to ask? Type it in chat and I'll run it live."
- Take 2-3 questions from audience
- Run them and discuss results

### Part 4: Production Considerations (20 min)

#### Performance Optimization (8 min)

**Show timing comparison:**

```
Configuration A (Fast POC):
- chunk_size: 600
- max_gleanings: 1  
- max_cluster_size: 10
- embed_graph: false
Time: 10 minutes
Cost: $2

Configuration B (Production):
- chunk_size: 1200
- max_gleanings: 10
- max_cluster_size: 5
- embed_graph: true
Time: 45 minutes
Cost: $15
```

**When to use each:**
- POC/Demo: Config A
- Final production: Config B
- Incremental updates: Consider hybrid

**Memory optimization:**
```yaml
# If running out of memory
chunks:
  size: 1200  # Larger chunks = fewer chunks = less memory
  
embed_graph:
  enabled: false  # Skip graph embeddings
```

#### Cost Management (7 min)

**Show cost breakdown:**

| Cost Component | % of Total | How to Reduce |
|----------------|-----------|---------------|
| Entity extraction (LLM) | 40% | Use -m fast (NLP) |
| Community summaries (LLM) | 35% | Reduce max_length |
| Embeddings | 20% | Use smaller model |
| Graph computation | 5% | N/A |

**Cost reduction strategies:**

```yaml
# Strategy 1: Cheaper embedding model
default_embedding_model:
  model: text-embedding-3-small  # Instead of ada-002 or large

# Strategy 2: Shorter summaries
community_reports:
  max_length: 1000  # Instead of 2000

# Strategy 3: Reduce extraction passes
extract_graph:
  max_gleanings: 1  # Instead of 10
```

**Calculator for audience:**
"If you have 100 documents averaging 10 pages each:
- ~1000 text chunks
- ~500 entities
- ~50 communities
- Estimated cost: $15-30 for indexing
- Query cost: $0.20-0.50 each"

#### Troubleshooting (5 min)

**Most common issues we've seen:**

**1. KeyError: 'load_input_documents'**
```bash
# Don't use Python API in GraphRAG 2.7.0
# index_result = await api.build_index(config)  # ❌ Broken

# Use CLI instead
graphrag index --root . --verbose  # ✅ Works
```

**2. No progress output**
```bash
# Always use --verbose
graphrag index --root . --verbose
```

**3. Rate limiting**
```yaml
# In settings.yaml
models:
  default_chat_model:
    concurrent_requests: 10  # Lower from 25
    requests_per_minute: 50  # Add limit
```

**4. Tiktoken errors**
```yaml
# Add encoding model
models:
  default_chat_model:
    encoding_model: cl100k_base
```

**5. Out of memory**
- Increase chunk size
- Disable embed_graph
- Process in batches

---

## Q&A Session (Remaining time)

**Prepare answers for:**

1. **"How does this compare to Microsoft Semantic Kernel?"**
   - SK is an SDK for building AI apps
   - GraphRAG is a specific technique for RAG
   - You can use GraphRAG WITH Semantic Kernel

2. **"Can we use open-source LLMs?"**
   - Yes! GraphRAG supports any LiteLLM-compatible model
   - OpenAI, Anthropic, local models via Ollama

3. **"How do we update the index when data changes?"**
   - Currently: Full reindex
   - Future: Incremental updates coming in GraphRAG v3

4. **"Can we visualize the graph?"**
   - Yes! GraphML export available
   - Use tools like Gephi, Neo4j, or Graphistry

5. **"What about multi-language support?"**
   - LLM mode: Works with any language GPT supports
   - NLP mode: Need appropriate spaCy model

---

## Closing (5 min)

**Key takeaways:**
1. GraphRAG transforms documents into queryable knowledge graphs
2. Best for holistic questions and pattern discovery
3. Two modes: Fast (NLP) and Standard (LLM)
4. Global search for themes, Local search for details
5. Performance tuning is essential for production

**Next steps:**
1. Try GraphRAG with your own documents
2. Join the GitHub discussions
3. Share your use cases with the team
4. Schedule 1:1 if you need help with your implementation

**Resources:**
- Workshop materials: [share link]
- Official docs: https://microsoft.github.io/graphrag/
- GitHub: https://github.com/microsoft/graphrag
- My contact: [your email]

**Thank you! Questions?**

