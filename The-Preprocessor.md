Most event and relation extraction approaches, TEES included, rely on automated syntactic analyses such as parsing and named entity recognition. Before TEES can be used to detect relations and events in sentences, the named entities between which relations can exist must be detected, and the text must be syntactically parsed to generate a dependency parse from which features are built for relation and event argument detection.

All of these steps are handled by the TEES Preprocessor. The Preprocessor is run automatically as part of the classify.py and train.py programs, so in basic event extraction use cases you don't need to directly interact with the Preprocessor. However, the Preprocessor can also be used separately, to produce customized analyses for corpora to be used with TEES or even a completely different text mining tool. As with all TEES components, the Preprocessor produces its output in the shared [Interaction XML](https://github.com/jbjorne/TEES/wiki/Interaction-XML) file format.

The Preprocessor is located at Detectors/Preprocessor.py. It defines a pipeline that consists (by default) of the following steps.

| Step | Description |
|:-----------|:-----------|
| CONVERT | The mandatory first step for processing the input. The input can be either a text file or an Interaction XML file. |
| SPLIT-SENTENCES | The 'text' attribute of 'document' elements is divided into individual 'sentence' elements using the GENIA Sentence Splitter.