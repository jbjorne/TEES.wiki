This page describes how to start using the [Keras](https://keras.io/) deep learning library with TEES. For more information please see the publication "Biomedical Event Extraction Using Convolutional Neural Networks and
Dependency Parsing" (to appear) and the [supplementary material](https://b2share.eudat.eu/records/bee50aa63b0b404da9c76b29de4d8653).

# Installation

The Keras based Detector classes are currently available in the latest TEES development branch. To get started, update your local copy of TEES to use this branch.

## Installing Keras

Keras models are specific for certain program versions, and although they can work with other versions, it's safer to use the exact Keras version for which a model was trained. You can install the version of Keras used by TEES with a command like:

`pip install keras==2.0.8`

## Installing Word Vectors

The TEES CNN system relies on the biomedical word2vec embeddings dataset by [Pyysalo et al.](http://bio.nlplab.org/pdf/pyysalo13literature.pdf). Please download the required [word2vec file](http://evexdb.org/pmresources/vec-space-models/wikipedia-pubmed-and-PMC-w2v.bin). Note that this is a very large file, so downloading may take a while. After you have downloaded the file, add the required local settings variable using the TEES configuration program:

`python configure.py --key W2VFILE --value /path/to/wikipedia-pubmed-and-PMC-w2v.bin`

Alternatively, you can manually add to your TEES local settings file the required variable:

`W2VFILE = '/path/to/wikipedia-pubmed-and-PMC-w2v.bin'`

# Classifying with Pre-trained TEES Keras CNN models

Download the model(s) you want to use from the [B2Share record](https://b2share.eudat.eu/records/bee50aa63b0b404da9c76b29de4d8653). Classification with these models works the same as with all other TEES models. To classify e.g. the GE09 development set with the corresponding CNN model, use the command:

`python classify.py -m /path/to/GE09-single.zip -i GE09-devel -o [OUTSTEM]`

Please note that the "*-mixed_ensemble" models cannot be used to classify the development set, as their component models have been trained on a randomly redivided sets of corpus training and development set documents.

# Citing

If you use the TEES CNN version, please cite the following publication:

```
@InProceedings{bjorne18event,
  author={Bj{\"o}rne, Jari and Salakoski, Tapio},
  title={Biomedical Event Extraction Using Convolutional Neural Networks and Dependency Parsing},
  booktitle={BioNLP 2018},
  year={2018},
  publisher={Association for Computational Linguistics},
  location={Melbourne, Australia},
  note={To appear}
}
```

Please also cite all the resources you use via TEES, e.g. the word2vec embeddings dataset by [Pyysalo et al.](http://bio.nlplab.org/pdf/pyysalo13literature.pdf).