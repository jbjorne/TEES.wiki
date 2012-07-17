# TEES event extraction process
# TEES event extraction process

[[TEES-process.png|align=center|width=500px]]
Figure 1. TEES event extraction proceeds in a pipeline of external components and TEES modules. The processing steps are linked together by the _interaction XML_ file format. If TEES is used to process completely unannotated text, the _Preprocessor_ uses a number of external tools to detect protein names and parse the sentences (A-C). The result is an interaction XML file comparable to the shared task corpora provided with TEES. An _Event Detector_ can then be used to first detect trigger words such as verbs (D), followed by detection of the interactions (E), after which complex events need to be constructed in the unmerging step (F), and modifiers such as negation and speculation can be detected (G). The result is a set of events in the _interaction XML_ format, which can be further converted to the BioNLP Shared Task flat-file format (H), or used as is.

The central concept in how TEES does event and relation extraction is a graph representation for both syntactic and semantic information. The parse tree is graph where the _tokens_ are nodes and _dependencies_ are edges. Events or relations form a graph where named entities and event triggers are _entity_ nodes and relations and event arguments are _interaction_ edges.

TEES has no intrinsic concept of an event. A relation is a single interaction edge between two entity nodes. An event is simply the entity node denoting the trigger word and the set of its outgoing interaction edges. With this approach, both relation and event extraction, including all the varied BioNLP Shared Task domains, can be represented with a simple graph of word nodes and interaction edges. This annotation, as well as parses and other data, are stored in the interaction XML format.

# Interaction XML

```xml
<corpus source="GENIA">
  <document id="GENIA.d0">
    <sentence charOffset="0-168" id="GENIA.d0.s0" origId="10089566.s0" text="Involvement of adenylate cyclase and p70(S6)-kinase activation in IL-10 up-regulation in human monocytes by gp41 envelope protein of human immunodeficiency virus type 1.">
      <entity charOffset="37-50" headOffset="37-39" id="GENIA.d0.s0.e0" isName="True" negation="False" origId="10089566.T1" speculation="False" text="p70(S6)-kinase" type="Protein" />
      <interaction directed="True" e1="GENIA.d0.s0.e1" e2="GENIA.d0.s0.e4" id="GENIA.d0.s0.i0" origId="10089566.E1.0" type="Theme" />
      <sentenceanalyses>
        <tokenizations>
          <tokenization tokenizer="McClosky">
            <token POS="NN" charOffset="0-10" id="clt_1" text="Involvement" />
 	</tokenizations>
        <parses>
          <parse parser="McClosky" tokenizer="McClosky">
            <dependency id="clp_1" t1="clt_4" t2="clt_3" type="nn" />
	  </parse>
	</parses>
      </sentenceanalyses>
    </sentence>
  </document>
</corpus>
```

# Training, Classification and Models

The interface of TEES is similar to many popular machine learning tools, with a _training program_, that produces a _model file_, and a _classification program_ that uses the model file to predict events in unlabeled text. Using the training and classification programs will be explained in their own sections.

The model file is simply a zip-archive (or uncompressed directory), containing all the information required to classify unlabeled text. It can be accessed using the Model-class, through which files and name/value pairs can be added or removed. The model file is used to store the parameters for the individual TEES components, the machine learning models produced by SVMs and the class and feature id numbers required to build new examples to be classified with an existing SVM model.

TEES provides precomputed models for all the BioNLP'11, BioNLP'09 and DDI Shared Task corpora. These models come in pairs, with a _devel_ model using the training set for learning and the devel set for parameter optimization, and a _test_ model, using both training and devel sets for learning and the parameters from the _devel_ model. A _devel_ model is used when adapting TEES for a new task, with the _test_ model left for determining the final performance of the system on a usually hidden test set. When TEES is used for text mining, the _test_ model should be used, as it has been trained on a larger set of data.

