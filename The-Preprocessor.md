Most event and relation extraction approaches, TEES included, rely on automated syntactic analyses such as parsing and named entity recognition. Before TEES can be used to detect relations and events in sentences, the named entities between which relations can exist must be detected, and the text must be syntactically parsed to generate a dependency parse from which features are built for relation and event argument detection.

All of these steps are handled by the TEES Preprocessor. The Preprocessor is run automatically as part of the classify.py and train.py programs, so in basic event extraction use cases you don't need to directly interact with the Preprocessor. However, the Preprocessor can also be used separately, to produce customized analyses for corpora to be used with TEES or even a completely different text mining tool. As with all TEES components, the Preprocessor produces its output in the shared [Interaction XML](https://github.com/jbjorne/TEES/wiki/Interaction-XML) file format.

The Preprocessor is located at Detectors/Preprocessor.py. It defines a pipeline that consists (by default) of the following steps:

1. **CONVERT**: The mandatory first step for processing the input. The input can be either a text file or an Interaction XML file (with various levels of preprocessing already done). For demonstration purposes a PubMed abstract can be preprocessed by giving its id number as the input. 
1. **SPLIT-SENTENCES**: The 'text' attribute of 'document' elements is divided into individual 'sentence' elements using the [GENIA Sentence Splitter](http://www.nactem.ac.uk/y-matsu/geniass/).
1. **NER**: Protein and gene named entities are detected using the [BANNER Named Entity Recognizer](http://banner.sourceforge.net/).
1. **BLLIP_BIO_CONST**: Constituency parsing is performed using the [BLLIP parser together with the McClosky biomodel](http://bllip.cs.brown.edu/resources.shtml) to generate Penn syntactic parse trees.
1. **STANFORD_CONVERT_DEP**: The Penn parse trees are converted into typed dependencies using the converter option of the [Stanford parser](http://nlp.stanford.edu/software/lex-parser.shtml).
1. **SPLIT-NAMES**: Some tokenizers do not fully separate all biomedical entities. For example the token "p50/p65" contains two named entites, and the token "GATA3-binding" contains a named entity and an event trigger. The protein name splitter (Utils/ProteinNameSplitter) is used to divide such tokens.
1. **FIND-HEADS**: Named entities can consist of multiple tokens (such as "human caspase 8") but in the TEES format, each named entity node must be connected to a single _head token_. The head tokens are detected with a heuristic method (Utils/FindHeads) based on the dependency parse structure.

# Running the Preprocessor

The various programs used in the Preprocessor pipeline are installed with the configure.py program. After configuration is done, the Preprocessor is used automatically via classify.py or train.py, but can also be called directly. To run the default biomedical preprocessing pipeline for a single PubMed abstract, the following code can be used:

`python classify.py -m GE11 -i 9668063 -o [OUTPUT]`

The PubMed abstract will be downloaded and processed with the preprocessing pipeline to split the text into sentences (with the GENIA Sentence Splitter), detect named entities (with BANNER) and parse the text (with BLLIP Parser using David McClosky's biomodel followed by conversion to the Stanford dependency format). The output file is stored in the [Interaction XML](https://github.com/jbjorne/TEES/wiki/Interaction-XML) format.

The input can be also given as a text file or an Interaction XML file. If an Interaction XML file is used for the entire preprocessing pipeline, it should consist of only 'document' elements which have no nested elements and the text of the document stored in the 'text' attribute.

# Customizing the Preprocessor

If the Preprocessor is run separately, it is usually done in order to remove some preprocessing steps, perhaps in order to perform these outside the TEES preprocessing pipeline. [TEES stepwise processing rules](https://github.com/jbjorne/TEES/wiki/Training#stepwise-processing) can be used to omit one or more processing steps. For example, if we wanted to just parse the input corpus but do no named entity recognition (and thus also not needing to do head token detection) the following command could be used:

`python classify.py -m GE11 -i [INPUT] -o [OUTPUT] --omitSteps NER,FIND-HEADS`

# Customizing Parsing

** NOTE: This feature is currently available only in the 'development' branch of TEES **

The TEES Preprocessor uses on the BLLIP and Stanford parsers for syntactic parsing.
