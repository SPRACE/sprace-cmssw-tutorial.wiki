Let us learn how to make standard CMSSW configurations using the **cmsDriver.py** script. For this exercise, we will be going through the usual procedure of showering a LHE file from Madgraph in Pythia and saving the results, but in CMSSW.

Go to `$CMSSW_BASE/src`. Run the following commands to create a tree of subdirectories:
```
mkdir -p Configuration/GenProduction/python
```
and make a file `Configuration/GenProduction/python/Hadronizer_TuneCP5_13TeV_generic_LHE_pythia8_cff.py`
with the the following content:
```
import FWCore.ParameterSet.Config as cms

from Configuration.Generator.Pythia8CommonSettings_cfi import *
from Configuration.Generator.MCTunes2017.PythiaCP5Settings_cfi import *
from Configuration.Generator.PSweightsPythia.PythiaPSweightsSettings_cfi import *

generator = cms.EDFilter("Pythia8HadronizerFilter",
    maxEventsToPrint = cms.untracked.int32(1),
    pythiaPylistVerbosity = cms.untracked.int32(1),
    filterEfficiency = cms.untracked.double(1.0),
    pythiaHepMCVerbosity = cms.untracked.bool(False),
    comEnergy = cms.double(13000.),
    PythiaParameters = cms.PSet(
        pythia8CommonSettingsBlock,
        pythia8CP5SettingsBlock,
        pythia8PSweightsSettingsBlock,
        parameterSets = cms.vstring('pythia8CommonSettings',
                                    'pythia8CP5Settings',
                                    'pythia8PSweightsSettings',
                                    )
    )
)
```
This **configuration file fragment** is used as a building block for a full-fledged configuration.
After doing that, use `scram b` to compile the fragment and let CMSSW know that it is available for usage.

To the `cmsDriver.py`, use the following command:
```
cmsDriver.py Configuration/GenProduction/python/Hadronizer_TuneCP5_13TeV_generic_LHE_pythia8_cff.py \
  --filein 'file:input.lhe' \
  --fileout 'output.root' \
  --geometry DB:Extended --era Run3 --conditions auto:phase1_2021_realistic \
  --processName GEN \
  --step GEN \
  --eventcontent FEVTSIM \
  --datatier GEN \
  --mc \
  -n 100 \
  --customise_commands 'process.source.__delattr__("dropDescendantsOfDroppedBranches")\nprocess.source.__delattr__("inputCommands")' \
  --python_filename Pythia8Hadronizer_cfg.py \
  --no_exec
``` 

Let us unpack this command line:

* `Configuration/GenProduction/python/Hadronizer_TuneCP5_13TeV_generic_LHE_pythia8_cff.py` is the name of a configuration file fragment that will be used as basis for the configuration. It is a Pythia8 hadronizer - i.e., Pythia will be used only to shower, hadronize and decay a set of particles that will be coming from somewhere else (see next bullet).
* `--filein 'file:input.lhe'` means that we are going to read in an LHE file called input.lhe. The `file:` prefix means that the file is local. `cmsDriver.py` is smart enough to read the `.lhe` suffix, and select the correct kind of source (LHESource).
* `--fileout 'output.root'` means that we are going to write the events in that file.
* `--geometry DB:Extended --era Run3 --conditions auto:phase1_2021_realistic` are commands related to detector geometry, alignment and calibrations. Not terribly useful for a simple Pythia run, but they have to be there.
* `--processName GEN` is any name you want, but we usually give the same name as the step we are performing (see next bullet).
* `--step GEN` means we are doing the **Generation** step. We are going to do everything that is related to the MonteCarlo truth event (the jargon is "generator-level"). This includes running Pythia and any other add-ons we want on top of it; format shifting the HepMC event to something easier to use (`genParticles`); and creating generator-level jets and missing transverse energy (MET).
* `--eventcontent FEVTSIM` defines what products we are going to write out in the file. There are predefined event contents in CMSSW; `FEVTSIM` means "essentially everything possible, both real data and simulation".
* `--datatier GEN` is just for bookkeeping
* `--mc` just means that this processing will be running on MC. Pedantic, but again useful to keep it for bookkeeping.
* `-n 100` means that we want to run over 100 events from the source.
* `--python_filename Pythia8Hadronizer_cfg.py` gives an explicit file name to the configuration file.
* `--no_exec` means that we want to create the configuration, but not immediately run it.

You can run `cmsDriver.py` to have the full range of switches. After you run this command line, open the `Pythia8Hadronizer_cfg.py` and study it. Finally, get the [input.lhe](https://github.com/SPRACE/sprace-cmssw-tutorial/blob/master/input.lhe), add it to the same directory, and run cmsRun on the new configuration file. It should take at most a few minutes.

Finally, let us do the simulation itself. There are some changes to be made:
* Change the step from `GEN` to `GEN,SIM`
* Change the number of events to 15
* (Optional) change the `processName` to `SIM` and the `dataTier` to `GEN-SIM`
* Don't forget to change the `python_filename` and `fileout` parameters to not overwrite the previous files!

Run again, and go for lunch.

## Homework

 * What does a LHE file contain?
 * What are the paths in this configuration file? What do they mean?
 * Dump the fully expanded configuration file with `edmConfigDump Pythia8Hadronizer_cfg.py &> full.py`. What are the modules in the "main" path? What do they do?
 * Inspect the content of the output file with `edmDumpEventContent output.root &> eventContent.txt`. What is the content? What does each line represent? Can you link these to the modules?