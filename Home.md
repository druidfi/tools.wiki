## Project specific make targets

You can create mk files to folder `tools/make/project` and they will be included automatically.

## Changing target prerequisites

There are some specific command chains which can be altered or replaced.

E.g. `make fresh` is actually something like `make this and-that and-also-this`

## Override variables

You can do override variables without touching core files by editing `tools/make/override.mk`. This file exists only in your project.