To retrain the system, create a JSON file containing the wanted configuration and then lunch the training.

## JSON configuration file
To train the system, it is required to a JSON configuration file such this one:

```json
{
  "train_csv": "/home/flavio/datasets/LucasLibrary/prisma/lucas_dataset_train.csv",
  "val_csv": "/home/flavio/datasets/LucasLibrary/prisma/lucas_dataset_val.csv",
  "test_csv": "/home/flavio/datasets/LucasLibrary/prisma/lucas_dataset_test.csv",
  "fmin": 400,
  "fmax": 2500,
  "src_prefix": "spc.",
  "tgt_vars": [
    "coarse",
    "clay",
    "silt",
    "sand",
    "pH.in.CaCl2",
    "pH.in.H2O",
    "OC",
    "CaCO3",
    "N",
    "P",
    "K",
    "CEC"
  ],
  "num_workers": 8,
  "insz": 512,
  "minsz": 4,
  "powf": 4,
  "max_powf": 7,
  "nsbr": 1,
  "leak": 0.2,
  "use_batchnorm": true,
  "batch_momentum": 0.01,
  "batch_size": 5000,
  "learning_rate": 0.0001,
  "weight_decay": 0.01,
  "loss": "l1",
  "val": "r2"
}
```

The parameters are:
* **train_csv** / **val_csv** / **test_csv** respectively the train, validation and test CSV files of LUCAS dataset.
* **fmin** / **fmax** respectively the minimum and the maximum band used in the experiment. If not specified, use all
* **src_prefix** the prefix used in the columns of the bands, e.g. if the cols of the bands are spc.400, spc.400.5, specify 'spc.'
```


## Launch the training
Once the JSON file has been set, it is possible to start the training with the command:

```bash
python train_from_json.py --json <JSON_FILE> --outdir <OUTPUT>
```

To continue the training, add the flag _--resume_from_checkpoint_ followed by the model.