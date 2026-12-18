# Supplementary evidence tables and search record

Samun Singh Bista

Companion to “Large language models for SMS spam and smishing detection: A critical review of evaluation evidence”.

## S1. Scope, access and identifiers

Fifty-three primary research sources are retained: 28 SMS/LLM pipelines, 18 SMS comparator or foundational sources, one human-outcome study and six explicitly separate related-channel deployment studies. This is not a collection of 53 independent LLM SMS experiments. The 2011 corpus source is used for provenance only. Relevant methods/results sections were inspected for the other 52 retained sources, with uneven extraction depth. Three related reviews and two reporting guidelines are additional references, excluded from these 53 study counts. “NE” means not established in this extraction; it does not assert that the original paper omitted the information. S-prefix identifiers preserve the original register numbering. Source titles, links and inspected locations accompany every record.

## S2. Complete study extraction

Table S1 reports dataset, language/class information, configuration, evaluation and results for every included source. Model families are not presented as exact API snapshots. Unresolved version details are explicitly marked.

### Table S1a. Included studies 1–8

| Study and evidence role | Dataset, language and balance | Model and evaluation protocol | Reported outcomes and principal limitation |
|---|---|---|---|
| S01: Salman et al. (2025). SMS pipeline; Preprint | 67,018 aggregated SMS; balanced 10,000 test messages; 300 adversarial examples. Language: English. Balance: Balanced 10000-message clean test | GPT-4, DeepSeek, Llama-2 and Mixtral; fine-tuned Mixtral highlighted; API snapshots NE. Fine-tuning and prompting; temporal/adversarial arms separate | 98.61% adapted Mixtral (headline clean result); recall: Temporal adapted Mixtral few-shot: TPR 92.8%. Balanced testing, shared aggregated corpus and model/reporting ambiguities |
| S02: Hur et al. (2026). SMS pipeline; Published | English balanced 10000 subset; test 2000. Korean balanced 10000 per temporal corpus; benign SNS source. Language: English and Korean. Balance: Balanced 10000-message collections; test 2000 | gpt-5; gemini-3-flash-preview; HCX-005; Llama 3.1 8B/3.2 3B; Qwen 2.5 7B/3B; EXAONE 7.8B/2.4B. Same 2000-message held-out set; 6:2:2 baseline split; calibration-selection data not explicit | English GPT-5:83.70% default threshold, 97.00% after adaptive threshold; Table 9; F1: English 0.8580->0.9698; Table 9. Calibration subset unclear; Korean GPT-5/HCX rows differ between Tables 11 and 13; conversational benign-source confound |
| S03: Lee and Han (2024). SMS pipeline; Published | 14,600 Korean messages: 9,400 smishing / 5,200 benign. Language: Korean. Balance: 9400 smishing / 5200 benign | KULLM/Polyglot 5B QLoRA; KcBERT encoder; Azure OpenAI GPT-3.5-turbo-0613, GPT-4-0613 and GPT-4o-2024-05-13 baselines (Appendix C.1). 6:2:2; QLoRA adaptation; three-run means/variation | KcBERT/KULLM5B/Polyglot 5B each 0.99±0.00 rounded; GPT-40.86±0.01; F1: KcBERT/KULLM/Polyglot 5B both-classF1 round 0.99. Korean task-specific data; rounded tied scores; explanation ranking differs from detection |
| S04: Wang et al. (2025). SMS pipeline; Published | 1200 SMS: 622 legitimate, 259 phishing, 319 spam; 53% with URLs; active-URL selection. Language: English. Balance: 622 legitimate / 259 phishing / 319 spam | gpt-4o-2024-08-06; retrieval/brand/link tools. Agent-based externally enriched classification; user evaluation separate | 98.8% with context, 96.0% without; same 1200 cases. Active-URL selection and broader malicious/spam labels; external evidence availability matters |
| S05: Ahmed et al. (2025). SMS pipeline; Published | 5,169 deduplicated SMS; test 1,033 (130 spam, 903 ham). Language: English. Balance: Test: 130 spam / 903 ham | H2O-Danube 1.8B; Phi-3 3.8B; exact checkpoints NE. Train 3,100 / validation 1,033 / test 1,033; adapted H2O-Danube 1.8B and Phi-3 3.8B | H2O-Danube 97%; Phi-3 96%; precision: H2O-Danube 0.94; Phi-3 0.94 (Table VII); recall: H2O-Danube 0.94; Phi-3 0.93 (Table VII); F1: H2O-Danube aggregate 0.94; class-wise spam 0.93, ham 0.90; macro interpretation inconsistent. Aggregate and class-wise metric inconsistency |
| S08: Fuhnwi et al. (2025a). SMS pipeline; Published | SMS example selection via context-enhanced clustering. Language: English. Balance: 4825 ham / 747 spam (5572 total) | ChatGPT-4; exact snapshot and adaptation operation NE. Clustering-selected prompts/fine-tuning terminology; held-out protocol unclear | 98% BALANCED accuracy; not overall accuracy; precision: 88%; recall: 97%. Held-out split, exact API model and adaptation/prompting details insufficiently specified |
| S11: Guangliang et al. (2026). SMS pipeline; Published | 2,811 labeled messages; reported test n=562. Language: NE. Balance: 1799 legitimate / 1012 smishing (2811 total) | XGBoost plus GPT-4o verification; exact API snapshot NE. XGBoost detection and LLM verification; no clean CTI ablation established | NE; recall: GPT-4o TP201/FN1 in verification table; interpretation constrained by false positives. TableVII literally lists very large FP values; retain column meanings as printed rather than silently repairing |
| S12: Alhuzali et al. (2026). SMS pipeline; Published | Dataset1: 5971 original SMS, T5 augmentation; Dataset2: 2997 curated SMS. Language: English. Balance: Test1: 973 ham / 717 spam / 681 smishing (2371); Test2: 186 ham / 196 spam / 218 smishing (600) | RoBERTa; GPT-OSS 120B; Llama 3.3 70B; Qwen3 32B; T5 generation. 80:20 split; five-fold training CV; iterative prompt adjustment using test samples; derived-message grouping NE | Accuracy: ensemble 98%/99% vs RoBERTa 92%/100% on Dataset1/2; precision: Ensemble 97.5% / 98.9% on Dataset1/2; recall: Ensemble 97.0% / 98.6% on Dataset1/2; F1: Ensemble 97.2% / 98.7% on Dataset1/2. Test examples used for iterative prompt selection. Augmentation precedes split in exposition; family grouping NE. Fusion improves Dataset1 but reduces Dataset2 accuracy; per-model runtime is not complete pipeline latency. |

### Table S1b. Included studies 9–16

| Study and evidence role | Dataset, language and balance | Model and evaluation protocol | Reported outcomes and principal limitation |
|---|---|---|---|
| S14: Wang et al. (2024). SMS pipeline; Published | SMS Spam Collection; declared test pool 1,115, actual evaluation capped at 800. Language: English. Balance: NE in this extraction | gpt-3.5-turbo-0125; gpt-4-1106-preview; Gemini-pro; Llama3-8B-Instruct; Qwen-Chat 7B/14B; Vicuna-v1.5 7B/13B. Stratified 800-message test subset; prompt versus adaptation | On the same 800 SMS: Qwen-7B zero-shot 70.50%, adapted 99.38%; Llama3-8B zero-shot 39.37%, adapted 98.25%; GPT-4 94.63%; F1: 0.9937 /0.9826 /0.9495 respectively; averaging not resolved. Actual cap resolved; metric averaging and model identity still constrain interpretation |
| S15: Welsh and Edwards (2023). SMS pipeline; Preprint | UCI-origin 5574 SMS, 747 spam; vary retained positive data and generate replacement training examples. Language: English. Balance: 747 spam of 5574 corpus messages; training retention manipulated at 1–40% of original positives; test balance/count NE | GPT-3 Curie generator; downstream LSTM with glove.6B 100-dimensional vectors; dated API snapshot NE. Held-out test stated unseen by generator and classifier; compare generation versus basic augmentation at common retention rates; exact split count NE | SMS Table 5: mean gap to best across retention rates, gen2 .102%, gen1 .641%, gen3 .207%, unaugmented disproportionate 2.356%; these are not F1 scores or gains over one fixed baseline. Source states held-out test isolation, but exact split/count NE; SMS Figure 5 F1 points not guessed; Table 5 is relative gap-to-best across retention rates, not baseline-relative accuracy gain |
| S16: ElZemity et al. (2026). SMS pipeline; Published | Synthetic training/validation; balanced 1494-message UCI-derived external test. Language: English. Balance: Synthetic training approximately 50/50; held-out test 747 spam / 747 ham (1494) | Claude Opus 4.5, GPT 5.2 Codex, Gemini 3 Pro, DeepSeek V3.2 teachers; Qwen2.5-0.5B-Instruct/SmolLM2-135M students. Teacher-to-student distillation; final external set claimed separate from feedback | Best configuration 94.31%; DeepSeek-to-Qwen 92.10%; SmolLM 86.21%; precision: Best Claude-to-Qwen configuration 92.65%; recall: Best Claude-to-Qwen configuration 96.25%; F1: Best Claude-to-Qwen configuration 94.42%; DeepSeek-to-Qwen 92.13%; DeepSeek-to-SmolLM 85.75%. Author-reported separation not independently reproduced; teacher configuration affects results |
| S17: Ghourabi and Alohaly (2023). SMS pipeline; Published | Historical UCI SMS benchmark. Language: English. Balance: 4827 ham / 747 spam (5574 total) | GPT-3-based 1536-dimensional embeddings; SVM/KNN/LightGBM/CNN ensemble; exact embedding API identifier not established. Same 80/20 split across representations; four ensemble members selected by accuracy; Bayesian optimization of voting weights; independent tuning subset not established | 99.91%; precision: 100%; recall: 99.32%; F1: 99.66%. Historical shared corpus; exact embedding API identifier NE; accuracy-based ensemble selection and Bayesian weight fitting require independent-validation scrutiny; classifier-level Wilcoxon comparisons do not supply campaign-level uncertainty |
| S18: Park and Choi (2025). SMS pipeline; Published | Kaggle SMS corpus, called email in parts of text. Language: English. Balance: NE in this extraction | GPT-4/GPT-4o as inconsistently named; exact endpoint NE. GPT-4/GPT-4o reasoning prompts; sample details underspecified | 96%; F1: 0.98 (as reported). SMS/email wording, model naming and sample detail are inconsistent/underspecified |
| S19: Tang and Li (2025). SMS pipeline; Preprint | SMS arm separate from two email corpora. Language: English SMS arm. Balance: NE in this extraction | GPT-2 adaptation; checkpoint suffix NE. Adapted GPT-2, test monitored each epoch; SMS adversarial attacks explicitly omitted | 99.29% SMS after two epochs; F1: 95.30% SMS. SMS attacks explicitly omitted; test performance monitored each epoch; preliminary version |
| S20: Schwarz et al. (2025b). SMS pipeline; Published | Private Sinch platform one-day traffic (April 2024); campaign labeling. Language: Multilingual; complete language list NE. Balance: NE; campaign-level platform labels | Llama2/3; Gemma-7b; Gemma-2-9b; Gemini-pro; exact provider snapshots NE. Zero-shot versus chain-of-thought on same campaign samples; separate label propagation | Not reported in selected table; F1: Gemini-pro zero-shot 85.55%, CoT82.65%; Gemma 7B54.21% versus 68.97%. Private platform, campaign unit and selected traffic window |
| S22: Ali et al. (2025). SMS pipeline; Published | 2,561 Portuguese mobile-money SMS:552 smish, 2009 ham. Language: Portuguese. Balance: 552 smishing / 2009 ham | Dolly-v2-12B; Mistral-Small-24B; Qwen2.5-14B; EuroLLM-9B (Section 5.1); repository revision/instruct suffix NE. Four LLMs; standardised English/Portuguese prompts; balanced legitimate/smishing demonstrations; 0–16 shots; independent demonstration/test separation NE; four NVIDIA A10 GPUs | NE do not equate macro-F1 with accuracy; F1: Qwen 14B16-shot macro-F1 0.79(pt)/0.78(en); zero-shot 0.59(pt)/0.55(en). Portuguese mobile-money task and regional corpus |

### Table S1c. Included studies 17–24

