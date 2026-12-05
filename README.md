# RAG Evaluation

Set up an evaluation workflow with LangSmith to test RAG chatbot quality instead of checking responses by hand.

Loads web articles, builds Q&A test datasets in LangSmith, runs the RAG pipeline against them, and scores answer relevance, accuracy, and retrieval quality using LLM-as-a-Judge evaluators.
