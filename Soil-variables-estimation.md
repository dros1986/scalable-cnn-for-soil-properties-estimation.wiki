The two configurations described in the paper can be used to predict the soil variables.

## Multi-varible prediction
It is possible to predict all variables at once. To do so, use the model in the folder _models/MV/all.ckpt_:

```bash
python Experiment.py --test --checkpoint models/MV/all.ckpt --test_csv <PATH_TO_CSV>
```

Please replace <PATH_TO_CSV> with the path of the CSV file containing the LUCAS test samples.