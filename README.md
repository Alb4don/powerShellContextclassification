
- This is a scientific article I am writing to analyze whether Can control-flow and data flow characteristics of changed functions prioritize security relevant software changes better than syntactic differences.

- We test whether representations that combine PowerShell AST structure with contextual information improve script classification relative to keyword-only and regular expression only baselines.
- With a logreg classifier and macro-F1 as the primary metric, the `full` representation (ast + context + taint) differs from `keyword`, `regex` (two sided corrected resampled t tests, Holmcorrection, alpha = 0.05). All other analyses are exploratory.

<img width="500" height="500" alt="fig01_macro_f1_box_logreg" src="https://github.com/user-attachments/assets/4fea0e80-649e-4bb9-ac4b-550b9dfd4195" />

<img width="500" height="500" alt="fig04_confusion_full_logreg" src="https://github.com/user-attachments/assets/5b03969b-2ca8-4851-9564-dbd80c4b3098" />

<img width="600" height="600" alt="fig10_leakage_audit" src="https://github.com/user-attachments/assets/fbdff90e-afcd-4177-8cc7-c8c8fc4e53d0" />

### `Method`

- Scripts are parsed never executed with the official PowerShell parser (`System.Management.Automation.Language.Parser::ParseInput`). 
- Representations lexical keyword counts (tokenizer only), a 30 rule transparent regex set, AST structural features (node-type unigrams, preorder n-grams, shape and control flow statistics),
- contextual AST features (attribute enriched parent/child, sibling and ancestor relations, command parameter value triples, pipeline positions, assignment and def use relations, NetworkX variable dependency statistics),
- and a static taint representation (sources -> sinks with explicit TAINT_UNKNOWN for unresolved values).
- Fusion: early (concatenation) and late (equal weight soft voting).

### `Experimental setup`

- 8749 files ingested, 6375 retained after the exclusion policy (6144 primary scripts, 1877 labelled malicious).
- 3 x 5-fold stratified group CV (15 fold results), groups = near-duplicate clusters (MinHash, Jaccard >= 0.8) united with declared groups (4125 groups).
- Leakage audit: 0 group crossings, 0 Near duplicate pairs crossing train/test.
-  L2 logistic regression, linear SVM, random forest; hyperparameters by inner 3 fold grouped CV (nested). Identical preprocessing for every representation.
- Nadeau Bengio corrected resampled t-test and corrected 95% CIs; sign flip permutation test as a secondary check; Holm (confirmatory) and Benjamini Hochberg (exploratory) corrections.
- Linux-6.18.44-fc-v880-x86_64 with glibc2.39, Python 3.13.18, PowerShell 7.4.6, 2 logical CPUs.

###### PS: 

- Related work - e.g. Hendler et al. 2018 (DNN on commands), Rusak et al. 2018 (AST-based), Fang et al. 2021 (hybrid features, source of the mpsd corpus), Bohannon & Holmes 2017 (Revoke-Obfuscation).
