Once TEES has been setup with _configure.py_ and if the models have been installed, events and relations can be predicted. Assuming the preprocessing tools have also been installed, unparsed text can be used as input. To predict events/relations with TEES, _classify.py_ is used. The program takes several arguments, and the mandatory ones are the following:

| Argument | Description |
|:-----------|:-----------|
| input | The input data, which can be an interaction XML file, a txt ASCII file or an archive of BioNLP Shared Task documents |
| model | The TEES model file. This can be either a user-built file, or one of the default models provided with TEES |
| output | The stem of the output files |

| Model | Shared Task | Description | Devel F-score | Test F-score |
|:-----------|:-----------|:-----------|:-----------|:-----------|
| GE | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [GENIA Event Extraction](https://sites.google.com/site/bionlpst/home/genia-event-extraction-genia) | 55.20 / 52.81 / 38.01 *** | 52.57 / ? / 28.12 *** |
| EPI | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Epigenetics and Post-translational Modifications](https://sites.google.com/site/bionlpst/home/epigenetics-and-post-translational-modifications) | ? | ? |
| ID | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Infectious Diseases](https://sites.google.com/site/bionlpst/home/infectious-diseases) | ? | ? |
| BB | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Bacteria Biotopes](https://sites.google.com/site/bionlpst/home/bacteria-biotopes) | 35.84 | ? ** |
| BI | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Bacteria Gene Interactions](https://sites.google.com/site/bionlpst/home/bacteria-gene-interactions) | 77.24 | ? ** |
| CO | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Protein/Gene Coreference](https://sites.google.com/site/bionlpst/home/protein-gene-coreference-task) | ? | ? ** |
| REL | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Entity Relations](https://sites.google.com/site/bionlpst/home/entity-relations) | ? | ? ** |
| REN | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Bacteria Gene Renaming](https://sites.google.com/site/bionlpst/home/bacteria-gene-renaming-rename) | 85.04 | ? ** |
| GE09 | [BioNLP'09](http://www.nactem.ac.uk/tsujii/GENIA/SharedTask/) | [GENIA Event Extraction](http://www.nactem.ac.uk/tsujii/GENIA/SharedTask/detail.shtml) | ? | ? |
| DDI | [DDI'11](http://labda.inf.uc3m.es/DDIExtraction2011/) | [Drug-drug Interactions](http://labda.inf.uc3m.es/DDIExtraction2011/dataset.html) | ? | ? |

** Most BioNLP'11 hidden test set online evaluation services are currently down for server relocation, so test model performance cannot be measured