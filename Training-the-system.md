To retrain the system, create a JSON file containing the wanted configuration and then lunch the training.

## JSON configuration file
To train the system, it is required to a JSON configuration file such this one:

```json
{
  "train_csv": "/datasets/LucasLibrary/lucas_dataset_train.csv",
  "val_csv": "/datasets/LucasLibrary/lucas_dataset_val.csv",
  "test_csv": "/datasets/LucasLibrary/lucas_dataset_test.csv",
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

The parameters for managing data are:
* **train_csv** / **val_csv** / **test_csv** respectively the train, validation and test CSV files of LUCAS dataset
* **fmin** / **fmax** respectively the minimum and the maximum band used in the experiment. If not specified, use all
* **src_prefix** the prefix used in the columns of the bands, e.g. if the cols of the bands are spc.400, spc.400.5, specify 'spc.'
* **tgt_vars** a list containing the soil variables that you want to estimate
* **insz** the wanted length of the input spectrum. If none, it will use the original dimension. If specified, the signal will be interpolated to match that dimension.


The parameters for configurating the network are:
* **minsz** the network will be set so that the feature maps are reduced through convolutive layers until that dimension. Then fully connected layer will perform the prediction
* **powf** the power of 2 indicating the number of filters in the first convolutive layer. The following layers will double the number
* **max_powf** used to set a limit at the number of filters used in convolutive layers. 2^maxpowf is the maximum number of filters
* **nbsr** stands for 'number of blocks at same resolution'. Indicates if, for each size, add convolutive blocks that do not change the size. If 0, only downsampling convolutive layers will be used
* **leak** if > 0, uses LeakyReLU with a leak of that value. Otherwise it will use ReLUs
* **use_batchnorm** weather to use batch normalization or not
* **batch_momentum** for setting the momentum of the batch normalization.

The final architecture will have $N_b$ convolutive blocks:

$N_b = \left \lfloor log_2 \frac{insz}{minsz} \right \rfloor$


The parameters for the training routine are:
* **batch_size** for setting the size of the batch
* **learning_rate** is the learning rate
* **weight_decay** for ADAM's weight decay
* **loss** the loss used during training. It can be l1 or l2, which correspond respectively to MAE and MSE without square root
* **val** the metric used for chosing the best model.


## Launch the training
Once the JSON file has been set, it is possible to start the training with the command:

```bash
python train_from_json.py --json <JSON_FILE> --outdir <OUTPUT>
```

To continue the training, add the flag _--resume_from_checkpoint_ followed by the model.