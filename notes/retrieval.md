[← Profile](../README.md) · [Source code](https://github.com/MokshagnaD/Hybrid-Rag-Research-Assistant) · [Benchmark results](https://github.com/MokshagnaD/Hybrid-Rag-Research-Assistant/blob/main/results_sample/summary.md)

# Which search method finds the evidence first?

When a reader asks a question about a paper, the first few passages have to carry the evidence for the answer. I compared eight ways to split, search and rerank text, then used **hybrid retrieval without a reranker** in the research assistant.

## The experiment

I ran the comparison on a sample of 150 QASPER questions. **131 questions** contributed to the retrieval scores. For each question, the benchmark searched within the associated paper. The app can search across multiple PDFs.

Mean reciprocal rank (MRR) rewards finding the first relevant passage early. A hit in first place scores 1, a hit in second place scores 0.5, and a miss scores 0.

| Configuration | Chunking | Search | MRR | Recall@5 |
| :--- | :--- | :--- | ---: | ---: |
| C1 | Fixed | BM25 | 0.430 | 0.580 |
| C2 | Recursive | Dense | 0.491 | **0.642** |
| C3 | Recursive | Hybrid + reranker | 0.372 | 0.572 |
| C4 | Semantic | Hybrid + reranker | 0.390 | 0.509 |
| **C5** | **Recursive** | **Hybrid** | **0.509** | **0.630** |
| C6 | Recursive | Dense + reranker | 0.382 | 0.595 |
| C7 | Recursive | BM25 | 0.414 | 0.604 |
| C8 | Fixed | Dense | 0.501 | 0.635 |

## Why I chose C5

C5 combined BM25 keyword matches and BGE embedding matches using [reciprocal rank fusion](https://github.com/MokshagnaD/Hybrid-Rag-Research-Assistant/blob/main/rag_study/retrieval.py). It had the highest observed MRR and averaged **33 ms for retrieval**. Adding the original cross-encoder to that setup brought MRR down to 0.372 and increased retrieval time to 9,196 ms in this run.

Dense search alone (C2) found a slightly larger fraction of the evidence in the top five results. Its MRR was close to C5’s. The paired 95% confidence interval for the difference in MRR ranged from −0.030 to +0.064, so this sample does not establish a clear advantage over C2.

## From retrieval to an answer

The FastAPI backend keeps page numbers during PDF extraction. It passes the selected passages to a local model through Ollama, and the React interface shows the answer with page citations.

The 33 ms figure excludes answer generation. In a [separate comparison on 20 questions](https://github.com/MokshagnaD/Hybrid-Rag-Research-Assistant/blob/main/results_e2e_sample/summary.md), dense search had the highest answer F1 of the three setups tested. Finding evidence early and generating an accurate answer are separate outcomes.
