Let us analyze the [test_WToMuNu.py](https://github.com/SPRACE/hlt-phase2/blob/master/test_WToMuNu.py) premade configuration. The first thing you will notice is that it is written in Python. In general, it is interesting to write configuration files in a full-fledged programming language, as it brings a lot of baked-in features in: arithmetic, logic statements, loops, string operations...

The first line:

`import FWCore.ParameterSet.Config as cms`

brings in the Python types created by CMS to help in the CMSSW configuration.

The **process** is the root node of the configuration. You have to create it and give it a name.

`process = cms.Process("TEST")`

What events are we going to process? Whatever loads events into memory is the **Source** of events. For instance, one could be reading events from a file. However, if we are going to generate new simulated events, we can start from empty events. Let us create an "EmptySource"

`process.source = cms.Source("EmptySource")`

The process already starts with some attributes. Let us set some of those:

```
process.maxEvents = cms.untracked.PSet(input=cms.untracked.int32(100))

process.options = cms.untracked.PSet(wantSummary=cms.untracked.bool(True))
```

that tell us that we want to have at most 100 events as input for this processing, and we want a summary of the processing in the end.

This block

```
process.RandomNumberGeneratorService = cms.Service(
    "RandomNumberGeneratorService",
    generator=cms.PSet(
        engineName=cms.untracked.string("HepJamesRandom"),
        initialSeed=cms.untracked.uint32(123456789),
    ),
)
```

configures a **Service** that will furnish random numbers using a given engine "HepJamesRandom", with seed 123456789 to any module called `generator` that asks for it. The generator is, of course, a plugin which calls Pythia8 internally. This **Module** is configured like this:

```
process.generator = cms.EDFilter(
    "Pythia8GeneratorFilter",
    PythiaParameters=cms.PSet(
        parameterSets=cms.vstring(
            "pythia8CommonSettings", "pythia8CUEP8M1Settings", "processParameters"
        ),
        processParameters=cms.vstring(
            "WeakSingleBoson:ffbar2W = on", "24:onMode = off", "24:onIfAny = 11,12"
        ),
        pythia8CUEP8M1Settings=cms.vstring(
            "Tune:pp 14",
            "Tune:ee 7",
            "MultipartonInteractions:pT0Ref=2.4024",
            "MultipartonInteractions:ecmPow=0.25208",
            "MultipartonInteractions:expPow=1.6",
        ),
        pythia8CommonSettings=cms.vstring(
            "Tune:preferLHAPDF = 2",
            "Main:timesAllowErrors = 10000",
            "Check:epTolErr = 0.01",
            "Beams:setProductionScalesFromLHEF = off",
            "SLHA:keepSM = on",
            "SLHA:minMassSM = 1000.",
            "ParticleDecays:limitTau0 = on",
            "ParticleDecays:tau0Max = 10",
            "ParticleDecays:allowPhotonRadiation = on",
        ),
    ),
    comEnergy=cms.double(13000.0),
    crossSection=cms.untracked.double(1),
    filterEfficiency=cms.untracked.double(1),
    maxEventsToPrint=cms.untracked.int32(1),
    pythiaHepMCVerbosity=cms.untracked.bool(False),
    pythiaPylistVerbosity=cms.untracked.int32(1),
)
```

This fragment configures a module that wraps an instance of the Pythia8 generator inside cmsRun, which in turn adds an output into the Event. Usually, anything that adds data to the event is an **EDProducer**; in this particular case, this is also an EDFilter (more on that later).

Notice that much of the configuration is the same list of strings you would usually pass to Pythia8 standalone, including the physics process selection `WeakSingleBoson:ffbar2W = on`. Finally:

`process.p = cms.Path(process.generator)`

adds the generator module into the processing **Path**. The Path is a list of modules through which the event will pass sequentially. Each module can read data from the event, and/or add data back. Run this event generator with: 

`cmsRun test_WToMuNu.py`
