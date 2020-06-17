# Premade Configuration 1 - Pythia8 in CMSSW

Let us analyze the [test_WToMuNu.py](https://github.com/SPRACE/hlt-phase2/blob/master/test_WToMuNu.py) premade configuration. The first thing you will notice is that it is written in Python. In general, it is interesting to write configuration files in a full-fledged programming language, as it brings a lot of baked-in features in: arithmetic, logic statements, loops, string operations...

The first line:

`import FWCore.ParameterSet.Config as cms`

