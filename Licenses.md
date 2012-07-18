TEES is a free and open source program licensed under the [GNU General Public License](http://www.gnu.org/copyleft/gpl.html). TEES integrates also a small number of external libraries, compatible with GPL terms, mostly included at Utils/Libraries. Information on their authors and licenses is in their Python source code files. If TEES is used in a publication, the following article should be cited.

```
@InProceedings{bjorne-salakoski:2011:BioNLP-ST,
  author    = {Bj\"{o}rne, Jari  and  Salakoski, Tapio},
  title     = {Generalizing Biomedical Event Extraction},
  booktitle = {Proceedings of BioNLP Shared Task 2011 Workshop},
  month     = {June},
  year      = {2011},
  address   = {Portland, Oregon, USA},
  publisher = {Association for Computational Linguistics},
  pages     = {183--191},
  url       = {http://www.aclweb.org/anthology/W11-1828}
}
```

TEES uses several external components, and when using TEES their licensing terms need to be also considered. This page gives some guidelines on the conditions on using these external programs, but you should always check their authors' pages for the detailed terms!

# Corpora

The BioNLP'11, BioNLP'09 and DDI'11 corpora are generally free for scientific use, but both their source text and annotations have certain specific terms. The BioNLP corpus licenses are included in the data directory where TEES installs the corpora. For more information on using these corpora, the relevant shared task pages should be consulted. It is also important to cite the relevant papers when using these corpora.

| Shared Task | Home Page |
|:-----------|:-----------|
| BioNLP'11 | [https://sites.google.com/site/bionlpst/](https://sites.google.com/site/bionlpst/) |
| BioNLP'09 | [http://www.nactem.ac.uk/tsujii/GENIA/SharedTask/](http://www.nactem.ac.uk/tsujii/GENIA/SharedTask/) |
| DDI'11 | [http://labda.inf.uc3m.es/DDIExtraction2011/](http://labda.inf.uc3m.es/DDIExtraction2011/) |

# External Programs

The external programs TEES uses are generally free for scientific use, provided they are properly cited.

| Program | TEES Usage | License |
|:-----------|:-----------|:-----------|
| [SVM-multiclass](svmlight.joachims.org/svm_multiclass.html) | classification and training | Non-commercial use only. Cannot be redistributed |
| [GENIA Sentence Splitter](http://www.nactem.ac.uk/y-matsu/geniass/) | preprocessing | Non-commercial use only |
| [BANNER](http://banner.sourceforge.net/) | preprocessing | [Common Public License 1.0](http://www.opensource.org/licenses/cpl1.0.php) |
| [BLLIP Parser and David McClosky's biomodel](http://bllip.cs.brown.edu/resources.shtml) | preprocessing | See [readme](https://github.com/BLLIP/bllip-parser) |
| [Stanford Parser](http://nlp.stanford.edu/software/lex-parser.shtml) | preprocessing | [GNU General Public License](http://www.gnu.org/licenses/gpl-2.0.html) (v2 or later). Commercial licensing available |
| [NLTK](http://nltk.org/) | WordNet for BB task | [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0) |

# Resources

On some tasks TEES uses datasets providing contextual information on the biological domain as additional training data. Some of these datasets, or resources derived from them, are downloaded and used as machine learning features when training models for these tasks. If working on these tasks, more information about these resources can be found on their webpages.

| Resource | TEES task | License |
|:-----------|:-----------|:-----------|
| [DrugBank XML](http://www.drugbank.ca/downloads/) | DDI | Non-commercial use only | 
| [WordNet](http://wordnet.princeton.edu/wordnet/) | BB | [WordNet 3.0 license](http://wordnet.princeton.edu/wordnet/license/) |
| [LPSN List of Prokaryotic names with Standing in Nomenclature](http://www.bacterio.cict.fr/) | BB | non-commercial use |
| [UniProt bacsu](http://www.uniprot.org/docs/bacsu) | REN | [Creative Commons Attribution-NoDerivs](http://www.uniprot.org/help/license) |
| [SubtiWiki](http://subtiwiki.uni-goettingen.de/wiki/index.php/Main_Page) | REN | Community Wiki |