| Study and evidence role | Dataset, language and balance | Model and evaluation protocol | Reported outcomes and principal limitation |
|---|---|---|---|
| S24: Zhou et al. (2026). SMS pipeline; Preprint | 699 bilingual SMS-webpage chains; 332 fraud/367 benign. Language: Chinese (381) and English (318). Balance: 332 fraud / 367 benign | Qwen3.6-Plus; GPT-5.5; Doubao-Seed-2.0-pro; Kimi-K2.6; GLM-5-Turbo; MiniMax-2.7; DeepSeek-V4-Pro; Gemini 3.1 Flash Lite; Claude Sonnet 4.6 Thinking (as reported). Nine browser agents; URL/host/reputation cues masked; invalid outputs counted | Best 50.93%; always-benign 52.50% on 699 chains; recall: Fraud recall 64.16%-90.13%; benign recall 12.81%-30.25%. Preprint; bilingual cross-channel unit and benchmark-specific evidence masking |
| S26: Li et al. (2026). SMS comparator / foundation; Published | 5574 UCI; 4826 ham/748 spam. Language: English. Balance: 4826 ham / 748 spam as reported | DistilBERT comparator; not a decoder LLM. 70/20/10; one split/run; test 1116Table 5 versus 1115 results | Reported 99% rounded/99.33% Table 8; denominator conflict prevents clean pooled comparison. 1115/1116 test-denominator conflict; ensemble/separate-model wording and reporting conflict; SJR2025Q3 |
| S29: Katsarakes and Still (2026). Human outcome; Published | 69 human participants; within-participant assistance conditions. Language: NE for study materials. Balance: Human-assistance conditions; not detector class balance | Controlled XAI recommendation conditions; no autonomous detector evaluation. Feedback accuracy manipulated at 90%; detector accuracy not independently evaluated | NE. Assistance accuracy controlled; no added explanation benefit established in this experiment |
| S32: Li et al. (2024). SMS pipeline; Preprint | Same balanced 200SMS, translated to English. Language: Translated into English. Balance: Balanced 200-message test | GPT-4 zero-shot; adapted BERT; API snapshot NE. Zero-shot GPT-4 versus adapted BERT and antispam services | GPT-4 89.5%; BERT97%; precision: GPT-4 89.1%; BERT96.1%; recall: GPT-4 90%; BERT98%. Small balanced translated sample; paper remains preprint |
| S33: Salman et al. (2024). SMS comparator / foundation; Published | Aggregated Super Dataset, over 68000 SMS; 61% ham / 39% spam; shared lineage with SpaLLM. Language: English. Balance: Approximately 61% legitimate / 39% spam in corpus; adversarial holdout 225 spam-only messages | TCSVM/OCSVM/PU with BoW, TF-IDF, Word2Vec/GloVe; fastText; deep LSTM/BiLSTM/RoBERTa comparators; exact encoder checkpoints NE. Random 80/20 train/test split; additional 225 spam messages for evasion/validation; longitudinal corpus analysis is not a chronological held-out classifier test | Clean TCSVM-Word2Vec 97.8%; PU-Word2Vec 93.1%; fastText 92.6%, as narrated in VI-A1; not evasion scores; Clean TCSVM-Word2Vec 99%; PU-Word2Vec 96%; fastText 95%, as reported in VI-A1; averaging/class attribution requires care. Shared lineage with S01/S02; random train/test split does not establish campaign/time generalization; clean and spam-only evasion results kept separate |
| S36: Almeida et al. (2011). SMS comparator / foundation; Published | UCI SMS Spam Collection historical multi-source benchmark. Language: English. Balance: Historical majority-ham corpus; counts vary by release | Historical corpus and classical baselines; provenance role only. Dataset provenance only used in synthesis; no new numerical performance extracted | NE. Metadata/provenance checked; full original paper performance not appraised |
| S37: Uddin et al. (2025). SMS comparator / foundation; Published | Balanced 9650 after oversampling; 7720 train/1930 test. Language: English. Balance: Balanced 9650 after augmentation | RoBERTa fine-tuned encoder; exact checkpoint NE. Backtranslation/oversampling described before 80/20 split; original-derived grouping unclear | 99.84% RoBERTa in author version. Author-version augmentation/oversampling described before 80/20 split; related-example leakage risk, not proof; journal revision not fully compared |
| S38: Soysaldı Şahin et al. (2026). SMS comparator / foundation; Published | UCI5,574 SMS; 42 configurations. Language: English. Balance: Historical UCI majority ham | Character 3-gram logistic regression; 42 configurations. 10-fold cross-validation; character 3-gram logistic regression | 98.55%; precision: 98.54% Table 4; 98.55% Table 5; recall: 90.50%; F1: 94.35% Table 4; 94.32% Table 5. ROC AUC .9893 in source abstract. Historical corpus; Table 4F1/precision differ slightly from Table 5; folds do not prove future-campaign robustness |

### Table S1d. Included studies 25–32

| Study and evidence role | Dataset, language and balance | Model and evaluation protocol | Reported outcomes and principal limitation |
|---|---|---|---|
| S39: Filali et al. (2026). SMS comparator / foundation; Published | English UCI SMS and machine-translated French/German/Hindi versions; minority spam. Language: English; machine-translated French/German/Hindi. Balance: Original minority-spam distribution; translated variants | BERT embeddings plus BiLSTM; exact BERT checkpoint NE. 80:20 stratified; embedding-space GAN augmentation; translation-group separation NE | Conclusion: accuracy 99.3% without GAN to 99.1% with GAN; F1: F1 97.5% without GAN to 97.9% with GAN. F1 improves while accuracy falls; unspecified translation provenance; translated relatives may overlap splits |
| S40: Ababneh and Bani Younes (2026). SMS comparator / foundation; Published | UCI train 5,000; merged external 15,393: Nigeria 4,981/Mendeley 412/Kaggle 10,000. Language: English. Balance: Class-count descriptions inconsistent | SBERT all-mpnet-base-v2/MiniLM; BGE-large-en-v1.5; e5-base; DeBERTa-v3-base. Cross-corpus transfer; potential corpus overlap and inconsistent class-count descriptions | NE. Possible overlapping origins; Mendeley class counts differ across text/table descriptions |
| S41: Ghourabi et al. (2020). SMS comparator / foundation; Published | UCI English 5,574 plus Arabic 2,730 collected Saudi phones. Language: English and Arabic. Balance: Mixed corpus; per-language balance NE | CNN-LSTM; learned word embeddings; not an LLM. Same 80/20 split for 12 classifiers; CNN-LSTM comparator | 98.37%; precision: 95.39%; recall: 87.87%; F1: 91.48%. Historical mixed-language corpus; no matched modern LLM intervention |
| S42: Huang et al. (2026). SMS pipeline; Published | Chinese production SMS; 500 validation and 1000 test; four risk labels; class counts NE. Language: Chinese. Balance: Four classes; exact counts NE | Qwen3.5-9B student; DeepSeek-V4-Pro teacher; full-parameter BF16 training. Different-month validation/test; excluded from synthetic seed generation; four training seeds | Accuracy 86.6% ±0.17; risk recall 89.5% ±0.15; Direct-CLS accuracy 75.8% ±0.30. Internal corpus; four-class risk differs from binary spam; paired uncertainty for differences NE |
| S43: Xiao and Fan (2026). SMS pipeline; Preprint | SMS-Spam: 3000 training / 2534 test; test anomaly ratio 0.29; English; subset of 14 tasks. Language: English SMS subset. Balance: SMS test anomaly ratio 0.29 | Prompted Mistral-7B-Instruct-v0.2 and Meta-Llama-3-8B-Instruct; separate Llama-3 MNTP embedding/pooling variants with anomaly detectors. SMS treated as anomaly detection; training/test construction in Section 4.1 | Classification accuracy not established; anomaly-ranking outcomes reported separately as AUROC/AUPRC; SMS: Table 14/29 Llama-3 MNTP EOS+KNN AUROC 93.96%, AUPRC 85.08%; Tables 7–8 prompted Mistral-7B-Instruct-v0.2 72.92/63.59%, Llama3-8B-Instruct 86.48/79.30%; do not relabel as accuracy. Anomaly ranking is not thresholded accuracy; historical corpus; preprint v2 |
| S44: Mishra and Joshi (2026). SMS comparator / foundation; Published | SMS Spam Collection, 5574 messages; English; majority ham. Language: English. Balance: Historical UCI majority ham | BERT plus CharCNN; exact BERT checkpoint NE. Preprocessing/training described; exact held-out split not established in inspected extraction | Accuracy 99.28%; abstract F1 92.8% versus results F1 97.32%; precision/recall about 97.3%. Conflicting F1; no clean numerical controlled-noise effect retained |
| S45: Rauf et al. (2026). Related-channel context; Published | Enron EMAIL translated into 21 languages; 42000 balanced samples. Language: 21 translated languages; email origin. Balance: Balanced translated email collection | Gemma 3-4B, Qwen 3-4B, Llama 3.2-3B; 4-bit QLoRA; Aya-101 translation. 80:20 train/validation by language; separate untouched test and translation-family grouping NE | Gemma accuracy 90%, F1 0.88; baseline accuracy 68% as reported. Validation-based results; translated-email data do not establish native multilingual SMS performance or handset runtime |
| S46: Goldenits et al. (2026). Related-channel context; Published | 1000 balanced websites; 40-site selection subset; D5/D50 HTML truncation. Language: Website languages NE. Balance: Balanced 1000 websites; 40-site selection subset | 15 local SLMs, 1B-70B; model tags in source; A100/H100 serving conditions. Model selection on 40 websites sampled from the larger pool; five runs in selection experiment | Runtime, F1 and output validity; llama3.2:1b 0.5/0.9 seconds per D5/D50 analysis. Selection subset overlaps evaluation pool; hardware differs for largest models; website task only |

### Table S1e. Included studies 33–40

| Study and evidence role | Dataset, language and balance | Model and evaluation protocol | Reported outcomes and principal limitation |
|---|---|---|---|
| S47: Nasution et al. (2025). Related-channel context; Published | 1000 balanced phishing/legitimate URLs; URL strings only; not SMS. Language: URL strings; language N/A. Balance: Balanced 1000 URLs | 21 models; Llama3.3_70b highlighted; no parameter fine-tuning. Four prompt strategies on a common test set; example-selection independence NE | Llama3.3_70b few-shot F1 91.24%; accuracy and inference time also evaluated. Source calls F1 accuracy in abstract; URL-only results cannot be transferred to message-level SMS |
| S48: Hadi et al. (2026). SMS comparator / foundation; Published | SMS Spam Collection; 5574 SMS; English; 4825 ham / 749 spam reported | bert-base-uncased lexical/contextual fusion; stratified 80:20 stated, but confusion matrix totals full corpus | DSHM accuracy 97.2%, spam F1 .910; ensemble accuracy 98.8%, spam F1 .956, precision 96.2%, recall 95.1%, AUROC .993. Test denominator conflict prevents a verified held-out interpretation. |
| S49: Al-Kabbi et al. (2024). SMS comparator / foundation; Published | UCI 5574: 4827 ham / 747 spam reported; English. Language: English. Balance: 4827 ham / 747 spam as reported | roberta-base; hierarchical attention network. 10-fold cross-validation; no external-campaign test established | Accuracy 99.48%; reported precision/F1 0.998 and recall 0.997. Confusion-matrix prose describes 1053 cases with reversed apparent majority; scope of metric averaging unclear |
| S50: Altunay and Albayrak (2024). SMS comparator / foundation; Published | TurkishSMSCollection and UCI; combined 10325: 3321 spam / 7004 non-spam. Language: Turkish and English. Balance: 3321 spam / 7004 non-spam in combined corpus | CNN plus GRU; embedding dimension 32; 80 epochs. 80:20; English and Turkish result tables separated | Headline accuracy 99.07%; English table rounds proposed model accuracy/F1 to 0.99. Separate language tables and combined corpus must not be conflated; no temporal test established |
| S51: Shinde et al. (2024). SMS comparator / foundation; Published | UCI text and real-world/OCR scam examples; language/class totals NE. Language: English text; OCR language coverage NE. Balance: NE | TF-IDF/PCA clustering; RNN/LSTM/BiLSTM; exact application model identity ambiguous. 1500 unlabelled training cases in unsupervised arm; separate unseen test described; full test size NE | K-means vectorizer training/iteration mean 91.01%; unseen test about 82%; separate KNN-Flatten headline 94.13%. KNN/RNN naming ambiguity; image-to-text and text-only evaluations need separate reporting |
| S52: Birthriya et al. (2026). SMS comparator / foundation; Published | 6119 English SMS: 5574 UCI + 545 Smishtank; class breakdown NE. Language: English. Balance: NE for combined UCI/Smishtank collection | Classical classifiers with fuzzy membership; not an LLM. Feature construction and evaluation inspected; exact test independence NE | Headline accuracy 99.10%, precision 99.30%, recall 94%; averaging NE. Mixes spam and smishing origins; corpus membership may proxy labels; no independent drift evaluation established |
| S53: Cao et al. (2025). Related-channel context; Published | TR-OP 4000 balanced webpages; SG-SCAN and TR-AP; separate field study. Language: Website languages NE. Balance: TR-OP: 2000 phishing / 2000 benign | MLLM with text/image brand extraction and combined knowledge bases; exact API snapshot NE. Three test datasets; matched component ablations and adversarial tests | TR-OP accuracy 96.10%, F1 96.13%, mean time 2.25 seconds. Website images/HTML and brand evidence differ from SMS inputs; latency is setup-specific |
| S54: Liu et al. (2024). Related-channel context; Published | Alexa benign and collected phishing webpages; field detections separately evaluated. Language: Multiple webpage languages; full list NE. Balance: Varies across website/field datasets; full counts NE | LLM brand inference plus search-engine validation; exact production API snapshot NE. Reference-list baselines and field study; matched brand/domain input conditions require qualification | Recall and precision experiments; no message-level SMS accuracy extracted. Webpage-only evidence; retrieved brand knowledge and search availability affect transfer |

