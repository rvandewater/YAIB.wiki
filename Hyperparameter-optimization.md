In the snipper below we see the configuration for the LSTM model. We first
define the generating features from dynamic data (relevant for
traditional ml). Then we bind the LSTM model with a gin flag. After
this, the hyperparameters are specified. The optimizer and encoder
parameters are then specified. Note that we can specify ranges of
hyperparameters to be tuned by the hyperparameter optimizer. Settings
for this can be found in the bottom cluster of code.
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

