To retrain the system, create a JSON file containing the wanted configuration and then lunch the training.

## JSON configuration file

## Launch the training
Once the JSON file has been set, it is possible to start the training with the command:

```bash
python train_from_json.py --json <JSON_FILE> --outdir <OUTPUT>
```

To continue the training, add the flag _--resume_from_checkpoint_ followed by the model.