### Table S1f. Included studies 41–50

| Study and evidence role | Dataset, language and balance | Model and evaluation protocol | Reported outcomes and principal limitation |
|---|---|---|---|
| S56: Munoz and Islam (2025). SMS / LLM pipeline; Published | SMSPD three-class SMS. Language: English. Balance: Ham 81.1%; smishing 10.7%; spam 8.2% | GPT-2/Medium augmentation; BERT-uncased embeddings + SVC; generator naming inconsistent. Training-only synthesis stated; cross-validation/grid search; validation/test reporting ambiguous | Over 97% validation accuracy; precision: 0.98 (abstract); recall: 0.96 (abstract); F1: 0.97 (abstract). No directly comparable baseline; generator naming and validation/test interpretation need clarification |
| S57: Amaral Cejas et al. (2026). SMS comparator / foundational; Published | DS4 proprietary telecom SMS, approximately 86000; public corpora also tested. Language: English, French, German, Italian, Hindi and others. Balance: DS4 81.88% ham / 8.42% spam / 9.70% smishing | LEALLA-base; multilingual-e5-small/base/large; supervised representation adaptation. Stratified DS4 80:20; no temporal/campaign split established | LEALLA overall 93.00%; precision: 86.25% overall; recall: 75.00% overall; spam 55.75%; smishing 87.81%; F1: 80.23% overall; spam 62.96%; smishing 83.66%. Private corpus limits replication; random-split minority performance does not establish prospective transfer |
| S58: Tong et al. (2025). SMS / LLM pipeline; Published | FBS_SMS plus normal SMS; 8000 training, 27900 augmented training, 2000 validation, 7500 test. Language: Chinese. Balance: 14 malicious categories plus normal; exact counts NE | ChatGLM/MiniMax/Baichuan augmentation; word/character RoFormer graph fusion; exact generator versions NE. Separate augmented training, validation and test reported; grouping independence NE | 15-class accuracy 97.79%. Augmentation and architecture contribute jointly; no temporal test established |
| S59: Schwarz et al. (2025a). SMS comparator / foundational; Published | Production URL-bearing SMS: train 14836, validation 4887, test 6119. Language: Multilingual production SMS. Balance: Test 2193 phishing / 3926 benign | bert-base-multilingual-cased; URL + SMS + extracted intent + webpage-title segments. Domain-grouped 60% training with remaining validation/test; separate later collection partly used for retraining | NE; source reports F1 and ROC-AUC; F1: Best F1 96.1%; AUROC 97.1%. URL selection and discarded suspicious cases restrict transfer; later-data evaluation uses 20% retraining; no assumption of independence from S20 |
| S60: Yu et al. (2025). SMS / LLM pipeline; Published | Crowdsourced scam SMS and obfuscated variants; UCI/DocEng benchmarks named, possible shared origin. Language: English and English–Chinese code-switching. Balance: Sample size and class counts NE in inspected full text | TinyLlama-1.1B default; DistilBERT and MobileBERT encoder alternatives; exact checkpoints NE. Three random seeds; same-budget token baselines; leave-one-category-out; 20 simulated federated clients; exact split sizes NE | Accuracy: 93% vs TinyLlama token baseline 90%; precision: 88%; recall: 86%; F1: 87% vs token baseline 84%; unseen homoglyph F1 77% vs 72%; code-switch F1 75% vs 70%; AUC 92%. Corpus size, class balance and split proportions are not established; macro/binary F1 distinction needs care. UCI and DocEng names may denote shared data. Mobile profiling is described but no numerical latency/energy table is established; aggregation description varies between encoder-plus-prototype updates and prototype-only claims. Local raw SMS retention does not prove formal privacy. |
| S61: Boumber et al. (2024). SMS / LLM pipeline; Published | DIFrauD seven-domain corpus 95854; SMS subset 6574 from UCI and SMS phishing data. Language: English; non-English entries removed. Balance: SMS 1274 deceptive / 5300 non-deceptive | TheBloke/neural-chat-7B-v3-3-GPTQ, 4-bit; four retrieved labelled demonstrations; SentenceTransformers/Qdrant. Per-domain stratified 80:10:10; four retrieved examples; three deception definitions; retrieval-store/test separation NE | NE; numerical SMS comparison uses binary F1; F1: SMS binary F1: RADDICL-1 0.7699, -2 0.8215, -3 0.7475; fine-tuned BERT 0.9883; TART 0.9904. Definition-dependent labels make spam and deception non-equivalent. Source overlaps/conflicting labels were cleaned, but retrieval-store isolation from held-out examples is not established by this extraction. Fine-tuned and few-shot baselines use unequal labelled-data budgets. |
| S62: Choi et al. (2026). Related-channel deployment context; Published | TR-OP 10000 webpages; separate compression ablation on 400-page subset. Language: Webpage language composition NE; explanations generated in Korean. Balance: 5000 benign / 5000 phishing webpages | Gemini-2.5-Flash with normalized HTML/redirect chain; LightGBM URL verifier. Public baseline checkpoints evaluated on same TR-OP; baseline threshold 0.5; URL verifier training/test domain overlap NE | Accuracy: 96.7%; compression ablation 93.0% to 94.5%; precision: 96.0%; recall: 97.4%; F1: 96.7%; compression ablation 93.3% to 94.7%. Webpage-level results cannot establish SMS message accuracy. Balanced benchmark, verifier-training overlap and threshold selection limit transfer. Token reduction is 89.6% on a subset; quoted costs depend on pricing and do not establish end-to-end mobile latency. |
| S63: Parker et al. (2025). SMS comparator / foundation; Published | Merged 10646 SMS; test 2004; English/Filipino; Table I: 2721 scam / 7925 ham; test: 544 / 1460 | bert-base-multilingual-cased; distilled and raw 15.3M students; TF-IDF/Multinomial NB. Stratified 70:10:20; corpus/test totals do not reconcile | Accuracy Teacher 98.1%; NB 97%; both students 96%; F1 Teacher .965; NB .950; distilled .930; raw .920; recall Teacher .950; NB .920; distilled .900; raw .890. |
| S64: Laowaphong et al. (2025). SMS / LLM pipeline; Published | Test 1000 SMS; achieved training total uncertain; Thai; Three risk categories; balance NE | scb10x/llama3.2-typhoon2-3b with LoRA classification head. Stratified split; proportions NE; no unadapted-model ablation | Accuracy 81%; F1 .73 safe; .86 clearly harmful; separate macro/micro AUROC .93; recall NE. |
| S65: Fuhnwi et al. (2025b). SMS/LLM pipeline; Published | UCI 5572; English; 4825 ham / 747 spam | ChatGPT-4 and Gemini-1.0-Pro; zero to three demonstrations; split isolation NE | Balanced accuracy GPT .93 to .97; Gemini .82 to .88. GPT precision .82, recall .97. Keyword fairness does not establish demographic fairness. |

### Table S1g. Included studies 51–53

| Study and evidence role | Dataset, language and balance | Model and evaluation protocol | Reported outcomes and principal limitation |
|---|---|---|---|
| S66: Jo and Trummer (2025). SMS/LLM pipeline; Published | SMS-Spam 5574 messages; one of five benchmarks. English; SMS spam/ham; source-specific counts NE | gpt-4-turbo-2024-04-09 reference; gpt-3.5-turbo-instruct, gpt-3.5-turbo-1106, davinci-002, babbage-002; Together AI Llama 3 family 3B/8B/70B/405B as reported. All benchmark responses cached; temperature .4; 20 responses per instance for cascade baseline; 10 random item orders; confidence .95; equivalence delta .02–.9; FrugalGPT receives 100 ground-truth labels | Ground-truth accuracy curves in Figure 3; no precise point transcribed; reference equivalence is not label accuracy. Table 3 SMS mean equivalence 99.1% at .98 target, 91.4% at .90 target; these are agreement rates, not spam accuracy. Cost ratios are setup/pricing dependent; no current handset latency claim |
| S67: Smith et al. (2022). SMS/LLM pipeline; Preprint | WRENCH SMS: 4571 training, 500 validation, 500 test; 73 labeling functions. English; Positive spam proportion .132 (<.01 standard error) across gold splits | T0++ 11B; InstructGPT Ada/Babbage/Curie; API queried 24 Jan–1 Mar 2022; RoBERTa end classifier; exact RoBERTa checkpoint NE. Gold held-out test; six training seeds; prompts translate existing benchmark rules informed by development data; excludes four tasks present in T0++ training | T0++ calibrated prompted-WS end classifier 97.9% ±0.4 standard error; Table 4; T0++ calibrated prompted WS 95.9% ±2.5 standard error; T0++ calibrated prompted WS 88.1% ±1.1 standard error; Table 3: T0++ zero-shot-label pipeline 83.2% ±2.4 to prompted WS 91.8% ±1.6; WRENCH rules 92.4% ±.5; Babbage 32.2% ±3.0 to 23.6% ±0.0. Inspected 2022 preprint, not assumed identical to later ACM version; zero-shot baseline also labels training data for an end classifier, not direct LLM inference; T0++ prompt gain does not beat WRENCH rules at reported means |
| S68: Wang (2024). SMS comparator / foundation; Published | 20 Newsgroups and separate Kaggle SMS arm; 4000 random SMS from reported 5574. English; SMS sample spam/ham counts NE | all-MiniLM-L6-v2, six-layer 384-dimensional sentence embeddings; centroid scoring, dimensionality reduction and Minimum Covariance Determinant. Two separate evaluation sessions; SMS random 4000-message subset; fitting/test/threshold isolation not established | SMS Table 4: .94; does not reconcile with sensitivity .98 and specificity .97; SMS Table 4: .987; SMS Table 4 sensitivity .98; surrounding text calls 94% of spam traced; SMS Table 4: .98; Table 5/abstract .95 is mean across other subdatasets, not the SMS-specific F1. Do not silently substitute abstract .95 for SMS F1 .98 or treat cross-paper Table 5 ranking as a controlled comparison; sample balance and fitting/test separation unresolved |

## S3. Structured risk-of-bias judgements

Domains: D1 original/derived-message leakage, D2 held-out test independence, D3 calibration/prompt/model selection, D4 metric consistency. L (green) means lower concern supported by inspected design; U (amber) means unresolved or insufficiently established; H (red) means a concrete concern; N (grey) means not applicable. L is domain-specific and does not establish external validity. No scores are added. These are review-specific judgements, not a validated diagnostic instrument or a second reviewer’s assessment.

