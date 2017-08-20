# Running UM Forecast from an `atmanl` file with `FASTRUN=true`

## Changes to `gl_um_fcst` app config

1. Set the environment variable, `FASTRUN=true`. Or if an optional app config file for the key, `fastrun` is available then use that key.

2. Switch off the updating of soil moisture

## Modifying STASH Control

Using `rose config-edit` following changes to STASH control was made:

