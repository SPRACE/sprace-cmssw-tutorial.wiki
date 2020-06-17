# Premade Configuration 1 - Pythia8 in CMSSW

Let us analyze the [test_WToMuNu.py](https://github.com/SPRACE/hlt-phase2/blob/master/test_WToMuNu.py) premade configuration. The first thing you will notice is that it is written in Python. In general, it is interesting to write configuration files in a full-fledged programming language, as it brings a lot of baked-in features in: arithmetic, logic statements, loops, string operations...

The first line:

`import FWCore.ParameterSet.Config as cms`

brings in the Python types created by CMS to help in the CMSSW configuration.

The **process** is the root node of the configuration. You have to create it and give it a name.

`process = cms.Process("TEST")`

What events are we going to process? If we are going to generate new simulated events, we can start from empty events. Let us create an "EmptySource"

`process.source = cms.Source("EmptySource")`

The process already starts with some attributes. Let us set some of those:

    process.maxEvents = cms.untracked.PSet(input=cms.untracked.int32(100))

    process.options = cms.untracked.PSet(wantSummary=cms.untracked.bool(True))

that tell us that we want to have at most 100 events as input for this processing, and we want a summary of the processing in the end.

This block

    process.RandomNumberGeneratorService = cms.Service(
        "RandomNumberGeneratorService",
        generator=cms.PSet(
            engineName=cms.untracked.string("HepJamesRandom"),
            initialSeed=cms.untracked.uint32(123456789),
        ),
    )

configures a **Service** that will furnish random numbers using a given engine "HepJamesRandom", with seed 123456789 to any module called `generator` that asks for it. The generator is, of course, a plugin which calls Pythia8 internally.

```
lalala
```