| Study | D1 / D2 / D3 / D4 | Reason and inference restriction |
|---|---|---|
| S01 Salman et al. (2025) | U / L / U / L | Balanced testing, shared aggregated corpus and model/reporting ambiguities |
| S02 Hur et al. (2026) | U / U / U / U | Threshold-selection subset unclear; Korean row inconsistency retained; metric concern U rather than assumed corrected. |
| S03 Lee and Han (2024) | U / L / L / L | Korean task-specific data; rounded tied scores; explanation ranking differs from detection |
| S04 Wang et al. (2025) | U / L / U / L | Active-URL selection and broader malicious/spam labels; external evidence availability matters |
| S05 Ahmed et al. (2025) | U / L / L / H | Aggregate and class-wise metric inconsistency |
| S08 Fuhnwi et al. (2025a) | U / U / U / U | Held-out split, exact API model and adaptation/prompting details insufficiently specified |
| S11 Guangliang et al. (2026) | U / U / U / H | TableVII literally lists very large FP values; retain column meanings as printed rather than silently repairing |
| S12 Alhuzali et al. (2026) | U / H / H / U | Explicit prompt adjustment on test samples; original/derived-message separation unresolved; ensemble benefit changes sign across datasets |
| S14 Wang et al. (2024) | U / L / U / L | Actual cap resolved; metric averaging and model identity still constrain interpretation |
| S15 Welsh and Edwards (2023) | U / L / U / L | Preprint; downstream classifier outcome, not direct generative-detector score Table 5 mean gap-to-best values (gen2: 0.102%) must not be interpreted as the gain over the unaugmented baseline. |
| S16 ElZemity et al. (2026) | U / U / U / L | Author-reported separation not independently reproduced; teacher configuration affects results |
| S17 Ghourabi and Alohaly (2023) | U / U / U / L | Historical benchmark and ensemble-weight selection need independent-validation scrutiny |
| S18 Park and Choi (2025) | U / U / U / U | SMS/email wording, model naming and sample detail are inconsistent/underspecified |
| S19 Tang and Li (2025) | U / U / H / L | Reported test monitoring each epoch creates model-selection concern; SMS attacks omitted. |
| S20 Schwarz et al. (2025b) | U / L / U / L | Private platform, campaign unit and selected traffic window |
| S22 Ali et al. (2025) | U / L / U / L | Portuguese mobile-money task and regional corpus |
| S24 Zhou et al. (2026) | U / U / U / L | Preprint; bilingual cross-channel unit and benchmark-specific evidence masking |
| S26 Li et al. (2026) | U / U / U / H | 1115/1116 test-denominator conflict; ensemble/separate-model wording and reporting conflict; SJR2025Q3 |
| S29 Katsarakes and Still (2026) | N / U / N / L | Human-assistance experiment; independent detector accuracy is not measured. |
| S32 Li et al. (2024) | U / L / U / L | Small balanced translated sample; paper remains preprint |
| S33 Salman et al. (2024) | U / U / U / L | Dataset lineage overlaps 01 and 02; not three independent corpus replications |
| S36 Almeida et al. (2011) | N / N / N / N | Corpus-origin source only; detector-risk domains not applied. |
| S37 Uddin et al. (2025) | U / U / U / U | Augmentation described before split; unclear original/derived grouping makes leakage concern U, not proven H. |
| S38 Soysaldı Şahin et al. (2026) | U / L / U / H | ROC AUC .9893 in source abstract. Historical corpus; Table 4F1/precision differ slightly from Table 5; folds do not prove future-campaign robustness |
| S39 Filali et al. (2026) | U / L / U / U | F1 improves while accuracy falls; unspecified translation provenance; translated relatives may overlap splits |
| S40 Ababneh and Bani Younes (2026) | U / U / U / L | Possible overlapping origins; Mendeley class counts differ across text/table descriptions |
| S41 Ghourabi et al. (2020) | U / U / U / L | Historical mixed-language corpus; no matched modern LLM intervention |
| S42 Huang et al. (2026) | U / L / L / L | Internal corpus; four-class risk differs from binary spam; paired uncertainty for differences NE |
| S43 Xiao and Fan (2026) | U / L / U / L | Anomaly ranking is not thresholded accuracy; historical corpus; preprint v2 |
| S44 Mishra and Joshi (2026) | U / L / U / H | Conflicting F1; no clean numerical controlled-noise effect retained |
| S45 Rauf et al. (2026) | U / H / U / L | Validation set used for reported performance; independent test absent from inspected setup. |
| S46 Goldenits et al. (2026) | U / H / U / L | Model-selection examples sampled from evaluation pool; hardware differs by model size. |
| S47 Nasution et al. (2025) | U / U / U / L | Source calls F1 accuracy in abstract; URL-only results cannot be transferred to message-level SMS |
| S48 Hadi et al. (2026) | U / U / U / H | Stated held-out split conflicts with confusion-matrix denominator of full corpus; no silent repair; single historical benchmark |
| S49 Al-Kabbi et al. (2024) | U / L / U / H | Confusion-matrix prose describes 1053 cases with reversed apparent majority; scope of metric averaging unclear |
| S50 Altunay and Albayrak (2024) | U / L / U / L | Separate language tables and combined corpus must not be conflated; no temporal test established |
| S51 Shinde et al. (2024) | U / U / U / H | KNN/RNN naming ambiguity; image-to-text and text-only evaluations need separate reporting |
| S52 Birthriya et al. (2026) | U / L / U / L | Mixes spam and smishing origins; corpus membership may proxy labels; no independent drift evaluation established |
| S53 Cao et al. (2025) | U / L / U / L | Website images/HTML and brand evidence differ from SMS inputs; latency is setup-specific |
| S54 Liu et al. (2024) | U / L / U / L | Webpage-only evidence; retrieved brand knowledge and search availability affect transfer |
| S56 Munoz and Islam (2025) | L / U / U / U | No directly comparable baseline; generator naming and validation/test interpretation need clarification |
| S57 Amaral Cejas et al. (2026) | U / L / U / L | Private corpus limits replication; random-split minority performance does not establish prospective transfer |
| S58 Tong et al. (2025) | U / L / U / L | Augmentation and architecture contribute jointly; no temporal test established |
| S59 Schwarz et al. (2025a) | L / L / U / L | URL selection and discarded suspicious cases restrict transfer; later-data evaluation uses 20% retraining; no assumption of independence from S20 |
| S60 Yu et al. (2025) | U / U / U / U | Corpus size, class balance and split proportions are not established; macro/binary F1 distinction needs care. UCI and DocEng names may denote shared data. Mobile profiling is described but no numerical latency/energy table is established; aggregation description varies between encoder-plus-prototype updates and prototype-only claims. Local raw SMS retention does not prove formal privacy. |
| S61 Boumber et al. (2024) | U / U / U / L | Definition-dependent labels make spam and deception non-equivalent. Source overlaps/conflicting labels were cleaned, but retrieval-store isolation from held-out examples is not established by this extraction. Fine-tuned and few-shot baselines use unequal labelled-data budgets. |
| S62 Choi et al. (2026) | U / U / U / L | Webpage-level results cannot establish SMS message accuracy. Balanced benchmark, verifier-training overlap and threshold selection limit transfer. Token reduction is 89.6% on a subset; quoted costs depend on pricing and do not establish end-to-end mobile latency. |
| S63 Parker et al. (2025) | U / U / U / H | Merged/test denominator inconsistency; shared UCI origin; rounded student accuracy tie |
| S64 Laowaphong et al. (2025) | U / U / U / U | Abstract describes 10000 collected; methods call this a target; AUC does not establish probability calibration |
| S65 Fuhnwi et al. (2025b) | U / U / U / U | Prompt/split independence and fine-tuning terminology unresolved; keyword fairness has limited scope. |
| S66 Jo and Trummer (2025) | U / U / U / L | Equivalence and ground-truth accuracy explicitly separated; task-specific profiling versus application isolation not established in this extraction; classical SMS baselines not the target |
| S67 Smith et al. (2022) | U / L / U / L | Separate gold validation/test and six runs; source contamination not independently audited; prompted-versus-rule resource and calibration differences must be retained |
| S68 Wang (2024) | U / U / U / H | Reported SMS accuracy .94 is below both sensitivity .98 and specificity .97, inconsistent under a single binary confusion matrix; text/table recall conflict; no reconciled denominator |

The metric-availability audit accompanies Figure 2. A value is counted only when a numerical outcome is established in the extraction; model identifiers, runtime numbers and the digit in “F1” do not count as accuracy. Validation and rounded outcomes remain included with their qualifications. AUROC includes source-labelled ROC AUC. This describes availability, not comparable performance or evidence quality.


## S4. Dataset provenance and overlap

Table S3 records reported corpus lineage and plausible overlap. It is an audit of provenance, not an executed deduplication analysis.

| Dataset family | Origin and size | Language / class information | Overlap and comparison implication |
|---|---|---|---|
| DIFrauD SMS subset | S61; 6574 SMS (1274 deceptive / 5300 non-deceptive) | English; UCI SMS and SMS phishing data | Conflicting labels and overlaps cleaned by authors; not independent of UCI lineage; retrieval/test isolation NE |
| Crowdsourced scam variants | S60; sample and class counts NE | English plus English–Chinese code-switching | UCI and DocEng corpora both named; possible duplicate corpus identity; held-out obfuscation categories, exact split counts NE |
| URL-bearing production SMS | S59; test 6119 (2193 phishing / 3926 benign) | Multilingual; suspicious cases removed | URL-domain grouping stated; possible shared institutional lineage with S20; no independent replication assumption |
| SMSPD three-class lineage | S56; Mishra/Soni corpus with Almeida lineage | English; ham 81.1%, smishing 10.7%, spam 8.2% | Shared origins with older SMS collections; training-only synthetic augmentation stated |
| Operational telecom DS4 | S57; approximately 86000 proprietary SMS | Multilingual; 81.88% ham / 8.42% spam / 9.70% smishing | Random stratified 80:20; temporal/campaign independence and public reproducibility unresolved |
| FBS_SMS plus normal messages | S58; 8000 training, 27900 augmented training, 2000 validation, 7500 test | Chinese; 14 malicious categories plus normal | Do not treat augmented training count as independent source messages |
| UCI SMS Spam Collection | Almeida et al. (2011); 5574 messages in common reporting; 5572/5574 variants appear across releases/studies | English; approximately 13.4% spam; source-specific counts differ | S65/S66/S67/S68 and many SMS comparators, S14/S17/S26/S37/S38/S39/S40/S41/S44/S48/S49/S50/S52; shared origin is not independent replication |
| Super-SMS / aggregated SMS lineage | S33 and S01; 67018 messages over multiple years in S01 | Historical and newer SMS combined; balanced 10000-message tests in S01 | Possible shared origins with UCI and public corpora; exact message-level intersection not computed |
| KorSmishing collection | S03; 14600 messages | Korean; 9400 smishing / 5200 benign | Different task from binary advertising spam; benign-source and pseudo-label choices matter |
| English/Korean drift corpora | S02; balanced 10000-message collections; 2000-message tests | English/Korean; temporal conditions separated | Korean benign messages include SNS provenance; threshold-selection subset unclear |
| SmishX evaluation | S04; 1200 messages | 622 legitimate / 259 phishing / 319 spam; many active links | URL accessibility is a selection condition; do not compare directly with masked browser chains |
| MOZ-Smishing | S22; 2561 messages | Portuguese; 552 smishing / 2009 ham | Mobile-money context; different regional language and fraud patterns |
| FraudSMSWalker | S24; 699 SMS-to-webpage chains | 332 fraud / 367 benign; bilingual | Masked host/reputation information; chain-level task, not message-only classification |
| ReCAST internal production SMS | S42; validation 500, test 1000 from different months | Chinese; fraud/gambling/pornography/benign; class counts NE | Private four-class risk corpus; synthetic training seeds exclude validation/test messages |
| Text-ADBench SMS subset | S43; 3000 training / 2534 test | English; test anomaly ratio 0.29 | Derived from existing SMS data; anomaly scores AUROC/AUPRC are distinct from binary accuracy |
| Arabic/English mixed corpus | S41; UCI English plus 2730 Arabic messages | Arabic collected from Saudi phones plus English UCI | Language-specific source differences; cannot assume a new independent English test |
| Translated SMS augmentation | S39; English and French/German/Hindi translations | Translation system unspecified; minority spam retained | Group translations and synthetic relatives before splitting; exact intersections unverified |
| Turkish SMS Collection + UCI | S50; combined 10325 | 3321 spam / 7004 non-spam; Turkish/English | Report language-specific tables; pooled totals do not establish native cross-language transfer |
| UCI + Smishtank | S52; 5574 + 545 = 6119 messages | English; total class balance NE | Historical spam and newer smishing may introduce source/label confounding |
| Merged transfer corpus | S40; Nigeria 4981 / Mendeley 412 / Kaggle 10000 | 15393 external messages in reported merged collection | Exact overlap with UCI/Super-SMS not computed; external label alone does not ensure independence |
| Enron translation corpus — context only | S45; 42000 balanced translated emails | 21 languages translated with Aya-101 | Email-origin translation is not native multilingual SMS; sibling translations require grouped separation |
| Web/URL corpora — context only | S46/S47/S53/S54: balanced website/URL samples, TR-OP/SG-SCAN and field collections | Website prevalence often balanced; language coverage varies | Possible shared phishing feeds; no study-independence assumption; not pooled with SMS accuracy |
| BantayText merged sources | S63; 10646 merged SMS | Filipino/English; UCI included | Shared UCI origin; displayed test 2004 does not reconcile with 20% split |
| Thai three-risk SMS | S64; 1000 test messages | Thai; three risk categories | Achieved training total unresolved; no campaign/time independence established |
| WRENCH SMS split | S67; 4571 training / 500 validation / 500 test | English; spam proportion .132; 73 labeling functions | UCI lineage; 5571 split entries versus common release counts; not an independent corpus |

