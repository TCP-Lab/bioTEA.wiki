BioTEA has a global options `YAML` file. It can be used to override some generic options not related to the analysis proper.

BioTEA looks in the following places for such a file:
- `$HOME/.bioTEA/config.yaml`
- `$HOME/.bioTEA/config.yml`
- `$HOME/.config/bioTEA/config.yaml`
- `$HOME/.config/bioTEA/config.yml`

The files lower in this list override the ones above.

## Available options:
Currently, bioTEA has these global options:
- `log_folder`: Where the bioTEA generic log file is stored. Defaults to `$HOME/.bioTEA/logs/"`.

More options may come in the future.