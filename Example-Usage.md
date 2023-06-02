Example: training a mortality prediction LSTM model

![*Experiment definition schematic.* The fundamental experiment
configuration of the benchmark contains three basic elements, (1) the
dataset, (2) the prediction task, and (3) the model and (list of)
hyperparameters. Each element can be combined in different ways.
Additionally, we provide an interface for the extension of each element
(Datasets & Preprocessing, Prediction Tasks, Models & Hyperparameters)
in the process. Provided is an example of an experiment configuration:
predicting Sepsis on MIMIC [@thoralSharingICUPatient2021] with an
LSTM [@hochreiterLongShortTermMemory1997]
model.](figures/mimic_lstm_flow.svg){#fig:yaib_schematic width="80%"}

We demonstrate the complete process of training a
[lstm]{acronym-label="lstm" acronym-form="singular+full"} model to
predict sepsis on the MIMIC-III demo dataset with
[yaib]{acronym-label="yaib" acronym-form="singular+abbrv"}. This is
shown schematically in
[\[fig:yaib_schematic\]](#fig:yaib_schematic){reference-type="autoref"
reference="fig:yaib_schematic"}.

``` {#code:task-definition .python frame="single" float="h" style="pycharm" language="Python" caption="\\textit{Example configuration for a task definition configuration.} We identify 4 main categories: the prediction type (classification or regression), the deep learning loss, the dataset variables, and preprocessing settings, and the cross-validation settings. Note that the dataset is fully configurable here." label="code:task-definition" columns="fullflexible" basicstyle="\\ttfamily\\tiny"}
import icu_benchmarks.data.preprocess
import icu_benchmarks.data.loader
import icu_benchmarks.models.wrappers
import icu_benchmarks.models.encoders

# CLASSIFICATION
NUM_CLASSES = 2
HORIZON = 24

train_common.weight = "balanced"

# DEEP LEARNING
DLWrapper.loss = @cross_entropy

# DATASET AND PREPROCESSING
preprocess.file_names = {
    "DYNAMIC": "dyn.parquet",
    "OUTCOME": "outc.parquet",
    "STATIC": "sta.parquet",
}

vars = {
    "GROUP": "stay_id",
    "LABEL": "label",
    "SEQUENCE": "time",
    "DYNAMIC": ["alb", "alp", "alt", "ast", "be", "bicar", "bili",
       "bili_dir", "bnd", "bun", "ca", "cai", "ck", "ckmb", "cl", "crea",
       "crp", "dbp", "fgn", "fio2", "glu", "hgb", "hr", "inr_pt", "k", "lact",
       "lymph", "map", "mch", "mchc", "mcv", "methb", "mg", "na", "neut",
       "o2sat", "pco2", "ph", "phos", "plt", "po2", "ptt", "resp", "sbp",
       "temp", "tnt", "urine", "wbc"],
    "STATIC": ["age", "sex", "height", "weight"],
}

preprocess.vars = %vars
default_preprocessor.vars = %vars

Dataset.vars = %vars

# CROSS VALIDATION

execute_repeated_cv.cv_repetitions = 5
execute_repeated_cv.cv_folds = 5
```

In
[\[code:task-definition\]](#code:task-definition){reference-type="autoref"
reference="code:task-definition"}, the basic task setup for mortality
prediction after 24 hours is shown. We define the dataset files, by
default split into 3 parquet files with the corresponding names. The
listing describes three dataset components: dynamic data, outcome
definitions, and static data. Below, one sees the variables and
different \"roles\" assigned to concrete strings (see
[\[subsec:new_dataset\]](#subsec:new_dataset){reference-type="autoref"
reference="subsec:new_dataset"} for detail). In this listing, we also
pass the vars to the preprocessing. Finally, we see the definition of
the cross validation folds and iterations.

``` {#code:lstm-gin .python frame="single" float="h" style="pycharm" language="Python" caption="\\textit{Example configuration for hyperparameters of LSTM.} Tunable hyperparameter ranges can be floating points, integers, and categorical values." columns="fullflexible" label="code:lstm-gin" basicstyle="\\ttfamily\\tiny"}
import gin.torch.external_configurables
import icu_benchmarks.models.wrappers
import icu_benchmarks.models.encoders

default_preprocessor.generate_features = False

# Train params
train_common.model = @DLWrapper()

DLWrapper.encoder = @LSTMNet()
DLWrapper.optimizer_fn = @Adam
DLWrapper.train.epochs = 1000
DLWrapper.train.batch_size = 64
DLWrapper.train.patience = 10
DLWrapper.train.min_delta = 1e-4

# Optimizer params
optimizer/hyperparameter.class_to_tune = @Adam
optimizer/hyperparameter.weight_decay = 1e-6
optimizer/hyperparameter.lr = (1e-5, 3e-4)

# Encoder params
model/hyperparameter.class_to_tune = @LSTMNet
model/hyperparameter.num_classes = %NUM_CLASSES
model/hyperparameter.hidden_dim = (32, 256, "log-uniform", 2)
model/hyperparameter.layer_dim = (1, 3)

# Hyperparamter tuning
tune_hyperparameters.scopes = ["model", "optimizer"]
tune_hyperparameters.n_initial_points = 5
tune_hyperparameters.n_calls = 30
tune_hyperparameters.folds_to_tune_on = 2
```

In [\[code:lstm-gin\]](#code:lstm-gin){reference-type="autoref"
reference="code:lstm-gin"} we see the configuration for the
[lstm]{acronym-label="lstm" acronym-form="singular+abbrv"}. We first
define the generating features from dynamic data (relevant for
traditional ml). Then we bind the LSTM model with a gin flag. After
this, the hyperparameters are specified. The optimizer and encoder
parameters are then specified. Note that we can specify ranges of
hyperparameters to be tuned by the hyperparameter optimizer. Settings
for this can be found in the bottom cluster of code.

``` {#code:run-benchmark .bash frame="single" language="bash" float="h" caption="\\textit{Running YAIB.} We train the LSTM model on the MIMIC demo dataset for the Mortality24 task." label="code:run-benchmark" columns="fullflexible" basicstyle="\\ttfamily\\tiny"}
#!
(~\textcolor{blue}{icu-benchmarks} ~) train \
    -d demo_data/mortality24/mimic_demo \
    -n mimic_demo \
    -t BinaryClassification \
    -tn Mortality24 \
    -m LSTM \
    -gc \
    -lc \
    -s 2222 \
    -l ../yaib_logs/ \
    --tune
    
```

[\[code:run-benchmark\]](#code:run-benchmark){reference-type="autoref"
reference="code:run-benchmark"} shows training our LSTM model on the
`mimic_demo` dataset (included in our repository).