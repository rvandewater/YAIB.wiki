# Adding deep learning models
It is relatively straightforward to add new models to YAIB however firstly a few things have to be cleared up
* Does the model expect the data in a certain format ?
* Do you want to manually define the model or use an already existing library ?
## Model expects data in a certain format 
In this case changes need to be made to the data/loader.py file to make sure the data loader returns the data in the correct format.
This can be done by creating a class that inherits from PredictionDataset and edit the get_item method.
``` {#code:dataset frame="single" style="pycharm" caption="\\textit{Example custom dataset definition}" label="code: dataset" columns="fullflexible"}
@gin.configurable("PredictionDatasetTFT")
class PredictionDatasetTFT(PredictionDataset):
 def __init__(self, *args, ram_cache: bool = True, **kwargs):
        super().__init__(*args, ram_cache=True, **kwargs)

def __getitem__(self, idx: int) -> Tuple[Tensor, Tensor, Tensor]:
        """Function to sample from the data split of choice. Used for TFT.
        The data needs to be given to the model in the following order 
        [static categorical,static contious,known catergorical,known continous, observed categorical, observed continous,target ,id]
```
Then you would need to check models/wrapper.py mainly the step_fn method to make sure the data is correctly transferred to device.
The final change here would be make sure in models/train.py the correct dataset class is being called.
 
## Manually defined model 
In case you want to define blocks that will be used to build the model.
Firstly you need to add the blocks to models/layers.py 
``` {#code:building blocks frame="single" style="pycharm" caption="\\textit{Example building block}" label="code: layers" columns="fullflexible"}
class StaticCovariateEncoder(nn.Module):
    """
    Network to produce 4 contexts vectors to enrich static variables
    Vriable selection Network --> GRNs
    """

    def __init__(self, num_static_vars, hidden, dropout):
        super().__init__()
        self.vsn = VariableSelectionNetwork(hidden, dropout, num_static_vars)
        self.context_grns = nn.ModuleList([GRN(hidden, hidden, dropout=dropout) for _ in range(4)])

    def forward(self, x: Tensor) -> Tuple[Tensor, Tensor, Tensor, Tensor]:
        variable_ctx, sparse_weights = self.vsn(x)

        # Context vectors:
        # variable selection context
        # enrichment context
        # state_c context
        # state_h context
        cs, ce, ch, cc = [m(variable_ctx) for m in self.context_grns]

        return cs, ce, ch, cc
```
## Defining the model 
The next step is to either use the building blocks defined in layers.py or an already existing library to add the model in models/dl models.py like the example here 

``` {#code:dl-model-definition frame="single" style="pycharm" caption="\\textit{Example DL model definition}" label="code:dl-model-definition" columns="fullflexible"}
class TFTpytorch(DLPredictionWrapper):

    supported_run_modes = [RunMode.classification, RunMode.regression]

    def __init__(self, dataset, hidden, dropout, n_heads, dropout_att, lr, optimizer, num_classes, *args, **kwargs):
        super().__init__(lr=lr, optimizer=optimizer, *args, **kwargs)
        self.model = TemporalFusionTransformer.from_dataset(
            dataset=dataset)

        self.logit = nn.Linear(7, num_classes)

   
    def forward(self, x):
        out = self.model(x)
        pred = self.logit(out["prediction"])
        return pred
```