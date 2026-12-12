---
layout: post
title: "Exploring LLMs and RAG at the 2025 AI Winter School (Brown University)"
date: 2025-02-10
last_modified_at: 2026-12-11
description: "A question about xenon isotopes showed how the papers we indexed affected the answer from a language model."
og_image: "/assets/images/social/rag.jpg"
og_image_alt: "Brown AI Winter School, January 2025"
og_image_width: 1200
og_image_height: 630
categories:
  - AI and Machine Learning
tags:
  - Generative AI
  - Brown University
  - AI
  - LLM
  - RAG
  - Physics
related:
  - /2026/01/09/brown-physics-ai-winter-school-workshop/
  - /2016/08/18/calibrating-the-lux-dark-matter-experiment/
---

We asked a language model for the lowest energy at which LUX had measured the electron recoil response using `127Xe`. It answered with a measurement for `131mXe`. When we [checked the passages it had retrieved](#a-saved-corpus-coverage-example), we found a discussion of `131mXe` in a neutron calibration paper. The `127Xe` measurement was in a thesis we had yet to add to the index.

At the 2025 AI Winter School, hosted by the Center for the Fundamental Physics of the Universe at Brown University, I led a 2.5-hour hands-on workshop on using large language models with physics-specific source material.

Participants compared direct model answers with answers generated from retrieved passages. We used LUX calibration papers and Brown Particle Astrophysics theses, asking about the D-D neutron energy, the electric fields used in yield measurements, and the energy and origin of low-energy `127Xe` calibration events.

## Checking numerical answers
{: #the-scientific-problem }

For numerical answers, we checked the source passage, units, measurement conditions, and stated uncertainty. Page references made it possible to compare the answer with the original document.

## Retrieval Model

The RAG system in the notebooks used a standard dense-retrieval pipeline:

1. parse source documents from a Google Drive directory
2. split the extracted text into overlapping chunks
3. embed each chunk into a vector space
4. embed the user question into the same vector space
5. retrieve the top-ranked chunks by vector similarity
6. pass those chunks, plus the question, to the LLM

For example, a dense retriever can rank a question `q` against a document chunk `c_i` using cosine similarity:

```text
score(q, c_i) = cos(embed(q), embed(c_i))
```

## Two Implementations

We provided two Colab notebooks: one used a hosted API, and the other ran an open-weight model in the Colab runtime.

<div class="table-scroll" role="region" aria-label="Workshop model configurations" tabindex="0" markdown="1">

| Model | Execution | Retrieval |
| --- | --- | --- |
| `gpt-4o-mini` | OpenAI API | LlamaIndex document loading, chunking, embeddings, vector index, and query engine |
| `meta-llama/Meta-Llama-3.1-8B-Instruct` | Hugging Face model in a GPU-backed Colab runtime | LlamaIndex with `BAAI/bge-small-en-v1.5` embeddings |

</div>

## Indexing Parameters

The January 2025 [notebooks](#jupyter-notebooks) pinned `llama-index==0.12.3` and used the following settings:

```python
Settings.chunk_size = 1000
Settings.chunk_overlap = 100

query_engine = index.as_query_engine(similarity_top_k=5)
response = query_engine.query(question)
```

- **Chunk size:** Larger chunks preserve more surrounding text but use more of the prompt and make individual matches less specific.
- **Chunk overlap:** Overlap retains context when a definition or explanation crosses a chunk boundary.
- **Embedding model:** The embeddings determine which chunks are ranked near a question.
- **Top-k retrieval:** Increasing `similarity_top_k` includes more candidate passages, at the cost of a longer prompt and potentially more irrelevant text.

PDF extraction may separate a table from its caption or detach units from the associated values. Chunk boundaries can compound the problem by splitting a definition from the passage that uses it.

## Inspecting retrieved passages
{: #what-we-inspected }

The `response.metadata` and `response.source_nodes` fields identify the retrieved documents and passages:

```python
response.metadata
response.source_nodes
```

The retrieved passages help distinguish three sources of error:

<div class="table-scroll" role="region" aria-label="Sources of error" tabindex="0" markdown="1">

| Source of error | Description | Check |
| --- | --- | --- |
| Missing document | The relevant paper or thesis is absent from the index. | Loaded documents and index contents |
| Retrieval | The relevant text is indexed, but the returned passages do not contain the answer. | `source_nodes`, page metadata, chunk text, and ranking |
| Answer generation | A retrieved passage contains the answer, but the model changes a value, unit, or qualification. | The generated answer against the passage |

</div>

<div id="practical-standard" aria-hidden="true"></div>

## Incremental Indexing

The notebooks also added new documents to an existing index. The first corpus used LUX D-D calibration papers; the second pass inserted Brown Particle Astrophysics theses:

```python
new_documents = SimpleDirectoryReader(new_llama_index_data_path, recursive=True).load_data()
new_nodes = SimpleNodeParser().get_nodes_from_documents(new_documents)
index.insert_nodes(new_nodes)
```

### Adding the missing thesis
{: #a-saved-corpus-coverage-example }

The [hosted-API notebook](https://github.com/jverbus/jverbus.github.io/blob/05561bf052e4e3639ec245c9cdbeee61e02fb585/assets/files/2025_01_15_James_Verbus_Brown_AI_Winter_School_Open_AI.ipynb) includes answers to the same question before and after the theses were added:

> How low in energy was the ER response measured using 127Xe? Where did the 127Xe come from?

Before the theses were added, the retrieved D-D passages included a discussion of cosmogenic `131mXe`. The model answered about that isotope and did not identify the `127Xe` threshold.

After the theses were added, `response.source_nodes` included the relevant passages from the Huang thesis (pages 77–78 in the notebook metadata). The answer reported an energy deposition of **186 eV** and attributed the `127Xe` to cosmogenic activation while the xenon was above ground.

## Materials

<a class="figure-link" href="{{ '/assets/images/2025-ai-winter-school-banner.jpg' | relative_url }}" title="Open full-size figure"><img src="{{ '/assets/images/2025-ai-winter-school-banner.jpg' | relative_url }}" alt="2025 AI Winter School banner — Brown University Department of Physics, Center for the Fundamental Physics of the Universe, January 13–16, 2025" width="1024" height="768" loading="lazy" decoding="async"></a>

- <span id="workshop-recording" aria-hidden="true"></span>[Workshop Recording](https://www.youtube.com/watch?v=3Ra9vuHEh7U&list=PL21yWP3gTVmo7gfqS1y0GSeB5ypla8kvi&index=5)
- <span id="jupyter-notebooks" aria-hidden="true"></span>[OpenAI-based LLM Setup](https://github.com/jverbus/jverbus.github.io/blob/master/assets/files/2025_01_15_James_Verbus_Brown_AI_Winter_School_Open_AI.ipynb)
- [Llama-based LLM Setup](https://github.com/jverbus/jverbus.github.io/blob/master/assets/files/2025_01_15_James_Verbus_Brown_AI_Winter_School_LLaMa.ipynb) ([historical snapshot](https://github.com/jverbus/jverbus.github.io/blob/05561bf052e4e3639ec245c9cdbeee61e02fb585/assets/files/2025_01_15_James_Verbus_Brown_AI_Winter_School_LLaMa.ipynb))
- <span id="slides" aria-hidden="true"></span>[Slides (PDF)]({{ '/assets/files/2025-01-15%20-%20James%20Verbus%20-%20Brown%20AI%20Winter%20School.pdf' | relative_url }})
- <span id="event-page" aria-hidden="true"></span>[2025 AI Winter School Event Page](https://indico.physics.brown.edu/event/34/)
