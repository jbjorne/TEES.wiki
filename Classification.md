Once TEES has been setup with _configure.py_ and if the models have been installed, events and relations can be predicted. Assuming the preprocessing tools have also been installed, unparsed text can be used as input. To predict events/relations with TEES, _classify.py_ is used. The program takes several arguments, and the mandatory ones are the following:

| Argument | Description |
|:-----------|:-----------|
| -i, --input | The input data, which can be an interaction XML file, a txt ASCII file or an archive of BioNLP Shared Task documents |
| -m, --model | The TEES model file. This can be either a user-built file, or one of the default models provided with TEES |
| -o, --output | The stem of the output files |

Classification is very simple with a builtin model. To predict events corresponding to the BioNLP'11 GENIA task for some text, classify.py would be called with the following arguments

`python classify.py -i INPUT -m GE -o OUTPUT`

where "GE" refers to the builtin "GE-test" model. TEES will try to determine if preprocessing is needed, and if it is, will use the preprocessing pipeline to prepare the required analyses for GE-type event extraction. The output will consist of several files, being usually at least a log file "OUTPUT-log.txt" and an interaction XML file "OUTPUT-pred.xml.gz". If preprocessing was needed, there is also a preprocessor output file "OUTPUT-preprocessed.xml.gz" and if the model is for one of the BioNLP Shared Tasks, a Shared Task format file "OUTPUT-events.tar.gz".

Normally preprocessing is disable only when classifying a built-in corpus file. If your input is already parsed (or whatever the model file requires) preprocessing can be omitted with the argument

`--omitSteps PREPROCESS`

The classification program also has a demonstration mode where a single abstract from PubMed can be dynamically downloaded and classified as input. If an integer is passed as the _input_ argument, _classify.py_ attempts to download and classify an article abstract with that PubMed id.

# Models

The following table lists the models provided with TEES 2.0. They can be used with classify.py, with the -m parameter, with the optional suffix "-devel" or "-test". Performance may vary slightly depending on the environment (e.g. 32 vs 64 bit) in which the program is used.

| Model | Shared Task | Description | Devel F-score | Test F-score |
|:-----------|:-----------|:-----------|:-----------|:-----------|
| GE | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [GENIA Event Extraction](https://sites.google.com/site/bionlpst/home/genia-event-extraction-genia) | 55.20 / 52.81 / 38.01 (b) | 52.57 / ? / 28.12 (b) |
| EPI | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Epigenetics and Post-translational Modifications](https://sites.google.com/site/bionlpst/home/epigenetics-and-post-translational-modifications) | ? | ? |
| ID | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Infectious Diseases](https://sites.google.com/site/bionlpst/home/infectious-diseases) | ? | ? |
| BB | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Bacteria Biotopes](https://sites.google.com/site/bionlpst/home/bacteria-biotopes) | 35.84 | ? (a) |
| BI (c) | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Bacteria Gene Interactions](https://sites.google.com/site/bionlpst/home/bacteria-gene-interactions) | 77.24 | ? (a) |
| CO | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Protein/Gene Coreference](https://sites.google.com/site/bionlpst/home/protein-gene-coreference-task) | ? | ? (a) |
| REL | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Entity Relations](https://sites.google.com/site/bionlpst/home/entity-relations) | ? | ? (a) |
| REN | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Bacteria Gene Renaming](https://sites.google.com/site/bionlpst/home/bacteria-gene-renaming-rename) | 85.04 | ? (a) |
| GE09 | [BioNLP'09](http://www.nactem.ac.uk/tsujii/GENIA/SharedTask/) | [GENIA Event Extraction](http://www.nactem.ac.uk/tsujii/GENIA/SharedTask/detail.shtml) | ? | ? |
| DDI (c) | [DDI'11](http://labda.inf.uc3m.es/DDIExtraction2011/) | [Drug-drug Interactions](http://labda.inf.uc3m.es/DDIExtraction2011/dataset.html) | ? | ? |

(a) Most BioNLP'11 hidden test set online evaluation services are currently down for server relocation, so test model performance cannot be measured

(b) GENIA results are _Approximate Span/Approximate Recursive_ criterion F-scores for tasks 1/2/3. The task 2 _Approximate Span/Approximate Recursive_ F-score, used in the Shared Task, is not provided by the current online evaluation system and is thus unavailable for the test set.

(c) In the DDI and BI tasks named entities given in the shared task included entity types other than "Protein" that cannot be detected with BANNER. For these tasks there are included experimental DDI-FULL and BI-FULL models which enable DDI and BI relations to be extracted from unannotated text.

# Batch Processing