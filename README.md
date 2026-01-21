# codeless
This codebase is for playing around with codeless implementations of a dummy research project.

The research project in question will do the following:

1. Pull some electricity demand data from the [GridLive](https://api.gridlive.shef.ac.uk/docs) API
2. Train an autoregressive model to predict future demand
3. Perform inference on some unseen data and plot in a dashboard


## Quick Start

Pass the following prompt to your coding agent:

```
Implement the codeless library in [LANGUAGE].

1. Read SPEC.md for complete behavior specification
2. Parse tests.yaml and generate a test file
3. Run tests until all pass
4. Place implementation in [LOCATION]

All tests.yaml test cases must pass. See SPEC.md "Testing" section
for test generation examples.
```