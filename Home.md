## Description:
This program is an Information Retrieval system that uses/tests variety of NLP techniques, LLMs, etc. to see which combination yields the best results.

***

## Details:

* The file pre_run.py needs to be run only once in order to create the tokenized and cleaned document data along with its corresponding inverted index (both saved as a JSON file) for faster query processing.

* The file hybrid.py is the most efficient implementation that contains multiple steps and combination of models (will be explained further later in the report).

* The NLTK was employed to tokenize the text, remove stopwords, and apply stemming using the PorterStemmer to the content of documents to enhance the preprocessing phase. The Contractions library played a crucial role in expanding English text contractions, for instance, converting "isn't" to "is not," to normalize the text further. Automation of the running process for trec_eval.exec was achieved through the subprocess module, streamlining evaluation. Regular expressions, facilitated by the re module, were essential for searching, matching, or splitting strings based on specific patterns, ensuring precise text manipulation. Processed data were stored using the json module to enable faster retrieval of results for each query. The filter function was utilized to cleanse the dataset from meaningless tokens, such as empty strings or None values. Inverted indexing was implemented to efficiently index the documents, allowing for quick retrieval of documents containing specific terms. A custom set of STOP_WORDS was defined for additional stopwords filtering. Interestingly, when lemmatization was applied, the MAP score decreased to 0.3710, indicating that in this context, stemming proved to be more efficient than lemmatization for enhancing search relevance and performance.

* After including all the details/text from both the documents and the queries, the MAP score received using only BM25 went up to 0.3988.

* Although the MAP score received by using only the miniLM model was 0.2952, combining these scores with those of BM25’s yielded a higher MAP score of 0.4288. The reason behind this observation is the fact that the miniLM model takes into account the semantic meaning of the texts which is what BM25 algorithm lacks and putting the results of these two methods together should logically increase the accuracy of the system.

* As it can be seen in hybrid.py, the result scores of BM25 and miniLM were both normalized and combined. Upon combining the normalized results, specific weights are associated with each of these results to fine tune the effect of frequency and semantic meaning of the tokens and texts more accurately and, consequently, get a better MAP score.

* After multiple rounds of trial and error with different weights, it was obtained that the weights 2.2 and 4 for miniLM and BM25 respectively, yield the best result.

* One of the main issues that was encountered was the time that it would take to run the pre_run.py along with other python files. To overcome this problem, parallel computing was used which made a significant difference in terms of the time complexity of the system as it reduced the run time of pre_run.py from almost 40 minutes to only around 2 minutes using Apple’s M1 Pro chip.

* Other approaches (main_bm25_st.py, main_bert.py, …) were tested but hybrid.py yielded the higher score.

* The results from trec_eval for the first 10 answers to queries 3 and 20 provide insight into the effectiveness of the document retrieval system. Each line represents a document that has been ranked based on its relevance to the query, with various pieces of information such as the query number (3 or 20), a constant (Q0 indicating query iteration), the document identifier (e.g., AP880920-0017), the rank of the document (e.g., 1 for the top-ranked document), the score assigned by the retrieval system (e.g 0.983920920676231).

***

## Run the code:
1. Go to the directory where trec_eval files are located and run the “make” command. The resulting trec_eval.exe should be usable directly from the Terminal.
2. Follow the instructions below to download the required libraries:
> 1. pip install spacy
> 2. python -m spacy download en_core_web_sm
> 3. Run python on the command line, then:
> > * import nltk
> > * nltk.download('punkt')
> > * nltk.download('stopwords')
> 4. pip install rank-bm25
> 5. pip install contractions
> 6. pip install gensim
3. `python pre_run.py`
4. `python main_bm25.py`
5. `python main_st.py`
6. `python hybrid.py` (make sure the names of the result files for main_bm25.py and main_st.py match the names specified at the very beginning of hybrid.py)

