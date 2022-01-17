[Research group on Language Technology for Accessibility at the university of zurich](https://www.cl.uzh.ch/en/texttechnologies/research/accessibility.html)
- most of the related papers we found so far stem from this group

[Rios et al (2021) - A New Dataset and Efficient Baselines for Document-level Text Simplification in German](https://www.zora.uzh.ch/id/eprint/209007/)
- Presents three datasets
  - self-collected from 20min.ch
  - Austrian Press Agency corpus by Säuberli et al. (2020)
  - a corpus from [capito](https://www.capito.eu/), no reference given on how to obtain
- Metrics used for evaluation of dataset:
  - BLEU
  - rougeL
  - SARI
  - _"Lastly, automatic evaluation with metrics such as rougeL, BLEU, and SARI do not provide sufficient insights. To get more accurate feedback and better understand issues specific to simplification, we plan to conduct an evaluation with professional translators."_

[Battisti et al. (2020) - A Corpus for Automatic Readability Assessment and Text Simplification of German](https://www.zora.uzh.ch/id/eprint/192839/)
- Extends Klaper et al (2013) dataset
- Meta data ideas
- Possibility for automated linguistic annotations
- may provide script to download the dataset
- States alignment methods

[Säuberli et al (2020) - Benchmarking Data-driven Automatic Text Simplification for German](https://www.zora.uzh.ch/id/eprint/188569/)
- trains autoencoders on simple german corpi
- same allignment methods as Battisti et al (2020)
- ideas for automated text simplification
- Introduction of the Austria Press Agency (APA) corpus
- Metrics
  - BLEU
  - SARI

[Klaper et al (2013) - Building a GermanSimple German Parallel Corpus for Automatic Text Simplification](https://aclanthology.org/W13-2902.pdf)
- Build a simple german corpus by crawling websites
- Corpus not available online

[Coster et al (2011) - Simple English Wikipedia: A New Text Simplification Task](https://www.researchgate.net/publication/220874254_Simple_English_Wikipedia_A_New_Text_Simplification_Task)
- As title says it built a corpus from the simple english wikipedia
- Referenced by many

[Alva-Manchego et al (2019) - EASSE Easier Automatic Sentence Simplification Evaluation](https://aclanthology.org/D19-3009.pdf)
- provides Python package for evaluation
- [author's github](https://github.com/feralvam/easse)

[Pillutla et al (2021) - MAUVE Measuring the Gap Between Neural Text and Human Text using Divergence Frontiers](https://openreview.net/pdf?id=Tqx7nJp7PR)

## Sentence Alignment Algorithms

[Sultan et al (2014) - Back to Basics for Monolingual Alignment: Exploiting Word Similarity and Contextual Evidence](https://www.mitpressjournals.org/doi/pdf/10.1162/tacl_a_00178)
- Uses different levels of alignment
- For word similarity: Paraphrase Database is used (http://paraphrase.org/#/download), which also exists for German.
- Uses dependency-based and contextual mapping, which (quite heavily) use English Grammar as mapping rules. This would not apply to German.
- When dropping categories to align by, results are still really good

[Huang et al (2014) - A Keyword-based Monolingual Sentence Aligner in Text Simplification](https://aclanthology.org/Y14-1062.pdf)
- Use word keyness (importance of a word in a sentence/article)
  - Use TF*IDF (quite easy to compute) and PageRank (Not as easy, but possible to implement)
- seems generally quite complicated on first glance

[Barzilay and Elhadad (2003) - Sentence Alignment for Monolingual Comparable Corpora](https://aclanthology.org/W03-1004/)
- Algorithm used in Klaper et al, didn't work well
- Cluster sentences and learn mappings between clusters

[Nelken and Shieber (2006) - Towards Robust Context-Sensitive Sentence Alignment for Monolingual Corpora](https://aclanthology.org/E06-1021.pdf)
- Also use TF*IDF and dynamic programming approach
- Take into account global alignment
  - "Nevertheless, we expect sentence ordering can provide important clues for monolingual alignment, bearing in mind two main differences from the bilingual case. First, as can be expected by the ADM value, there are many gaps in the alignment. Second, there can be large segments that diverge from the linear order predicted by a global alignment" (165)

[Kajiwara and Komachi (2016) - Building a Monolingual Parallel Corpus for Text Simplification Using Sentence Similarity Based on Alignment between Word Embeddings](https://aclanthology.org/C16-1109.pdf)
- Propose 4 different alignment methods based on word embeddings
  - Average alignment (Average similarities (cosine) between all pairs of words)
  - Maximum alignment (Maximal similarities to a word of the other sentence)
  - Hungarian alignment (Bipartite graph from sentences, find maximum one-to-one matching - can be solved with Hungarian algorithm)
  - Word mover's distance (Euclidean distance in word embeddings, details in Kusner et al., 2015)

[Paetzold et al (2017) - MASSAlign: Alignment and Annotation of Comparable Documents](http://aclanthology.lst.uni-saarland.de/I17-3001.pdf)
- Python 2 library for sentence alignment
- Use TF*IDF score and vicinity-driven approach, i.e., uses hierarchical information.
- Unsupervised, can be customized by changing the similarity measure (word embeddings?)
- Apparently, only 1-1 matchings between sentences possible

[Štajner et al (2018) - CATS: A Tool for Customized Alignment of Text Simplification Corpora](https://aclanthology.org/L18-1615)
- tested on Spanish and English (positive point as most are designed solely for English)
- allow for three different similarity measures for sentences:
  - Character n-gram with log TF*IDF weighting (completely language independent)
  - continuous skip-gram model (Mikolov et al., 2013), needs word embeddings
  - Continuous Word Alignment-based Similarity Analysis (CWASA) model (Franco-Salvador et al., 2016), also needs word embeddings, apparently more appropriate for longer texts

[Jiang et al (2020) - Neural CRF Model for Sentence Alignment in Text Simplification](https://arxiv.org/pdf/2005.02324)
- use Conditional Random Field (CRF) to align sentences.
- use BERT to measure similarity between sentences; from first sight, it looks as if this method is also applicable for other similarity measures
- uses hierarchical information, allows for 1-to-n matchings
- use quite a lot of Transformer and CNN architectures that might require a lot of training


Honorable mentions:
- Hwang et al, Greedy Structural WikNet (GSWN) (needs English Wiktionary, therefore not language independent)
- Bott and Saggion, HMM-based algorithm (assumes that every simple sentence has a corresponding complex sentence, and that order of information is preserved)

## Not directly related
[Paper on stemming German words](https://refubium.fu-berlin.de/bitstream/handle/fub188/18405/tr-b-99-16.pdf)