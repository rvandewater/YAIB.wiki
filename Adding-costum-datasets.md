Users can supply their own datasets in a specific format. Alternatively, some minor modifications to the codebase are necessary in other cases.

Adding a new dataset type can be easily done by providing it in a `.gin`
task definition file, see [the task definition for binary classification](https://github.com/rvandewater/YAIB/blob/development/configs/tasks/BinaryClassification.gin). Note, however, that any datasets formatted in the default way do not require any changes to be
used by YAIB. By
default, we have chosen to work with the Apache
parquet file format, which is a modern,
open-source column-oriented format that does not require a lot of
storage due to efficient data compression. We separate the data into
three separate files: `DYNAMIC`, `STATIC`, and `OUTCOME`; this is
defined for dynamic variables (that change during the stay), constant
parameters, and the prediction task label respectively. Our [cohort
definition code](https://github.com/rvandewater/YAIB-cohorts) produces
the files exactly in this format. Furthermore, we see the concept of
`roles` with the definition of the `vars` dictionary. These roles are
assigned as defined in [ReciPys](https://github.com/rvandewater/ReciPys), the preprocessing package developed
alongside YAIB.
The `GROUP` variable defines which internal dataset variable should be
used to "group by" for, e.g., aggregating patient vital signs. The
`SEQUENCE` variable defines the sequential dimension of the dataset (in
the common case, time). The other keys in this dictionary define the
feature columns and outcome variables to be used for prediction.
