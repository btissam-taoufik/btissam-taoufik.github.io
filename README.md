<p align="center">
  <img src="assets/banner.svg" alt="Btissam Taoufik — Data Science student, University of Milano-Bicocca" width="100%">
</p>

<p align="center">
  <a href="https://btissam-taoufik.github.io"><img src="https://img.shields.io/badge/Portfolio-btissam--taoufik.github.io-2f5bff?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/btissam-taoufik"><img src="https://img.shields.io/badge/LinkedIn-btissam--taoufik-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

### Hi, I'm Btissam

I'm a **Data Science** student at the University of Milano-Bicocca, with a BSc in **Statistics and Economics** from the same university.

I work where **language models meet clinical text**. For my bachelor's thesis, built during an internship at **Pedianet**, I opened up the embeddings of a clinical language model on 65,000+ real pediatric records and turned its hidden features into topics a person can read, with everything running on local machines to keep the data private.

I still think like a statistician: look hard at the data first, pick a method for a reason, and say plainly what the results can and cannot show.

---

### Bachelor's thesis · Internship at Pedianet

**Disentanglement analysis of embeddings computed on clinical records** · supervisor Prof. Mirko Cesarini

ClinicalBERT embeddings of 90,240 text chunks → 3,072 sparse-autoencoder features → 100 clinical topics, evaluated with an adapted NPMI coherence and an intruder test. A human evaluator spotted the odd label out in **63%** of topics and a local LLM in **47%**, against **17%** by chance.
Tools: ClinicalBERT, PRISMA sparse autoencoder, GLiNER2 (anonymisation), k-means, NMF, Ollama (Qwen2.5, Gemma 3). *Data under confidentiality, no public code.*

---

### Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/btissam-taoufik/medical-specialty-classification"><img src="https://btissam-taoufik.github.io/assets/medical-svm-confusion.webp" alt="Confusion matrix of the linear SVM"></a>
<h4><a href="https://github.com/btissam-taoufik/medical-specialty-classification">Medical Specialty Classification</a></h4>
Reads a clinical transcript and predicts which specialty wrote it. Leakage-free TF-IDF, 7 models from LASSO to SVM, surrogate-tree explainability.
<br><br>
<b>91.9%</b> test accuracy · <b>0.989</b> macro AUC
</td>
<td width="50%" valign="top">
<a href="https://github.com/btissam-taoufik/emotional-monitoring-mixture-models"><img src="https://btissam-taoufik.github.io/assets/emotion-decision-surfaces.webp" alt="Decision regions of four discriminant models"></a>
<h4><a href="https://github.com/btissam-taoufik/emotional-monitoring-mixture-models">Emotional Monitoring with Mixture Models</a></h4>
Groups and classifies emotional states from biosensor signals with PCA, Gaussian mixtures, EDDA, MDA and a mixture of experts.
<br><br>
<b>14</b> covariance models compared · <b>10,000</b> validation splits
</td>
</tr>
</table>

---

### Toolbox

<p>
  <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/R%20Markdown-2f5bff?style=flat-square&logo=rstudioide&logoColor=white" alt="R Markdown">
  <img src="https://img.shields.io/badge/tidyverse-1a162d?style=flat-square" alt="tidyverse">
  <img src="https://img.shields.io/badge/ggplot2-ff5a5f?style=flat-square" alt="ggplot2">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

| Area | What I use |
|---|---|
| Clinical NLP | ClinicalBERT embeddings, sparse autoencoders, NER (GLiNER2), topic modeling, local LLMs with Ollama |
| Machine learning | glmnet (Ridge, LASSO), randomForest, e1071 (SVM, Naive Bayes), rpart, caret, pROC |
| Statistics | PCA, mclust, Rmixmod (EDDA, MDA), flexmix, hierarchical clustering, k-means |
| Text and visualization | tm, tidytext, widyr, visNetwork, highcharter |

---

### Right now

- Studying for my MSc in Data Science
- Adding new projects here as I go
