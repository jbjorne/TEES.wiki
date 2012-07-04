Training TEES is done with the program _train.py_, and produces a model file which can be used with _classify.py_ to predict events/relations. Training TEES requires a corpus, divided into a training (train), parameter optimization (devel) and performance testing (test) set. The simplest way to train TEES is to use one of the included corpora. For example, if we wanted to train a model for the GE corpus, we could do it with the following command:

`python train.py -t GE -u -m -o OUTDIR -c REMOTE`

In the command, the -t (task) switch defines the GE corpus. Using the task switch allows train.py to use a many predefined values suitable for that known corpus. All of these values can also be overridden with the command line parameters, but using a defined task is an easy way of getting started with building your own model. 

Two things you need to decide when training, is whether you want the system to be trained for unmerging (-u) and modifier detection (-m). These are relevant only if you are using an event detector, the default, as opposed to a relation detector. The unmerging switch (-u) needs to be used whenever your corpus has events that have a trigger word (as opposed to simple pairwise relations). The modifier switch (-m) means the model will be trained to detect _speculation_ and _negation_, provided these attributes are annotated for your training events.

You always need to define an outdir parameter (-o). This is the directory that train.py will use for its intermediate files, and here you can also find the "log.txt" which records the whole training process. If the model file switches (--develModel and --testModel) are undefined, they will also appear in the output directory.

Finally, the remove connection switch (-c) allows you to send the time-consuming SVM parameter optimization search to your cluster, enabling fast parallel processing. Remote connections are introduced in the following section.

# Stepwise processing and templates