# Natural Language Processing Laboratory Exercises
 
### 1. Laboratory exercise 1 - Word2Vec and BERT
Trained a Word2Vec Skip-gram model on a sarcasm dataset and visualized the most frequent sarcastic and neutral words with t-SNE. Built sentence vectors from the word vectors and trained a decision tree to classify sarcasm, then fine-tuned BERT for the same task and compared the results.
 
### 2. Laboratory exercise 2 - Fine-tuning and Prompting
Fine-tuned T5-small to rewrite sarcastic sentences as neutral ones, tested different hyperparameters and compared it with zero-shot and few-shot prompting of T5-base using BLEU and BERTScore. Fine-tuned RoBERTa and DistilBERT for sarcasm classification, tuned the better model and compared it with prompting T5-small.
 
### 3. Laboratory exercise 3 - LoRA Instruction Tuning
Instruction-tuned the Gemma 3 (270M) model with LoRA on several tasks at once: rewriting sarcastic sentences as neutral, rewriting neutral sentences as sarcastic and classifying sarcasm. Trained models with LoRA rank 4 and rank 8 and compared their outputs with BLEU and BERTScore.
 
