# TEES event extraction process
# TEES event extraction process

[[TEES-process.png|align=center|width=500px]]
Figure 1. TEES event extraction proceeds in a pipeline of external components and TEES modules. The processing steps are linked together by the _interaction XML_ file format. If TEES is used to process completely unannotated text, the _Preprocessor_ uses a number of external tools to detect protein names and parse the sentences (A-C). The result is an interaction XML file comparable to the shared task corpora provided with TEES. An _Event Detector_ can then be used to first detect trigger words such as verbs (D), followed by detection of the interactions (E), after which complex events need to be constructed in the unmerging step (F), and modifiers such as negation and speculation can be detected (G). The result is a set of events in the _interaction XML_ format, which can be further converted to the BioNLP Shared Task flat-file format (H), or used as is.

# Training, Classification and Models

The interface of TEES is similar to many popular machine learning tools, with a _training program_, that produces a _model file_, and a _classification program_ that uses the model file to predict events in unlabeled text. Using the training and classification programs will be explained in their own sections.

The model file is simply a zip-archive (or uncompressed directory), containing all the information required to classify unlabeled text. It can be accessed using the Model-class, through which files and name/value pairs can be added or removed. The model file is used to store the parameters for the individual TEES components, the machine learning models produced by SVMs and the class and feature id numbers required to build new examples to be classified with an existing SVM model.

TEES provides precomputed models for all the BioNLP'11, BioNLP'09 and DDI Shared Task corpora. These models come in pairs, with a _devel_ model built on the training data, using the devel set for parameter optimization, and a _test_ model, using both training and development sets for learning, with parameters defined in the _devel_ model. When developing or optimizing a model, you use the _devel_ model, evaluating performance against the development set. For measuring the final performance of a system, the _test_ model is used to classify the usually hidden test set. When TEES is used for text mining, not development of a model, the _test_ model, which has been trained on a larger set of data, should be used.

| Model | Corpus | Devel F-score | Test F-score |
|:-----------|:-----------|:-----------|:-----------|
| GE | GENIA 2011 | ? | ? |