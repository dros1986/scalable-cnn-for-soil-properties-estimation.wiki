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

Please replace _<VARIABLE_MODEL>_ with the name of the variable you wish to estimate. The available variables are CaCO3, clay, K, OC, pH.in.CaCl2, sand, CEC, coarse, N, P, pH.in.H2O and silt.

