# Mini Project 2 – Mini-RAG: Ask Your Documents

**Name:** Sandip Kumar Gupta

## 1. Objective

The objective of this project is to implement a simple Retrieval-Augmented Generation (RAG) application using the provided Sherlock Holmes corpus.

## 2. Implementation

The application uses Python, OpenAI and Qdrant without using LangChain or LlamaIndex.

The implementation covers document loading, chunking, embedding generation, vector storage, similarity-based retrieval and answer generation with source citations.

- Embedding model: text-embedding-3-small
- LLM: gpt-4o-mini
- Vector database: Qdrant running locally using Docker
- Chunk size: 500 characters
- Chunk overlap: 80 characters
- Retrieval count: 3

## 3. Execution Results

| Document | Chunks |
|---|---:|
| The Red-Headed League | 15 |
| The Speckled Band | 19 |
| The Blue Carbuncle | 15 |
| The Engineer's Thumb | 21 |
| A Scandal in Bohemia | 21 |
| **Total** | **91** |

All five documents were successfully processed and ingested into Qdrant.

## 4. Validation Results

| Question | Source matched | Facts matched | Latency (ms) |
|---|---|---:|---:|
| Q1 | No | 2/5 | 2695 |
| Q2 | Yes | 4/6 | 3157 |
| Q3 | Yes | 4/4 | 2272 |
| Q4 | Yes | 2/3 | 2322 |
| Q5 | No | 4/4 | 3401 |
| **Total** | **3/5 (60%)** | **16/22 (72.73%)** | **2769.4 (average)** |

All five questions were validated: two predefined and three additional questions. The predefined source match was 1/2 and the additional question source match was 2/3. No execution errors occurred. Fact matching measures expected text matches, not complete semantic accuracy.

The validation output is available in `mp2_validation.txt`. The separate Q&A execution is recorded in `mp2_qa_results.json`.

## 5. Reflection

### What worked

The complete RAG pipeline worked successfully after resolving the initial API credit issue. Documents were loaded, converted into embeddings and stored in Qdrant. The application generated answers using retrieved information.

### What did not work

The validation did not achieve complete source and fact matching. The application also did not maintain conversational context between successive questions. Structured citations were captured for only three of the five final answers. One answer explicitly relied on information beyond the retrieved excerpts.

### What could be improved

The retrieval accuracy could potentially be improved by experimenting with different chunk sizes, overlap values and the number of retrieved chunks. I would also improve citation formatting and check that answers are supported by the retrieved excerpts.

### One interesting observation

When asked about Sherlock Holmes's address, the application stated that the retrieved excerpts did not contain the information instead of generating an unsupported answer. The address was present in the corpus, so this also demonstrated a retrieval limitation.

## 6. Conclusion

The project demonstrates a functional end-to-end RAG implementation using OpenAI and Qdrant. Further improvements are required to increase retrieval and answer accuracy.

AI assistance was used during implementation, question preparation, troubleshooting and report drafting.

## 7. Final Q&A Results


### Question 1 – The Red-Headed League

**Question:** Who was the assistant working at Jabez Wilson's pawnshop, and what was his real identity?

**Generated Answer:** The assistant working at Jabez Wilson's pawnshop was Vincent Spaulding. His real identity was that of John Clay, a notorious criminal. This information is not explicitly stated in the provided excerpts, but it is known from the overall context of "The Red-Headed League."

**Source Citation:** Not captured.

**Response Time:** 2,589 ms

**Observation:** The answer identified both names but did not provide a supporting citation.

### Question 2 – The Speckled Band

**Question:** What killed Julia Stoner at Stoke Moran, and how was the method discovered?

**Generated Answer:** Julia Stoner was killed by a snake that Doctor Roylott had trained to climb the bell-rope through the ventilator and back. The snake bit her as she lay in bed, leaving no visible mark due to its tiny puncture and quick action. The method was discovered when Holmes examined the room and noted the peculiarities, including the bolted bed and the dummy bell-rope connected to the ventilator. He later deduced the snake's involvement and confirmed it by observing the snake's behavior after he struck the rope, causing it to return through the ventilator.

**Source Citation:** The Adventure of the Speckled Band — The Explanation.

**Response Time:** 3,037 ms

**Observation:** The answer explained the method but missed the specific name of the snake, the swamp adder.

### Question 3 – The Blue Carbuncle

**Question:** Who discovered the Blue Carbuncle and where was it found?

**Generated Answer:** The Blue Carbuncle was discovered by Peterson's wife, who found it embedded in the crop of a goose that they were preparing for the table.

**Source Citation:** The Adventure of the Blue Carbuncle — The Carbuncle.

**Response Time:** 1,943 ms

**Observation:** The answer was correct and supported by the source citation.

### Question 4 – The Engineer's Thumb

**Question:** How did Victor Hatherley lose his right thumb?

**Generated Answer:** Victor Hatherley lost his right thumb when a heavy meat-cleaver fell as he reached for a vine, taking off his thumb at the base. He let go in shock and fell, but managed to reach the ground without injury beyond the wound.

**Source Citation:** The Adventure of the Engineer's Thumb — Escape.

**Response Time:** 2,257 ms

**Observation:** The answer was mostly correct but missed the name of Colonel Stark.

### Question 5 – A Scandal in Bohemia

**Question:** How did Holmes discover the hiding place of the photograph, and how did Irene Adler outsmart him?

**Generated Answer:** Holmes discovered the hiding place of the photograph by engineering a plan that involved creating a false alarm of fire. He needed Irene Adler to betray the location of the photograph through her own actions. When Watson threw a smoke rocket into her sitting-room and shouted "Fire!", Irene Adler reacted by dashing to a sliding panel above the bell-pull, where she took the photograph.

However, Irene Adler outsmarted Holmes by replacing the original photograph with another photograph of herself alone in evening dress, along with a letter addressed to Holmes. This letter indicated that she had anticipated Holmes's plan and had hidden the original photograph elsewhere, thus outsmarting him.

This sequence of events is detailed in "A Scandal in Bohemia" in the sections "The Smoke and Fire Plan," "Irene Adler Wins," and "The Execution."

**Source Citation:** Relevant sections were mentioned in the answer, but structured citations were not captured.

**Response Time:** 3,339 ms

**Observation:** The application combined information from multiple sections but did not capture the structured citations consistently. The explanation of Irene Adler's escape was also incomplete.

## 8. Final Execution Summary

| Metric | Result |
|---|---:|
| Documents processed | 5 |
| Chunks generated | 91 |
| Questions executed | 5 |
| Answers generated | 5 |
| Structured source citations captured | 3/5 |
| Citation success rate | 60% |
| Average response time | 2.63 seconds |
| Execution errors during final Q&A | 0 |

The application successfully demonstrated the complete RAG pipeline. However, retrieval accuracy, answer completeness, grounding and citation extraction require further improvement.