## S5. Effect-direction synthesis

Table S4 contains eighteen performance contrasts from thirteen publication records and one separate label-definition contrast from S61. Label sensitivity is not interpreted as intervention benefit or harm. Direction means the reported metric increased/decreased under the specified comparison; it is not statistical significance or a pooled treatment effect. Multiple rows from S12, S14, S20, S42 and S67 are dependent and are not separate votes. Calibration, task and resource differences restrict interpretation. Cross-channel studies are excluded from this table.

| Study / contrast | Comparison | Reported change | Direction | Interpretation limit |
|---|---|---|---|---|
| S12 | RoBERTa vs hybrid ensemble, Dataset1 | Accuracy: 92% to 98%; +6 percentage points | Improve with concern | Same 2371 SMS; prompts adjusted using test examples |
| S12 | RoBERTa vs hybrid ensemble, Dataset2 | Accuracy: 100% to 99%; -1 percentage point | Worsen | Same 600 SMS; dependent S12 contrast |
| S60 | TinyLlama token vs prototype/federated system | Accuracy: 90% to 93%; F1: 84% to 87% | Improve | Same reported corpus; split sizes and class balance NE; no significance established |
| S61 | RADDICL definition 2 vs definition 3 | SMS binary F1: 0.8215 to 0.7475; -0.0740 | Label sensitivity | Changed label semantics; excluded from intervention-direction interpretation |
| S16 | Qwen2.5-0.5B zero-shot vs Claude-guided distillation | Accuracy: 49.80% to 94.31%; +44.51 percentage points | Improve | Same balanced 1494-message test; synthetic adaptation adds training/teacher resources |
| S14 | Qwen-7B zero-shot vs adapted | Accuracy: 70.50% to 99.38%; +28.88 percentage points | Improve | Same 800 SMS; adaptation adds labelled training and compute |
| S14 | Llama3-8B zero-shot vs adapted | Accuracy: 39.37% to 98.25%; +58.88 percentage points | Improve | Dependent comparison within S14; training resources differ |
| S03 | Adapted Korean model vs KcBERT | Accuracy: both round to 99% | Match at reported precision | Rounded means do not establish statistical equivalence |
| S32 | GPT-4 zero-shot vs adapted BERT | Accuracy: 89.5% vs 97% | Worse for GPT-4 | Small translated balanced sample; training differs |
| S04 | Add retrieved context to SmishX | Accuracy: 96.0% to 98.8%; +2.8 percentage points | Improve | Same cases; changed information budget, not model alone |
| S20 | Gemini reasoning vs zero-shot | F1: 85.55% to 82.65%; −2.90 percentage points | Worsen | Campaign-level task; not message accuracy |
| S20 | Gemma 7B reasoning vs zero-shot | F1: 54.21% to 68.97%; +14.76 percentage points | Improve | False positives increase; dependent contrast within S20 |
| S22 | Qwen 14B: 16 examples vs zero-shot, Portuguese | Macro-F1: 0.59 to 0.79; +0.20 | Improve | Example choice is part of the intervention |
| S02 | GPT-5 adaptive vs default threshold | Accuracy: 83.70% to 97.00%; +13.30 percentage points | Improve with concern | Calibration-selection independence unresolved |
| S39 | Add GAN embeddings to BERT/BiLSTM | Accuracy: 99.3% to 99.1%; F1: 97.5% to 97.9% | Mixed | Accuracy falls as F1 rises; these outcomes must remain separate |
| S42 | ReCAST vs Direct-CLS, same backbone | Accuracy: 75.8% to 86.6%; +10.8 percentage points | Improve | Four-class internal risk task; supervision/compute differ |
| S42 | ReCAST vs Pipeline-CLS | Accuracy: 83.4% to 86.6%; +3.2 percentage points | Improve | Dependent comparison within S42; same serving setup |
| S67 | T0++ zero-shot labels vs prompted weak supervision | SMS F1: 83.2% to 91.8%; +8.6 percentage points | Improve | Same 500-message gold test; RoBERTa end classifier; 2022 preprint; six training seeds |
| S67 | Babbage zero-shot labels vs prompted weak supervision | SMS F1: 32.2% to 23.6%; -8.6 percentage points | Worsen | Dependent S67 pipeline contrast; not direct LLM inference; six training seeds |


## S6. Source identity and extraction trace

| ID / citation | Title | Primary URL and inspected location |
|---|---|---|
| S01 Salman et al. (2025) | SpaLLM-Guard: Pairing SMS Spam Detection Using Open-source and Commercial LLMs | https://arxiv.org/abs/2501.04985; Author preprint: results tables 5-7; temporal example-assisted arm differs from clean test |
| S02 Hur et al. (2026) | Are large language models effective for detecting spam messages? | https://link.springer.com/article/10.1007/s10207-026-01283-5; Sections 5.5, 6.2; Tables 5-14; Korean row inconsistencies retained |
| S03 Lee and Han (2024) | KorSmishing Explainer: A Korean-centric LLM-based Framework for Smishing Detection and Explanation Generation | https://aclanthology.org/2024.emnlp-industry.47/; Table 1; AppendixA/Table 2 |
| S04 Wang et al. (2025) | Can You Walk Me Through It? Explainable SMS Phishing Detection using LLM-based Agents | https://www.usenix.org/conference/soups2025/presentation/wang; Section 4.1 and Tables 1-2 |
| S05 Ahmed et al. (2025) | Optimizing SMS Spam Detection with Large Language Models and Transformer Architectures | https://ieeexplore.ieee.org/abstract/document/11013998; Author-uploaded original paper: dataset split; Tables VII and VIII |
| S08 Fuhnwi et al. (2025a) | Reducing Human-Induced Label Bias in SMS Spam with Context-Enhanced Clustering (CEC) | https://scholarworks.montana.edu/items/9d3b5c5a-aeaa-4de3-a4f8-06820ac9ada0; Author PDF SectionIII and TableII; Section III-A source class counts |
| S11 Guangliang et al. (2026) | Collaborative Dual-Framework Defense: CTI and LLM-Based Enhanced Smishing Detection | https://thesai.org/Publications/ViewPaper?Code=IJACSA&Issue=1&SerialNo=60&Volume=17; IJACSA paper Table VII: TP/FP/FN/TN; not a clean low-false-alarm result; Section III-B Table I class counts |
| S12 Alhuzali et al. (2026) | PhishNet: A Real-Time, Scalable Ensemble Framework for Smishing Attack Detection Using Transformers and LLMs | https://www.techscience.com/cmc/v86n1/64468/html; Sections 3.1, 3.3.1, 4.1 and 4.5; Tables 1–3; primary full text rechecked 17 December 2026 |
| S14 Wang et al. (2024) | Adaptable and Reliable Text Classification using Large Language Models | https://arxiv.org/abs/2405.10523; Section V-A model identifiers; Table VIII matched 800-message SMS comparison |
| S15 Welsh and Edwards (2023) | Text Generation for Dataset Augmentation in Security Classification Tasks | https://arxiv.org/abs/2310.14429; Sections 3.1–3.3; held-out-test statement; SMS Figure 5 and Table 5, gap-to-best rather than absolute F1 |
| S16 ElZemity et al. (2026) | Agentic Knowledge Distillation: Autonomous Training of Small Language Models for SMS Threat Detection | https://kar.kent.ac.uk/114338/; Sections III and IV-B; Tables I–IV; balanced 1494 test and separated synthetic validation |
| S17 Ghourabi and Alohaly (2023) | Enhancing Spam Message Classification and Detection Using Transformer-Based Embedding and Ensemble Learning | https://www.mdpi.com/1424-8220/23/8/3861; Publisher Sections 4.2–4.4 and 5.3–5.4; Tables 2–5; 1536-dimensional embedding and Bayesian weight selection |
| S18 Park and Choi (2025) | Exploring the Potential of Anomaly Detection Through Reasoning with Large Language Models | https://www.mdpi.com/2076-3417/15/19/10384; Applied Sciences full article: anomaly/SMS experiment |
| S19 Tang and Li (2025) | An Investigation of Large Language Models and Their Vulnerabilities in Spam Detection | https://arxiv.org/abs/2504.09776; Author preprint clean SMS results; attack-scope limitation |
| S20 Schwarz et al. (2025b) | Zero-training fraud detection in a large messaging platform? | https://openaccess.thecvf.com/WACV2025_workshops/AI4MFDD; CVF WACV2025 workshop PDF Table 4 p.810; Table 5 p.811 |
| S22 Ali et al. (2025) | MOZ-Smishing: A Benchmark Dataset for Detecting Mobile Money Frauds | https://aclanthology.org/2025.africanlp-1.23/; AfricaNLP 2025 Table 2 |
| S24 Zhou et al. (2026) | FraudSMSWalker: Benchmarking Agentic Large Language Models for SMS-to-Webpage Fraud Detection | https://arxiv.org/abs/2606.16659; Author preprint Sections 3-4/Table 4 |
| S26 Li et al. (2026) | Future SMS spam filtering: comparative fine-tuning of machine learning and LLMs | https://www.gigvvy.com/journals/ijase/articles/ijase-202606-23-2-003; Original paper Sections 3.5, 4; Tables 4-8 |
| S29 Katsarakes and Still (2026) | Reducing SMiShing Vulnerability: Glanceable Recommendations Versus Attributive XAI | https://journals.sagepub.com/doi/10.1177/10711813261485898; Human experiment: recommendation-only versus attributive explanation |
| S32 Li et al. (2024) | SpamDam: Towards Privacy-Preserving and Adversary-Resistant SMS Spam Detection | https://arxiv.org/abs/2404.09481; Author preprint Section IV-A and Table XI |
| S33 Salman et al. (2024) | Investigating Evasive Techniques in SMS Spam Filtering: A Comparative Analysis of Machine Learning Models | https://ieeexplore.ieee.org/abstract/document/10431737/authors; Primary full author PDF Sections V-A and VI-A1/B; Table 12 discussion; 225-message adversarial holdout |
| S36 Almeida et al. (2011) | Contributions to the study of SMS spam filtering: new collection and results | https://dl.acm.org/doi/10.1145/2034691.2034742; Official UCI dataset introductory-paper entry and source-provenance description |
| S37 Uddin et al. (2025) | ExplainableDetector: Exploring Transformer-based Language Modeling Approach for SMS Spam Detection with Explainability Analysis | https://doi.org/10.1016/j.dcan.2025.07.008; Author PDF Sections 3.2-3.3/Table 7 |
| S38 Soysaldı Şahin et al. (2026) | Revisiting SMS Spam Detection: The Impact of Feature Representation on Classical Machine Learning Models | https://www.mdpi.com/2079-9292/15/4/894; Electronics 2026 publisher methods/results tables |
| S39 Filali et al. (2026) | Cross-lingual SMS spam detection using GAN-based augmentation for imbalanced datasets | https://www.nature.com/articles/s41598-026-37769-4; Experimental setup, results and conclusion |
| S40 Ababneh and Bani Younes (2026) | ML-Based SMS Messaging Spam Detection: Impacts of Text Feature Extraction Techniques | https://www.mdpi.com/2624-800X/6/4/125; JCP2026 publisher dataset and evaluation sections |
| S41 Ghourabi et al. (2020) | A Hybrid CNN-LSTM Model for SMS Spam Detection in Arabic and English Messages | https://www.mdpi.com/1999-5903/12/9/156; Publisher HTML Sections 4.1, 4.4 and Table 3 |
| S42 Huang et al. (2026) | ReCAST: Restoration-aware cascaded stage-wise training for obfuscated SMS risk classification | https://aclanthology.org/2026.emnlp-industry.234/; Sections 4.1-4.2; Tables 1-3; Appendix B |
| S43 Xiao and Fan (2026) | Text-ADBench: Text anomaly detection benchmark based on LLM embeddings | https://arxiv.org/abs/2507.12295v2; Section 4.1, Table 2; Table 14 AUROC and Table 29 AUPRC, LLaMA-3 (mntp), EOS, KNN column |
| S44 Mishra and Joshi (2026) | Noise-robust SMS spam classification using a hybrid BERT and character-level CNN architecture | https://doi.org/10.1016/j.procs.2026.06.064; Methods Section 3, results Section 4 and abstract |
| S45 Rauf et al. (2026) | Efficient multilingual spam detection on resource-constrained devices: a comparative analysis of QLoRA fine-tuning of Gemma 3, Qwen 3, and Llama 3.2 models | https://doi.org/10.1007/s40747-026-02247-x; Data preparation, training/validation, results and abstract |
| S46 Goldenits et al. (2026) | Small language models for phishing website detection: cost, performance, and privacy trade-offs | https://doi.org/10.3390/jcp6020048; Sections 3-5, especially 3.1 and 5.1 |
| S47 Nasution et al. (2025) | Benchmarking 21 open-source large language models for phishing link detection with prompt engineering | https://doi.org/10.3390/info16050366; Sections 3.3-3.5 and 4 |
| S48 Hadi et al. (2026) | Improved detection of email and SMS spam using a hybrid deep and shallow learning model | https://doi.org/10.1038/s41598-026-74463-x; Cached publisher full text: Experimental configuration, Experimental results, Confusion matrix analysis; Tables 3–5 linked but table cells not independently transcribed |
| S49 Al-Kabbi et al. (2024) | A hierarchical two-level feature fusion approach for SMS spam filtering | https://doi.org/10.32604/iasc.2024.050452; Sections 5-6, Table 3 and Figure 5 description |
| S50 Altunay and Albayrak (2024) | SMS spam detection system based on deep learning architectures for Turkish and English messages | https://doi.org/10.3390/app142411804; Tables 1, 5-7; evaluation and results sections |
| S51 Shinde et al. (2024) | SMS scam detection application based on optical character recognition for image data using unsupervised and deep semi-supervised learning | https://doi.org/10.3390/s24186084; Methods/results and abstract |
| S52 Birthriya et al. (2026) | Machine learning-based smishing detection using fuzzy logic and TF-IDF feature engineering | https://doi.org/10.1016/j.fraope.2026.100506; Sections 3-4 and abstract |
| S53 Cao et al. (2025) | PhishAgent: A robust multimodal agent for phishing webpage detection | https://ojs.aaai.org/index.php/AAAI/article/download/35003/37158; Sections 5.1-5.6; Tables 1-4 |
| S54 Liu et al. (2024) | Less defined knowledge and more true alarms: reference-based phishing detection without a pre-defined reference list | https://www.usenix.org/conference/usenixsecurity24/presentation/liu-ruofan; Section 4 experiments and field study; publisher record |
| S56 Munoz and Islam (2025) | Deep Learning Approaches for Multi-Class Classification of Phishing Text Messages | https://www.mdpi.com/2624-800X/5/4/102; Sections 3–5; Tables 5–10 and abstract |
| S57 Amaral Cejas et al. (2026) | Large-Scale Multilingual SMS Fraud Detection For Telecom Networks | https://aclanthology.org/2026.nlpaics-1.7/; Sections 3.3–4.2; Tables 1–8 |
| S58 Tong et al. (2025) | LEGF-DST: LLMs-Enhanced Graph-Fusion Dual-Stream Transformer for Fine-Grained Chinese Malicious SMS Detection | https://www.techscience.com/cmc/v82n2/59488/html; Sections 3.2 and 4.1–4.3 |
| S59 Schwarz et al. (2025a) | Smishing Detection From a Messaging Platform View | https://doi.org/10.1109/ACCESS.2025.3597903; Sections III-D/F and IV-A–D; Table 2 and later-data experiment |
| S60 Yu et al. (2025) | TruScamBuster: Federated Latent-Thought Models for Zero-Shot Scam SMS Detection on Mobile Devices with Lightweight LLMs | https://doi.org/10.1145/3774791.3774799; ACM full primary HTML Sections 3–5; Tables 1–2 |
| S61 Boumber et al. (2024) | LLMs for Explainable Few-shot Deception Detection | https://doi.org/10.1145/3643651.3659898; Full primary PDF Sections 3–5.5, Table 2; 11 pages |
| S62 Choi et al. (2026) | SafeLink: Toward Inclusive Mobile Security Through Real-Time Phishing Prevention | https://doi.org/10.1145/3748522.3779853; ACM full primary eReader pp. 2–3, Sections 2–3.3, Table 1 |
| S63 Parker et al. (2025) | BantayText: Machine Learning-Based Detection of Scam SMS in the Philippines | https://www.researchgate.net/publication/403143574_BantayText_Machine_Learning-Based_Detection_of_Scam_SMS_in_the_Philippines; Author-uploaded full report; Sections III–IV, Tables I–II |
| S64 Laowaphong et al. (2025) | Safe, Suspicious, or Phishing? Classifying SMS with LLMs | https://www.researchgate.net/publication/395470084_Safe_Suspicious_or_Phishing_Classifying_SMS_with_LLMs; Author-uploaded full-text HTML; Sections 3–5 |
| S65 Fuhnwi et al. (2025b) | Using Large Language Models to Mitigate Human-Induced Bias in SMS Spam: An Empirical Approach | https://www.cs.montana.edu/izurieta/pubs/ICAIC_2025.pdf; Sections III–V; Tables I–III |
| S66 Jo and Trummer (2025) | SpareLLM: Automatically Selecting Task-Specific Minimum-Cost Large Language Models under Equivalence Constraint | https://saehanjo.github.io/assets/files/sparellm.pdf; Author primary PDF Sections 7.1–7.2; Tables 2–3; Figures 3–6; 26 pages |
| S67 Smith et al. (2022) | Language Models in the Loop: Incorporating Prompting into Weak Supervision | https://arxiv.org/abs/2205.02318v1; arXiv v1 PDF Sections 4.1–4.6; Tables 1–4; inspected version 4 May 2022 |
| S68 Wang (2024) | EAD: effortless anomalies detection, a deep learning based approach for detecting outliers in English textual data | https://pmc.ncbi.nlm.nih.gov/articles/PMC11623099/; Publisher primary report in PMC; Proposed method, Performance evaluation; Tables 3–5 |