***
## Main Functions:
### pre_run.py:
This file is focused on efficient preprocessing of documents for text analysis indexing by leveraging parallel processing and organizing the results into useful formats for subsequent analysis or querying.

This file performs the following tasks:
* Imports the necessary functions/modules.
* Defines the main function:
> * Imports necessary modules and functions, including os for file system operations and various functions from utils.main.
> * Defines a main function that encapsulates the primary workflow.
> * Initializes dictionaries to hold preprocessed tokens and text from documents.
> * Specifies a directory path (./documents) containing the documents to be processed.
> * Measures the start time to track the duration of the preprocessing step.
> * Creates a ProcessPoolExecutor to execute preprocessing tasks in parallel, enhancing performance by utilizing multiple processors.
> * Iterates over each file in the specified directory, submitting two tasks per file to the executor: one for token preprocessing and another for text preprocessing.
> * Collects futures (asynchronous execution objects) for tokens and text into separate lists.
> * Waits for all futures to complete and updates the dictionaries with the results of the preprocessing tasks.
> * Calculates and prints the duration taken to preprocess all documents.
> * Initiates the creation of an inverted index based on the preprocessed tokens, measuring the start and end times to print the duration of this operation.
> * Saves the preprocessed tokens, preprocessed text, and the inverted index into separate JSON files, printing a message upon completion of each save operation.
> * The main function is designed to be the entry point of the script, ensuring it runs only when the script is executed directly.
* Executes the main function (the script must be run directly).

***

### main_bm25.py:
The main_bm25.py is involved in running a ranking operation using the BM25 algorithm, which is a popular ranking function used in information retrieval to estimate the relevance of documents to a given search query. It specifically aims to expand queries with synonyms, rank documents based on their relevance to queries, and evaluate the ranking's performance.

This file performs the following tasks:
* Imports necessary modules and functions, including utilities for preprocessing and ranking (BM25 variants from the rank_bm25 package) and tools for expanding queries with synonyms using nltk.corpus.wordnet.
* Defines a function expand_query_with_synonyms that takes a list of query tokens and returns an expanded list of tokens, including synonyms for each original token. This expansion uses WordNet to find synonyms, potentially improving the matching process by considering various ways of expressing the same concepts.
* Implements a function bm25_process which initializes either a BM25Okapi or BM25Plus ranking object with preprocessed document data. It then ranks documents based on their relevance to the given query tokens, using configurable parameters k1 and b for tuning the BM25 algorithm.
* The compute_scores_for_query function processes a single query, utilizing the inverted index and preprocessed tokens to filter documents relevant to the query before ranking them using BM25. This function is designed to be parallelizable, allowing for efficient processing of multiple queries.
* compute_scores_for_chunk processes a batch of queries, or "chunk," calling compute_scores_for_query for each query in the chunk. This is part of the strategy to optimize computation through parallel processing.
* The main function orchestrates the overall process:
> * Loads preprocessed tokens and an inverted index from JSON files.
> * Preprocesses queries stored in a specified directory, also treating them as tokens.
> * Organizes queries and related data into chunks, aiming to process multiple queries in parallel for efficiency.
> * Uses a ProcessPoolExecutor to execute compute_scores_for_chunk for each chunk of queries in parallel, collecting and organizing the ranking scores for each document relative to each query.
> * Sorts and writes the ranking results to a text file, preparing them for evaluation.
> * Executes an external command (./trec_eval/trec_eval) to evaluate the ranking results against a set of relevance judgments (qrel.txt), using the TREC evaluation tool to assess the effectiveness of the BM25 ranking. The output of this evaluation is printed, providing insights into the ranking performance.
> * The process concludes with printing a completion message, indicating the end of the ranking and evaluation workflow.
* Executes the main function (the script must be run directly).

***

### main_st.py:
The main_st.py involves a process for evaluating the relevance of documents to a given set of queries using Sentence Transformers (ST) for semantic search and the GPT-2 model for query expansion. It's part of a system designed for running and evaluating text retrieval models.

