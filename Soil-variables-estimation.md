The two configurations described in the paper can be used to predict the soil variables.

## Multi-varible prediction
It is possible to predict all variables at once. To do so, use the model in the folder _models/MV/all.ckpt_:

```bash
python Experiment.py --test --checkpoint models/MV/all.ckpt --test_csv <PATH_TO_CSV>
```

Please replace <PATH_TO_CSV> with the path of the CSV file containing the LUCAS test samples.

## Single-varible prediction
The folder _models/SV_ contains the models needed to perform single variable prediction.

```bash
python Experiment.py --test --checkpoint models/SV/<VARIABLE_MODEL>.ckpt --test_csv <PATH_TO_CSV>
```

Please replace _<VARIABLE_MODEL>_ with the name of the variable you wish to estimate. The available variables are _CaCO3_, _clay_, _K_, _OC_, _pH.in.CaCl2_, _sand_, _CEC_, _coarse_, _N_, _P_, _pH.in.H2O_ and _silt_.

## Dense predictions (map generation)
To obtain dense predictions, it is required to specify the map for which you want to interpolate the values.

For the paper, we used the file __NUTS_RG_01M_2021_4326.shp__ obtained (from this page)[https://ec.europa.eu/eurostat/web/gisco/geodata/reference-data/administrative-units-statistical-units/nuts]