## S7. Search record and staged selection accounting

The 48 web query strings below were executed on 17 December 2026 using two engines through one search service, followed by publisher/author retrieval. Domain-qualified queries are web discovery, not native database exports. No date/language filter was imposed; older sources serve explicit comparator/provenance roles. Native result pages were subsequently inspected as separate searches. Their yields overlap and are not added as independent studies. The review remains targeted, access-dependent and unregistered.

### Native searches and access outcomes, 17–18 December 2026

| Interface and field | Exact query | Observed yield and capture |
|---|---|---|
| Web of Science Core Collection, Topic; All editions | ("short message service" OR SMS OR smishing) AND ("large language model*" OR LLM OR GPT OR Llama OR Qwen OR Gemma OR "generative AI") AND (detect* OR classif* OR filter* OR benchmark*) | 51 header matches reconciled to 51 unique identities. Relevance-order paging exposed 50; oldest-first sorting exposed EAD (WOS:001356227000004) on 18 December. Full native record export unavailable; 51-row manual screening audit supplied. |
| ACM Digital Library Basic Edition, AllField, Full-Text Collection | "SMS spam" "large language models" | 35 results, all displayed at pageSize=50 and title/summary screened. 24 whole-proceedings containers; 11 other records. Bulk export labelled Premium feature. A manually compiled 35-row audit is supplied; this is not a native export. |
| IEEE Xplore, default search | "SMS spam" "large language models" | 11 results observed; narrower initial probe, without an explicitly applied year/language filter. Native citation-and-abstract RIS export obtained for all 11 records; DOIs and titles verified. The CSV now records identity matches and full-report decisions. |
| Scopus Preview / institutional access | No native document query completed | Public Preview exposed author search; Check access led to organization authentication. On 18 December, the Check access organization lookup for GISMA returned “No institutions found. Try again.” This does not prove that no institutional subscription exists. Document search was not reached; no count/export is claimed. |

Earlier HTTP 403 (Scopus/ACM) and 418 (IEEE) responses applied to automated requests. They did not prove native browser searches impossible: ACM and IEEE searches subsequently worked. The native IEEE RIS export and browser-accessible ACM primary reports were subsequently obtained and verified. These interface/access outcomes do not establish zero search hits or absence of relevant literature.

Native ACM URL: https://dl.acm.org/action/doSearch?AllField=%22SMS+spam%22+%22large+language+models%22&startPage=0&pageSize=50 . Native IEEE URL: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=%22SMS%20spam%22%20%22large%20language%20models%22 . The same Boolean terms were subsequently executed in IEEE and ACM on 18 December, as documented in S14. The field scopes differ (Topic versus default IEEE search versus ACM AllField); completed equivalent four-database screening remains unavailable.

### Staged identity and inclusion record

The earlier 55 identities and the 50 visible Web of Science records share ten identities, giving 95 identifiable candidates at that stage. Initial appraisal retained 44 sources. ACM follow-up then recovered Boumber et al. (S61) and SafeLink (S62), previously logged as unavailable in the Web of Science audit, and identified TruScamBuster (S60). Author-uploaded primary reports subsequently resolved S63 and S64. The final retained collection after the two author-report recoveries was 49. IEEE reconciliation then added S65, giving 50 sources: 26 SMS/LLM pipelines, 17 comparators/foundations, one human-outcome study and six related-channel sources. Five Web of Science full reports remain unappraised or unavailable after EAD recovery. Neither the 35 ACM results nor the 11 IEEE probe results are presented as additional independent included papers.

The 35-row ACM CSV records all visible titles and DOIs: 24 proceeding containers, four sources retained after primary appraisal (S67 uses its identified preprint version), one auxiliary explanation-evaluation study excluded after full-report appraisal, one background survey and five different-task exclusions. SafeLink was recovered through separate targeted follow-up to its earlier Web of Science record. SpareLLM and Language Models in the Loop were subsequently appraised as S66 and S67 (the latter using its 2022 preprint); Grounded but misleading was subsequently appraised and kept outside the accuracy synthesis because its experimental unit is explanation evaluation; this does not imply it has no SMS relevance. Proceedings are not counted as individual experimental papers. Separate audits preserve overlapping identities without pretending that the global database flow has been fully deduplicated.

### Exact executed web update queries