The following table lists the models provided with TEES 2.0. They can be used with classify.py, with the -m parameter, with the optional suffix "-devel" or "-test". Performance may vary slightly depending on the environment (e.g. 32 vs 64 bit) in which the program is used.

| Model | Shared Task | Description | Devel F-score | Test F-score |
|:-----------|:-----------|:-----------|:-----------|:-----------|
| GE | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [GENIA Event Extraction](https://sites.google.com/site/bionlpst/home/genia-event-extraction-genia) | 55.20 / 52.81 / 38.01 *** | 52.57 / ? / 28.12 *** |
| EPI | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Epigenetics and Post-translational Modifications](https://sites.google.com/site/bionlpst/home/epigenetics-and-post-translational-modifications) | ? | ? |
| ID | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Infectious Diseases](https://sites.google.com/site/bionlpst/home/infectious-diseases) | ? | ? |
| BB | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Bacteria Biotopes](https://sites.google.com/site/bionlpst/home/bacteria-biotopes) | 35.84 | ? ** |
| BI | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Bacteria Gene Interactions](https://sites.google.com/site/bionlpst/home/bacteria-gene-interactions) | 77.24 | ? ** |
| CO | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Protein/Gene Coreference](https://sites.google.com/site/bionlpst/home/protein-gene-coreference-task) | ? | ? ** |
| REL | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Entity Relations](https://sites.google.com/site/bionlpst/home/entity-relations) | ? | ? ** |
| REN | [BioNLP'11](https://sites.google.com/site/bionlpst/) | [Bacteria Gene Renaming](https://sites.google.com/site/bionlpst/home/bacteria-gene-renaming-rename) | 85.04 | ? ** |
| GE09 | [BioNLP'09](http://www.nactem.ac.uk/tsujii/GENIA/SharedTask/) | [GENIA Event Extraction](http://www.nactem.ac.uk/tsujii/GENIA/SharedTask/detail.shtml) | ? | ? |
| DDI | [DDI'11](http://labda.inf.uc3m.es/DDIExtraction2011/) | [Drug-drug Interactions](http://labda.inf.uc3m.es/DDIExtraction2011/dataset.html) | ? | ? |

** Most BioNLP'11 hidden test set online evaluation services are currently down for server relocation, so test model performance cannot be measured

*** GENIA results are _Approximate Span/Approximate Recursive_ criterion F-scores for tasks 1/2/3. The task 2 _Approximate Span/Approximate Recursive_ F-score, used in the Shared Task, is not provided by the current online evaluation system and is thus unavailable for the test set.

# Log Files

Most TEES programs save all on-screen output into a log file, to help keep a record of experiments done. These log files are usually named as "*log.txt". When a log file already exists, the default behaviour of TEES is to append to it, so when re-running an experiment, the latest record is at the end of the file. 

TEES logging is based on the StreamModifier class, which wraps Python's stdout and stderr streams. This allows saving also the output of external programs run as subprocesses. The most important TEES programs that write logs are train and classify. Logging can be turned off by passing None as the log-argument of these programs/functions and more detailed control of logging is available via the functions in the Utils.Stream module. 

# Parameter Sets

Many TEES components, such as the ExampleBuilder classes, have a great number of parameters that define their behaviour. In order to keep the number of method and command line arguments manageable, as well as provide consistent parameter validation, these components take some arguments as _parameter sets_. These parameter sets are processed with the Utils.Parameters module, and can be passed as parameter/value dictionaries or strings. When giving parameters as strings (such as when using the command line interface) the following format is used:

`parameter1:parameter2=value:parameter4=value1,value2:parameter5`

Parameters are separated by colon signs ":", if a parameter has a value it is defined with an equal sign "=" and multiple values are separated with a comma ",". For some cases, if only a single parameter is defined, the parameter name can be omitted, and only a value or list of values given.

For example, for classifier parameters given to _train.py_, `value` and `value1,value2` are equal to `c=value` and `c=value1,value2`.