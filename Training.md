Training TEES is done with the program _train.py_, and produces a model file which can be used with _classify.py_ to predict events/relations. Training TEES requires a corpus, divided into a training (train), parameter optimization (devel) and performance testing (test) set. The simplest way to train TEES is to use one of the included corpora. For example, if we wanted to train a model for the GE corpus, we could do it with the following command:

`python train.py -t GE -u -m -o OUTDIR -c REMOTE`

In the command, the -t (task) switch defines the GE corpus. Using the task switch allows train.py to use a many predefined values suitable for that known corpus. All of these values can also be overridden with the command line parameters, but using a defined task is an easy way of getting started with building your own model. 

Two things you need to decide when training, is whether you want the system to be trained for unmerging (-u) and modifier detection (-m). These are relevant only if you are using an event detector, the default, as opposed to a relation detector. The unmerging switch (-u) needs to be used whenever your corpus has events that have a trigger word (as opposed to simple pairwise relations). The modifier switch (-m) means the model will be trained to detect _speculation_ and _negation_, provided these attributes are annotated for your training events.

You always need to define an outdir parameter (-o). This is the directory that train.py will use for its intermediate files, and here you can also find the "log.txt" which records the whole training process. If the model file switches (--develModel and --testModel) are undefined, they will also appear in the output directory.

Finally, the remove connection switch (-c) allows you to send the time-consuming SVM parameter optimization search to your cluster, enabling fast parallel processing. Remote connections are introduced in the following section.

# Remote Connections

If the remote connection is not set when training, all the SVM models are trained on the local machine, which can be a very time consuming process. If you have access to a cluster computer, using a remote connection can save a lot of time.

If you are running train.py within the cluster environment, all you need to do to use parallel processing, is to define your job scheduler type with the -c switch. Supported values are "SLURM", "PBS" and "LSF", referring to those job scheduling systems.

Occasionally you might want to run the actual training process on your local computer, but still use the cluster for fast parallel training of the SVMs. This can be useful for example if your cluster environment doesn't support Python, meaning you can't run most of TEES there. To make such a remote connection, you have to define a remote connection. For example, you might give the train.py the following -c (connection) parameter:

`-c type=SLURM:account=me@my.cluster:workdir=/workdir/me:settings=/home/me/TEESLocalSettings.py`

Here, as previously, the connection type "SLURM" is used. In addition, the address of the remote machine is defined with the "account" parameter. Passwordless SSH login (with keys) must be enabled for TEES to be able to use a remote connection. The "workdir" parameter defines the remote working directory, where TEES will mirror your local training output directory for the relevant files. 

Finally, the _TEES settings file_, which defines the SVM-executable locations etc, must be defined in the remote connection, as the "settings" parameter. You have probably defined your local settings file with TEES_SETTINGS on your local computer, but this is a different file, the one for your remote cluster machine.

A remote connection like this is quite a lot to type every time you run train.py, so you can save it into your local _TEES settings file_. Just define a new variable, e.g.:

`MY_CLUSTER = "SLURM:account=me@my.cluster:workdir=/workdir/me:settings=/home/me/TEESLocalSettings.py"`

Now, whenever you give the remote connection switch -c the value "MY_CLUSTER", TEES will read the remote connection parameters from the local settings file.

# Stepwise processing and templates