| Query ID / interface | Exact executed query | Date and yield accounting |
|---|---|---|
| Q01: Web discovery | "SMS spam" "large language models" survey review | 17 December 2026; total engine/database hit count unavailable |
| Q02: Web discovery | "smishing" "large language models" survey | 17 December 2026; total engine/database hit count unavailable |
| Q03: Web discovery | "SMS spam" "LLM" detection benchmark | 17 December 2026; total engine/database hit count unavailable |
| Q04: Web discovery | "SMS" "spam detection" "fine-tuning" large language models | 17 December 2026; total engine/database hit count unavailable |
| Q05: Web discovery | SMS spam smishing detection systematic literature review survey 2024 2025 LLM | 17 December 2026; total engine/database hit count unavailable |
| Q06: ACL domain | site.aclanthology.org SMS smishing detection large language models | 17 December 2026; total engine/database hit count unavailable |
| Q07: IEEE domain | site.ieeexplore.ieee.org "spam" "large language" SMS | 17 December 2026; total engine/database hit count unavailable |
| Q08: ACM domain | site.dl.acm.org "smishing" "language models" | 17 December 2026; total engine/database hit count unavailable |
| Q09: Web discovery | "SMS" "smishing" "LLM" detection 2026 dataset paper | 17 December 2026; total engine/database hit count unavailable |
| Q10: Web discovery | "SMS spam" "large language" detection survey benchmark -site:eurekamag.com -site:researchgate.net -site:axi.lims.ac.uk | 17 December 2026; total engine/database hit count unavailable |
| Q11: Web discovery | "phishing detection" "large language models" benchmark 2025 2024 paper | 17 December 2026; total engine/database hit count unavailable |
| Q12: Web discovery | "SMS spam detection" transformer BERT 2023 2024 2025 dataset accuracy | 17 December 2026; total engine/database hit count unavailable |
| Q13: Web discovery | "SMS spam detection" "BERT" "open access" 2024 2023 | 17 December 2026; total engine/database hit count unavailable |
| Q14: Web discovery | "smishing detection" "large language models" -site:eurekamag.com -site:researchgate.net -site:aisecurity-portal.org -site:arxiv.org | 17 December 2026; total engine/database hit count unavailable |
| Q15: Web discovery | "Spam-T5" SMS | 17 December 2026; total engine/database hit count unavailable |
| Q16: Web discovery | "SMS spam" "Llama" "Gemma" paper | 17 December 2026; total engine/database hit count unavailable |
| Q17: Scopus domain probe | site.scopus.com "SMS spam" "large language" | 17 December 2026; total engine/database hit count unavailable |
| Q18: Web of Science domain probe | site.webofscience.com "SMS" "smishing" | 17 December 2026; total engine/database hit count unavailable |
| Q19: IEEE domain probe | site.ieeexplore.ieee.org "smishing detection" "LLM" | 17 December 2026; total engine/database hit count unavailable |
| Q20: ACM domain probe | site.dl.acm.org "SMS spam" "large language" | 17 December 2026; total engine/database hit count unavailable |
| Q21: Web discovery | SMS spam transformer detection site:mdpi.com 2024 2025 2023 | 17 December 2026; total engine/database hit count unavailable |
| Q22: Web discovery | "SMS spam" "99.48" RoBERTa attention | 17 December 2026; total engine/database hit count unavailable |
| Q23: Web discovery | "SMS spam" "parallel" CNN LSTM Al-Kabbi | 17 December 2026; total engine/database hit count unavailable |
| Q24: Web discovery | "smishing" "SmiDCA" OR "SmiD" detection paper | 17 December 2026; total engine/database hit count unavailable |
| Q25: Exact title / context | "PhishAgent" phishing LLM paper | 17 December 2026; total engine/database hit count unavailable |
| Q26: Exact title / context | "PhishLLM" USENIX security 2024 | 17 December 2026; total engine/database hit count unavailable |
| Q27: Exact title / dataset | "SMS spam" "BERT and multi-graph" split 80 | 17 December 2026; total engine/database hit count unavailable |
| Q28: Exact title / metadata | "Improved detection of email and SMS spam" 2026 authors | 17 December 2026; total engine/database hit count unavailable |
| Q29: Targeted follow-up | "Fine-Tuning of Multilingual Language Models for Low-Resource Smishing Detection Using LoRA" | 17 December 2026; total engine/database hit count unavailable |
| Q30: Targeted follow-up | "Deep Learning Approaches for Multi-Class Classification of Phishing Text Messages" | 17 December 2026; total engine/database hit count unavailable |
| Q31: Targeted follow-up | "Smishing Detection Beyond English Benchmarks" | 17 December 2026; total engine/database hit count unavailable |
| Q32: Targeted follow-up | "LEGF-DST" malicious SMS full text | 17 December 2026; total engine/database hit count unavailable |
| Q33: Targeted follow-up | "Large-Scale Multilingual SMS Fraud Detection For Telecom Networks" | 17 December 2026; total engine/database hit count unavailable |
| Q34: Targeted follow-up | "Smishing Detection Beyond English Benchmarks" "3748962" | 17 December 2026; total engine/database hit count unavailable |
| Q35: Targeted follow-up | "LEGF-DST" site:techscience.com | 17 December 2026; total engine/database hit count unavailable |
| Q36: Targeted follow-up | "Smishing Detection Beyond English Benchmarks" site:arxiv.org | 17 December 2026; total engine/database hit count unavailable |
| Q37: Retrieval follow-up | "LLM FOR TELECOM FRAUD SMS ANNOTATION" pdf | 17 December 2026; total engine/database hit count unavailable |
| Q38: Retrieval follow-up | "Safe, Suspicious, or Phishing?" PDF | 17 December 2026; total engine/database hit count unavailable |
| Q39: Retrieval follow-up | "Prompt-based Adversarial Text Generation using Large Language Models" pdf | 17 December 2026; total engine/database hit count unavailable |
| Q40: Retrieval follow-up | "BantayText" scam SMS paper | 17 December 2026; total engine/database hit count unavailable |
| Q41: Retrieval follow-up | "LLMs for Explainable Few-shot Deception Detection" pdf | 17 December 2026; total engine/database hit count unavailable |
| Q42: Retrieval follow-up | "SafeLink" "Inclusive Mobile Security" pdf | 17 December 2026; total engine/database hit count unavailable |
| Q43: Retrieval follow-up | "Multi-Layer Honeypot Framework" backdoor | 17 December 2026; total engine/database hit count unavailable |
| Q44: Retrieval follow-up | "Efficient extraction and evaluation" "Dravidian" | 17 December 2026; total engine/database hit count unavailable |
| Q45: Retrieval follow-up | "Smishing Detection From a Messaging Platform View" pdf | 17 December 2026; total engine/database hit count unavailable |
| Q46: Retrieval follow-up | "LLMs for Explainable Few-shot Deception Detection" Boumber filetype:pdf | 17 December 2026; total engine/database hit count unavailable |
| Q47: Retrieval follow-up | "Prompt-based Adversarial Text Generation" Vinod Visakh | 17 December 2026; total engine/database hit count unavailable |
| Q48: Retrieval follow-up | "LLM for Telecom Fraud" "11390443" | 17 December 2026; total engine/database hit count unavailable |

### Full reports still not retrieved at cutoff

| Native rank / title | Retrieval route | Outcome |
|---|---|---|
| 2 Prompt-based Adversarial Text Generation using Large Language Models | https://ieeexplore.ieee.org/document/11332580 | Publisher returned JavaScript/robot verification; exact-title search did not establish an accessible full report; excluded from performance synthesis at this review cutoff |
| 23 Fine-Tuning of Multilingual Language Models for Low-Resource Smishing Detection Using LoRA | https://link.springer.com/chapter/10.1007/978-981-92-0071-9_8 | Publisher explicitly supplies subscription preview; full chapter not retrieved; excluded from performance synthesis at this review cutoff |
| 25 Multi-Layer Honeypot Framework for Defending Pre-Trained Language Models Against Backdoor Attacks in Classification Tasks | https://doi.org/10.1109/TIFS.2026.3744635 | Publisher/DOI access unsuccessful; metadata identifies closed-access article, no full report established; excluded from performance synthesis at this review cutoff |
| 29 Efficient extraction and evaluation of hand-crafted meta-data features for Dravidian spam SMS classification | https://link.springer.com/article/10.1007/s12530-025-09761-2 | Publisher explicitly supplies subscription preview; full methods/results not retrieved; excluded from performance synthesis at this review cutoff |
| 46 LLM FOR TELECOM FRAUD SMS ANNOTATION & CLASSIFICATION: INTEGRATING RAG AND MULTIMODAL KNOWLEDGE ENHANCEMENT | https://ieeexplore.ieee.org/document/11390443 | Publisher returned JavaScript/robot verification; author/publication lookup did not retrieve full report; excluded from performance synthesis at this review cutoff |

## S8. Exclusions and evidence-role decisions

| ID | Title | Reason for non-inclusion |
|---|---|---|
| 06 | Multilingual SMS Spam Detection with Large Language Models | Insufficient accessible primary methods/results |
| 07 | Zero-Shot Prompting for SMS Spam Detection using Large Language Models | Insufficient accessible primary methods/results |
| 09 | Detecting SMS Spam Using LLM Techniques | Insufficient accessible primary methods/results |
| 10 | Fine-Tuning LLMs to Detect SMS Spam | Insufficient accessible primary methods/results |
| 13 | LASC-MS: A language-agnostic framework for zero-shot and few-shot multilingual SMS spam classification | Insufficient accessible primary methods/results |
| 21 | Smishing Detection From a Messaging Platform View | Insufficient accessible primary methods/results |
| 23 | Smishing risk assessment using RAG and its potential for pedagogical recontextualization for cybersecurity education | Insufficient accessible primary methods/results |
| 25 | Verified-source Evidence for LLM-based Smishing Detection: A Reproducible Extension and Evaluation of SmishX | Preliminary poster, outside detection outcome, or publication-maturity concern; retained only in screening record |
| 27 | Poster: A Few-Shot Learning Method for SMS Phishing Detection and Explanation Using SLMs | Preliminary poster, outside detection outcome, or publication-maturity concern; retained only in screening record |
| 28 | Poster: Use of LLM-based Generative AI Chatbots for Smishing Attacks and Defenses | Preliminary poster, outside detection outcome, or publication-maturity concern; retained only in screening record |
| 30 | AbuseGPT: Abuse of Generative AI ChatBots to Create Smishing Campaigns | Preliminary poster, outside detection outcome, or publication-maturity concern; retained only in screening record |
| 31 | Assessing AI-Generated vs. Human-Authored Spear Phishing SMS Attacks: An Empirical Study | Preliminary poster, outside detection outcome, or publication-maturity concern; retained only in screening record |
| 34 | SpotSpam: Intention Analysis–driven SMS Spam Detection Using BERT Embeddings | Insufficient accessible primary methods/results |
| 35 | A Spam Transformer Model for SMS Spam Detection | Insufficient accessible primary methods/results |
| 55 | SMS spam detection using BERT and multi-graph convolutional networks | Publisher identity/abstract inspected; protocol appraisal insufficient for inclusion |

## S9. Reporting checklist and review limitations

The review adopts selected PRISMA 2020 transparency items and SWiM-style grouping and direction reporting. It is not labelled a fully compliant systematic review. SWiM concerns synthesis reporting; it does not replace missing search or selection methods. No independent second screener participated and no Cohen’s kappa was calculated. No disagreements between independent reviewers can therefore be reported. Rechecking an extraction within the same workflow is not independent replication.

| PRISMA item group | Where addressed / limitation |
|---|---|
| 1–2 Title/abstract | Critical-review title; abstract names design and principal limits |
| 3–4 Rationale/objectives | Background, related reviews and three research questions |
| 5 Eligibility | Methods and S8 exclusions; contextual branch explicitly separated |
| 6–7 Sources/searches | Methods and S7; exact web queries and native Web of Science 51-record reconciliation, ACM 35-result audit and IEEE 11-result probe documented; full exports and native Scopus document searching incomplete |
| 8–9 Selection/extraction | Single assisted workflow; no independent duplicate review |
| 10 Data items | S2 complete extraction; NE fields identify unestablished detail |
| 11 Bias methods | S3 domain definitions and per-study reasons |
| 12–15 Effect/synthesis/reporting bias/certainty | S5 direction table; no pooled estimate; no formal publication-bias or certainty grading |
| 16–17 Selection/study characteristics | Figure 1, S1/S2/S8; full database yield not reconstructed |
| 18–22 Bias/results/synthesis/reporting bias/certainty | S3/S5 and manuscript; formal certainty/bias-of-missing-results assessment not conducted |
| 23 Discussion | Findings, deployment, limitations and research directions |
| 24 Registration/protocol | Not registered; revised scope after feedback explicitly documented |
| 25 Support | No new grant-support claim made; institutional declaration remains author responsibility |
| 26 Competing interests | No declaration inferred on the author’s behalf |
| 27 Availability | Study CSV and supplement supplied; original code/results not independently reproduced |

### Recovered author reports, 17 December 2026

BantayText (S63) and Safe, Suspicious, or Phishing? (S64) were recovered from author-uploaded full texts after the earlier publisher-access failures. Their Web of Science decisions supersede the earlier unavailable classification. S64 was read as full-text HTML; no local PDF download is claimed. Neither report supplies an independent replication of this review.

## S10. Scope amendment

The post-feedback scope amendment added SMS comparators and six related-channel studies. Non-SMS metrics are excluded from SMS synthesis. The unregistered 53-source collection includes a corpus-origin and a human-outcome study; it is not 53 direct LLM SMS trials.

## S11. Descriptive sensitivity checks

The full display contains 19 specified contrasts from 14 records. Excluding S61 label sensitivity leaves 18 performance contrasts from 13 records. Removing preprint S32 and the two S67 contrasts leaves 15 from 11 published records. Removing the two S12 contrasts with explicit test-informed prompt selection as well leaves 13 from 10 published records. These restrictions were applied to the existing extraction; no experiments were rerun. Gains, a rounded tie, worse reasoning and a mixed accuracy/F1 result remain. No direction proportions, pooled treatment effects or significance claims are made. Unclear domains remain; published status is not a quality guarantee.

## S12. Native IEEE export reconciliation

The downloaded 11-record RIS file contains citation metadata and abstracts, not full papers. Matching by normalised title against the prior candidate register, retained studies and 50 visible Web of Science records identified five existing identities (S05, S06, S07, S16, S63) and six additional candidates. S65 was retained after full author-PDF appraisal; the remaining five lack full primary appraisal and are excluded from performance synthesis. This branch is not an exhaustive equivalent search across four databases. The raw export and enriched 11-row CSV are supplied. An export abstract alone does not establish a performance finding. After sign-in on 18 December, oldest-first sorting resolved the earlier 51/50 identity discrepancy. This does not complete equivalent searching across four databases.

