Biomedical event extraction  refers to the automatic detection of molecular interactions from research articles. Events can accurately represent complex statements, e.g. the sentence “Protein A causes protein B to bind protein C” produces the event CAUSE(A, BIND(B, C)). Such formal structures can be processed with computational methods, allowing large-scale analysis of the literature, as well as applications such as pathway construction.

[[event-example.png|width=700px|align=center]]

# TEES event extraction process

TEES event extraction proceeds in a pipeline of external components and TEES modules. The processing steps are linked together by the _interaction XML_ file format.

[[TEES-process.png|align=center|width=500px]]

Figure 1. TEES pipeline. If TEES is used to process completely unannotated text, the _Preprocessor_ uses a number of external tools to detect protein names and parse the sentences (A-C). The result is an interaction XML file comparable to the shared task corpora provided with TEES. An _Event Detector_ can then be used to first detect trigger words such as verbs (D), followed by detection of the interactions (E), after which complex events need to be constructed in the unmerging step (F), and modifiers such as negation and speculation can be detected (G). The result is a set of events in the _interaction XML_ format, which can be further converted to the BioNLP Shared Task flat-file format (H), or used as is.

The central concept in how TEES does event and relation extraction is a graph representation for both syntactic and semantic information. The parse tree is graph where the _tokens_ are nodes and _dependencies_ are edges. Events or relations form a graph where named entities and event triggers are _entity_ nodes and relations and event arguments are _interaction_ edges.

TEES has no intrinsic concept of an event. A relation is a single interaction edge between two entity nodes. An event is simply the entity node denoting the trigger word and the set of its outgoing interaction edges. With this approach, both relation and event extraction, including all the varied BioNLP Shared Task domains, can be represented with a simple graph of word nodes and interaction edges. This annotation, as well as parses and other data, are stored in the interaction XML format.

# Interaction XML

Interaction XML is the file format TEES uses for event and relation extraction. In a sense, interaction XML is the interface of TEES, as all TEES components read and write it. Customized processing pipelines can thus be made from components that are linked by only a shared file format, and TEES can be linked to larger NLP pipelines by converting to and from this interaction XML representation. Below is an example of an interaction XML file, containing one document from the BioNLP'11 GENIA development set.

```xml
<corpus source="GE">
  <document id="GE.d6">
    <sentence charOffset="0-33" id="GE.d6.s0" tail="&#10;" text="BMP-6 induces upregulation of Id1">
      <entity charOffset="0-5" headOffset="0-5" id="GE.d6.s0.e0" isName="True" origId="PMC-1134658-06-Results-05.T1" origOffset="0-5" text="BMP-6" type="Protein" />
      <entity charOffset="30-33" headOffset="30-33" id="GE.d6.s0.e1" isName="True" origId="PMC-1134658-06-Results-05.T2" origOffset="30-33" text="Id1" type="Protein" />
      <entity charOffset="6-13" headOffset="6-13" id="GE.d6.s0.e28" isName="False" origId="PMC-1134658-06-Results-05.T29" origOffset="6-13" text="induces" type="Positive_regulation" />
      <entity charOffset="14-26" headOffset="14-26" id="GE.d6.s0.e29" isName="False" origId="PMC-1134658-06-Results-05.T30" origOffset="14-26" text="upregulation" type="Positive_regulation" />
      <interaction directed="True" e1="GE.d6.s0.e28" e2="GE.d6.s0.e29" id="GE.d6.s0.i0" origId="PMC-1134658-06-Results-05.E1.0" type="Theme" />
      <interaction directed="True" e1="GE.d6.s0.e28" e2="GE.d6.s0.e0" id="GE.d6.s0.i1" origId="PMC-1134658-06-Results-05.E1.1" type="Cause" />
      <interaction directed="True" e1="GE.d6.s0.e29" e2="GE.d6.s0.e1" id="GE.d6.s0.i2" origId="PMC-1134658-06-Results-05.E2.0" type="Theme" />
      <analyses>
        <tokenization ProteinNameSplitter="True" source="BioNLP&apos;11" tokenizer="McCC">
          <token POS="NN" charOffset="0-5" headScore="1" id="st_0" text="BMP-6" />
          <token POS="VBZ" charOffset="6-13" headScore="1" id="st_1" text="induces" />
          <token POS="NN" charOffset="14-26" headScore="1" id="st_2" text="upregulation" />
          <token POS="IN" charOffset="27-29" headScore="0" id="st_3" text="of" />
          <token POS="NN" charOffset="30-33" headScore="1" id="st_4" text="Id1" />
        </tokenization>
        <parse ProteinNameSplitter="True" parser="McCC" pennstring="(S1 (S (NP (NN BMP-6)) (VP (VBZ induces) (NP (NP (NN upregulation)) (PP (IN of) (NP (NN Id1)))))))" source="BioNLP&apos;11" stanford="ok" tokenizer="McCC">
          <dependency id="sd_0" t1="st_1" t2="st_0" type="nsubj" />
          <dependency id="sd_1" t1="st_1" t2="st_2" type="dobj" />
          <dependency id="sd_2" t1="st_2" t2="st_4" type="prep_of" />
          <phrase begin="0" charOffset="0-5" end="0" id="bp_0" type="NP" />
          <phrase begin="0" charOffset="0-33" end="4" id="bp_1" type="S" />
          <phrase begin="0" charOffset="0-33" end="4" id="bp_2" type="S1" />
          <phrase begin="1" charOffset="6-33" end="4" id="bp_3" type="VP" />
          <phrase begin="2" charOffset="14-26" end="2" id="bp_4" type="NP" />
          <phrase begin="2" charOffset="14-33" end="4" id="bp_5" type="NP" />
          <phrase begin="3" charOffset="27-33" end="4" id="bp_6" type="PP" />
          <phrase begin="4" charOffset="30-33" end="4" id="bp_7" type="NP" />
        </parse>
      </analyses>
    </sentence>
  </document>
</corpus>
```
The root node of each interaction XML file is a corpus element. A corpus consists of documents, which can represent spans of text such as abstracts. Interactions can exist between words in a document, but cannot cross document boundaries. The text of the document is divided into a number of sentences, which contain the entities and interactions that make up relations or events. The example sentence here contains two events, implicitly defined by the trigger entities and their outgoing edges, the first event consisting of the entity GE.d6.s0.e28 and its outgoing edges GE.d6.s0.i0 and GE.d6.s0.i1, and the second of the entity GE.d6.s0.e29 and its outgoing edge GE.d6.s0.i2.

Each sentence can contain an analyses-element which stores supporting information for event/relation extraction, such as automatically generated parses. Most elements have an id-attribute which should be unique for that element within its scope. TEES generates nested hierarchical ids which allow e.g. grepping of the XML document for specific items of interest. For users already familiar with interaction XML, the main change in TEES 2.0 is that for character offsets the end of the span is the index immediately after its last character, a common convention in programming languages such as Python and Java (in earlier versions of TEES the end of the span was the index of the last character in the span).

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

Parameters are separated by colon signs ":", if a parameter has a value it is defined with an equal sign "=" and multiple values are separated with a comma ",". For some cases, if only a single parameter is defined, the parameter name can be omitted, and only a value or list of values given. For example, for classifier parameters given to _train.py_, `value` and `value1,value2` are equal to `c=value` and `c=value1,value2`.