This file performs the following tasks:
* Imports necessary Python libraries and modules, including tools for working with OS and time, as well as PyTorch for tensor operations.
* Imports Sentence Transformers for generating dense vector representations of sentences and the GPT-2 model and tokenizer from the Hugging Face Transformers library for natural language processing tasks.
* Initializes a Sentence Transformer model and a GPT-2 model and tokenizer. The ST model is chosen from a selection of pretrained models for its ability to generate embeddings that capture semantic meanings of sentences.
* Defines a function expand_query_with_gpt2 that uses GPT-2 to expand a given query text by generating additional text based on the input. This expanded query aims to capture a broader range of possible search intents.
* Implements a function bert_process that computes the similarity scores between a query and a set of documents. It uses the ST model to generate embeddings for both the query and the documents, then calculates cosine similarity scores between the query embedding and each document embedding. The documents are ranked based on these scores.
* compute_scores_for_query prepares the necessary data for a single query (extracting relevant documents based on the inverted index and tokens) and calls bert_process to compute and sort document scores for that query.
* compute_scores_for_chunk processes a batch of queries, leveraging parallel computation to improve efficiency. It uses a ProcessPoolExecutor to distribute the computation across multiple processes.
* The main function orchestrates the overall workflow:
> * Loads preprocessed text and an inverted index from JSON files.
> * Preprocesses queries, stored in a specified directory, treating them as text.
> * Organizes data for each query and divides the workload into chunks for parallel processing.
> * Executes the score computation for each chunk in parallel, using compute_scores_for_chunk.
> * Collects and sorts the scoring results for all queries, then writes these results into a text file for evaluation.
> * Runs an external TREC evaluation script (trec_eval) to assess the performance of the retrieval model against a set of relevance judgments. This evaluation provides metrics that help in understanding the effectiveness of the search system.
> * Concludes with printing the output of the TREC evaluation and a completion message.
* Executes the main function (the script must be run directly).

***

### hybrid.py:
The hybrid.py involves combining the results of different document ranking models into a single, hybrid model, aiming to leverage the strengths of each underlying model for improved search or retrieval performance. It does this by normalizing and weighting the scores from each model before merging them.

This file performs the following tasks:
* Imports necessary utilities and modules, including custom functions from utils.main and os for interacting with the file system.
* Defines a dictionary, FILES_WEIGHTS, mapping file names (containing results from different models) to their respective weights. These weights reflect the relative importance or confidence in each model's results.
* Calculates the total sum of weights for normalization purposes.
* Sets the directory path where the result files are stored.
* The main function orchestrates the entire process:
> * Initializes a list of dictionaries, new_results, to store the combined results for 50 queries (assuming a fixed number of queries for simplicity).
> * Iterates over each result file specified in FILES_WEIGHTS:
> > * Reads the file and splits its content into a list of results.
> > * Initializes a temporary list of dictionaries to store results for each query from the current file.
> > * Extracts query number, document number, and score from each line in the file, storing these in the temporary results structure.
> > * Normalizes and applies the file's weight to the scores for each document in each query's results. Normalization adjusts the scores to a 0-1 scale based on the minimum and maximum scores within each query, addressing score magnitude disparities across different models.
> * Merges the weighted, normalized scores from each model into new_results, combining scores for the same document from different models and adding them up.
> * Normalizes the combined scores across all models by the total weight to ensure fairness and comparability.
> * Sorts the final combined scores for each query in descending order.
> * Writes the sorted, combined scores to a new results file (hybrid_result.txt), formatting each line according to the expectations of the evaluation script (query number, document number, rank, score, and a label indicating the hybrid nature of the results).
* Runs an external evaluation script (trec_eval) with the combined results file and a file containing relevance judgments (qrel.txt), printing the evaluation output to assess the hybrid model's effectiveness.
* Executes the main function (the script must be run directly).