### Exact IEEE follow-up discovery queries

Executed on 17 December 2026 after export reconciliation; result totals were not captured. The following strings supplement the earlier 48-query log rather than changing its historic count.

| Purpose | Exact query | Outcome |
|---|---|---|
| Author full report | "Using Large Language Models to Mitigate Human-Induced Bias" pdf | Author-hosted seven-page PDF retrieved and appraised as S65 |
| Full report discovery | "Application of Large Language Model-Based Data Augmentation in Short Text Classification" pdf | No accessible full report established in this search |
| Full report discovery | "Contrastive Evidence Retrieval-Augmented Generation for Scam Text Detection" pdf | No accessible full report established in this search |
| Full report discovery | "Performance Benchmarking of ML and DL Approaches for TextClassification" pdf | No accessible full report established in this search |

## S13. Web of Science reconciliation, 18 December 2026

After account access was restored, the unchanged Topic query still reported 51 matches; relevance-order paging exposed the earlier 50 identities. Selecting Date: oldest first exposed EAD (WOS:001356227000004), native rank 8 in that ordering. Comparison of its accession number against the saved audit established one additional identity, bringing the audit to 51 unique records. This changes the earlier 55-plus-WOS branch from 95 to 96 identities after the same ten matches; it does not reconstruct the complete global database flow. Audit sequence 51 is not asserted to be relevance rank 51.

EAD (Wang, 2024; DOI 10.7717/peerj-cs.2479) is a potentially relevant encoder/anomaly comparator using SMS and 20 Newsgroups. Publisher PDF retrieval returned HTTP 403, and PMC full-text access returned browser verification. Metadata and indexed method text were inspected; a complete primary results appraisal was not achieved. Subsequent full-report recovery established S68; the SMS-specific table and reporting conflict are now explicitly extracted. The native page supplied no full-record export control in this account view; the manual CSV is not relabelled as a publisher export. Search yields are unchanged; subsequent full-report recovery increases the retained count as recorded in S15.


## S14. Broader native searches and final extraction corrections, 18 December 2026

The unchanged S7 Boolean string was run in IEEE Xplore Search by All and ACM AllField. IEEE showed 1–60 of 60 records; no explicit year/language filter was applied. Selecting all records and Citations → RIS → Citation and Abstract produced M609_IEEE_Broad_Native_Export.ris. The companion 60-row CSV preserves every title, DOI, abstract and screening decision. These are citation records, not 60 downloaded full papers.

Nine records match retained studies S05, S08, S14, S16, S20, S59, S63, S64 and S65. Seventeen additional records concern potentially eligible SMS or mixed-channel methods, four concern related voice/dialogue/adversarial/human-training units, and two are secondary or mixed review/benchmark reports. These 23 require full appraisal and remain outside the findings. Twenty-eight records were excluded for different tasks, including healthcare messages, emergency alerts, network configuration, traffic forecasting, GPU processing, malware reporting, software mapping studies and summarization. “SMS” may mean systematic mapping study and “SMs” specialized models or streaming multiprocessors. No abstract-only performance value from an unappraised candidate enters synthesis.

ACM showed 2,067 Full-Text Collection matches, default Recency order, with records 1–50 displayed and the Boolean groups confirmed as AllField. Hardware-prefetching and GPU-inference results illustrate acronym ambiguity. This set was not fully exported, screened or deduplicated; it is excluded from selection totals. The earlier 35-record narrower ACM audit remains a separate search. Scopus Preview and the failed GISMA institution lookup are documented in S7. Completed equivalent four-database screening is therefore not claimed.

Primary text checks corrected two model-configuration fields. KorSmishing Appendix C.1 explicitly names Azure OpenAI GPT-3.5-turbo-0613, GPT-4-0613 and GPT-4o-2024-05-13. MOZ-Smishing Section 5.1 names Dolly-v2-12B, Mistral-Small-24B, Qwen2.5-14B and EuroLLM-9B; a repository revision or instruct suffix was not identified there. The S2 table and machine-readable extraction now use these names. Remaining NE values retain their defined meaning: a field was not established in this extraction, not proof that it is absent from every version of the original report.


## S15. Additional full-report recoveries, 18 December 2026

Full author-report retrieval resolved SpareLLM (S66), arXiv v1 resolved Language Models in the Loop (S67), and the primary article in PMC resolved EAD (S68). Final totals are 53 primary sources and 58 references: 28 SMS/LLM pipelines, 18 comparators/foundations, one human-outcome and six related-channel sources. Seven inspected versions are preprints. S67 is explicitly cited to its inspected 2022 version rather than assuming equivalence with the later ACM publication. The 35-row ACM audit now resolves two more prior candidates; the remaining wider candidate was subsequently resolved as an explanation-evaluation exclusion. EAD recovery reduces the WOS pending full-report list from six to five. Historical search yields are unchanged.

SpareLLM Table 3 measures reference-output agreement. Its SMS means of 99.1% at a .98 target and 91.4% at a .90 target are not ground-truth spam accuracy. Figure 3 instead evaluates cost versus label accuracy; no precise graph point was guessed in this extraction. EAD Table 4 reports SMS accuracy .94, sensitivity .98, specificity .97, precision .987 and F1 .98. Accuracy cannot fall below both sensitivity and specificity for the same binary confusion matrix; this conflict remains a high metric-consistency concern. The abstract/Table 5 F1 .95 concerns averaged other subdatasets and is not substituted for SMS F1.

### Additional executed discovery and retrieval routes

On 18 December the web queries were: “SpareLLM” paper pdf; “Language Models in the Loop” spam; and “EAD” “2479” anomalies detection pdf. SpareLLM was retrieved from the author’s saehanjo.github.io PDF; the ACM JDS PDF request returned HTTP403, so the identified arXiv 2205.02318v1 PDF was inspected instead. PMC ordinary retrieval supplied the complete EAD report even though a separate browser/search-service route showed verification. Retrieval success is attached to the actual route; it is not evidence that every earlier failed route became available.


## S16. Deduplication of captured native-search identities

The three complete captured native sets contain 146 occurrences: 51 Web of Science, 35 narrower ACM and 60 broader IEEE records. Exact normalized-title and DOI matching gives 125 distinct captured identities, removing 21 duplicate occurrences. The supplied identity ledger preserves every source search and position, matching basis and version note. Twenty-four identities are whole-proceedings containers, leaving 101 paper-level identities: 24 match retained sources and 77 are excluded or unresolved in the individual screening audits. The other 29 retained sources came from other discovery/follow-up routes; they are not added as new native hits.

This closes deduplication for the three captured sets only. The initial narrower IEEE set is retained as historical evidence rather than added again. The unscreened 2,067-record ACM broad result set, uncompleted Scopus search and unavailable raw earlier web yields are not in this ledger. Thus 125 is not the total number returned by an exhaustive multi-database search, and the historical WOS-plus-register branch is not summed with it. Different versions with the same title are identity-linked; source extraction still names the inspected version.


## S17. Extraction and exclusion verification, 18 December 2026

The verification-change CSV records each corrected field, its prior value and its primary locator. S33 uses a random 80/20 classifier split and a 225-spam evasion/validation holdout; its longitudinal corpus analysis is not a chronological held-out detection test. Clean narrated accuracy/F1 values are now extracted separately from evasion results. S15 explicitly states that its held-out test is unseen by both generator and classifier; its SMS Table 5 gives gap-to-best across retention rates, not an absolute F1 or a single baseline gain. S43 AUROC/AUPRC values have been moved out of the accuracy field; precise prompted checkpoints and SMS-specific ranking values are supplied.

The remaining narrower ACM candidate, Grounded but Misleading (An et al.; DOI 10.1609/aies.v9i1.43132), was appraised using https://arxiv.org/abs/2602.05056v2 . It examines semantic alignment of explanations on 18 email/SMS/social-media cases, with 28 complete human responses. Explanations are generated only for correctly classified risk instances. Detector macro-F1 is pooled across channels, while human ratings concern explanation quality. Neither establishes SMS-specific LLM detection accuracy. It remains relevant auxiliary research but is excluded from this review’s selected accuracy synthesis; it is not counted among the 53 retained sources. All 11 non-container records in the narrower ACM audit now have a resolved scope/appraisal decision. This does not complete the separate broad 2,067-record ACM search.


## S18. Reference metadata verification

A DOI metadata pass queried 44 DOI-bearing bibliography entries through Crossref. Twenty-five records were retrieved and their title/author identities inspected; nineteen requests returned rate-limit responses and remain unresolved in this pass. The audit CSV distinguishes these outcomes; a failed metadata request does not mean an invalid DOI. Fourteen other bibliography entries lacked a DOI in the cited inspected-version reference and were not part of this DOI pass.

The primary MDPI byline confirms the first author of S38 as Meryem Soysaldı Şahin; the compound surname and initials have been corrected in the reference, in-text citation and extraction. Its ROC AUC .9893 is recorded as AUROC. For S58, Crossref lists Zhai second, whereas the primary publisher byline and its recommended citation list Tong, Wang, Yang, Peng, Zhai, Ling. The primary author order is retained and the discrepancy recorded rather than silently replacing it with registry metadata. Metadata checks verify identity, not methodological reliability.


## S19. Bias-linked sensitivity of the displayed comparisons

This post-extraction sensitivity check links each of the 19 displayed contrasts to its study’s existing four-domain appraisal. It is not a new experiment, a validated quality score or independent adjudication. The CSV preserves every inclusion decision. S61 label-definition sensitivity is outside the intervention-performance set. Repeated contrasts within a study remain dependent.

| Restriction | Rows | Sources | Interpretation |
|---|---|---|---|
| Performance contrasts, excluding S61 label sensitivity | 18 | 13 | Descriptive starting set; heterogeneous tasks and resources |
| Exclude every contrast whose study has any H domain | 16 | 12 | Removes two S12 contrasts; U domains remain unresolved |
| Require L or N in both D2 test independence and D3 selection | 3 | 2 | S03 rounded Korean encoder match; two S42 ReCAST gains on four-class Chinese risk |
| Require L or N in all four applicable domains | 0 | 0 | No displayed contrast meets this deliberately strict reporting restriction |

The strict empty subset is not evidence that every result is false. Most D1/D3 assessments are U because original-message grouping or selection-data isolation was not established in this extraction. Under the D2/D3 restriction, the retained evidence still includes a rounded encoder tie and adaptation gains on a different Chinese task. It does not establish a general SMS LLM advantage. The original, published-only and test-informed-selection sensitivity checks in S11 are retained separately; restrictions are not combined into an invented pooled effect.

| Domain | L | U | H | N |
|---|---|---|---|---|
| D1 Original/derived-message leakage | 2 | 49 | 0 | 2 |
| D2 Held-out test independence | 23 | 26 | 3 | 1 |
| D3 Calibration/prompt/model selection | 3 | 46 | 2 | 2 |
| D4 Metric and denominator consistency | 32 | 10 | 10 | 1 |

Domain counts describe all 53 evidence-role records, including provenance/context sources; they are not 53 independent detector experiments.


## S20. Final retrieval and field-verification pass

A final primary-source check on 18 December 2026 did not recover the five outstanding full reports. Publisher subscription previews, author publication listings and verification pages are not treated as full-text appraisal. The five remain outside the retained performance synthesis; the collection remains 53 primary sources and 58 bibliography entries. The separate M609_Final_Verification.csv records each source, checked route and outcome.

Publisher records supplied missing article locators for Filali et al. (2026), Hadi et al. (2026) and the issue number for Rauf et al. (2026). The ACL record and primary PDF supplied the full AfricaNLP workshop title, DOI, place, publisher and date for Ali et al. (2025); its final author's surname is recorded as Lopes Cardoso in the publisher BibTeX. These corrections do not change the extracted outcomes or the synthesis.

The MOZ-Smishing primary PDF was rechecked: Section 5.1 specifies balanced labelled demonstrations, standardised prompts and four NVIDIA A10 cards; Table 2 distinguishes Portuguese/English prompt conditions and class/macro-F1. This verifies the setup description, not an exact checkpoint revision or independent example/test separation. Missing fields are not filled from assumptions.

The broad ACM set, Scopus document searching and independent second screening remain incomplete. This verification pass does not resolve those limits or establish exhaustive database coverage.
