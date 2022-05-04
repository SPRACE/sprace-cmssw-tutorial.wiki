Of course, just printing information to the screen is not very useful.
It would be better to, at least, print formatted information to a file and save it.
In the HEP world, what we usually do is use a particular data format called a ROOT `TTree` (https://root.cern.ch/doc/master/classTTree.html), that represents a columnar dataset. We will see how to dump information on a `TTree` for easier access.

## Create a dumper plugin

Once again, use `mkedanlzr` to create a skeleton:
```
mkedanlzr TrackDumper 
cd TrackDumper/
```

Edit the `plugins/TrackDumper.cc` file.

## Include files

Add the following include files:
```
#include "FWCore/ServiceRegistry/interface/Service.h"
#include "CommonTools/UtilAlgos/interface/TFileService.h"
#include "TTree.h"
```

The `TFileService` uses a framework service to manage a `TFile`, which is a specialized file used to save ROOT objects.
We also include the header file for `TTree`

## Member data

We must make our plugin aware of the existence of the `TFileService`:
```
edm::Service<TFileService> fs;
```
and prepare a pointer to the `TTree`, as well as some variables to keep the data themselves:
```
  TTree * tree_tracks;
  Int_t numTracks;
  Float_t track1Pt;
  Float_t track2Pt;
  Float_t track3Pt;
```
We use the specialized ROOT types that have a guaranteed size 
(`Int_t` is guaranteed to be a 32 bit signed integer and 
`Float_t` is guaranteed to be a 32 bit floating point number).

## Constructor

In the body of the constructor, we ask the `TFileService` to make us a new `TTree`, with the same information needed for the `TTree` constructor itself.
```
tree_tracks = fs->make<TTree>("tree_tracks", "Tree of tracks");
```
We also add some columns to the `TTree` -- in the jargon, they are called `TBranch`es.
(Yes, there is a whole naming theme with "root", "tree", "branches"...)
```
tree_tracks->Branch("numTracks",&numTracks,"numTracks/I");
tree_tracks->Branch("track1Pt",&track1Pt,"track1Pt/F");
tree_tracks->Branch("track2Pt",&track2Pt,"track2Pt/F");
tree_tracks->Branch("track3Pt",&track3Pt,"track3Pt/F");
```
To create a branch, you need to give its name, point it to the **address** of the variable where the data will reside, and tell the Tree what kind of branch is that: "I" for `Int_t`, "F" for `Float_t`, etc. (for some reason you also need to repeat the name of the variable).
Check this page: https://root.cern.ch/doc/master/classTTree.html#addcolumnoffundamentaltypes

## Analyze method

Let's save the number of tracks with pt > 3.0, and the pt of the first, second, third track ordered by pt.
So we need three things: first we save the pt of all tracks passing those thresholds:
```
  std::vector<float> trackPts;

  for (const auto& track : iEvent.get(tracksToken_)) {
      if(track.pt() > 3.0) {
          trackPts.push_back(float(track.pt()));
      }
  }
```

Then we need to sort from largest to smallest.
Usually `std::sort()` does the opposite, so we need to reverse it:
```
std::sort(trackPts.begin(), trackPts.end());
std::reverse(trackPts.begin(), trackPts.end());
```

Now, we put the quantities in their specific variables.
Note the explicit casts to the ROOT types:
```
  numTracks = Int_t(trackPts.size());
  track1Pt = Float_t(trackPts.at(0));
  track2Pt = Float_t(trackPts.at(1));
  track3Pt = Float_t(trackPts.at(2));
```

Finally, we `Fill()` the tree, saving that row to the dataset.
```
  tree_tracks->Fill();
```

Why is it done this way? This is related to the fact that the `TTree` tries to be memory-efficient, so it does many optimisations behind the scenes: in particular, it tries to reuse the same memory locations, just refilling values, instead of deallocating/reallocating memory. 

Now we have to run the `TrackDumper`. Use the following configuration file:
```
import FWCore.ParameterSet.Config as cms

# process
process = cms.Process("TEST")

# number of events to be processed and source file
process.maxEvents = cms.untracked.PSet(
    input = cms.untracked.int32(400)
)

process.source = cms.Source("PoolSource",
                            fileNames = cms.untracked.vstring('/store/relval/CMSSW_12_2_0/RelValTTbar_14TeV/GEN-SIM-RECO/122X_mcRun3_2021_realistic_v5-v2/2580000/ac85ff65-dcea-4e7d-9995-d512f4bdafcf.root'
                            )
)

process.trackDumper = cms.EDAnalyzer("TrackDumper",
    tracks = cms.untracked.InputTag("generalTracks")
)

process.p = cms.Path(process.trackDumper)

process.TFileService = cms.Service("TFileService",
                                   fileName = cms.string("histo.root"),
                                   closeFileFast = cms.untracked.bool(True)
                                  )
```

and after running it with `cmsRun`, you will have a file called `histo.root`.

Analysing a ROOT file is beyond the scope of this tutorial, but you can copy the `histo.root` file to your local machine and do some exploratory analysis. Do `root histo.root` and use the following commands inside the ROOT prompt
```
trackPrinter->cd()
tree_tracks->Draw("numTracks")
```
to see a nice histogram of the number of tracks!

## Where can I find some ROOT files with TTrees in?

```
/afs/cern.ch/user/t/tomei/public/forBruno/ZJetsToNuNu_HT-100To200_TuneCP5_13TeV-madgraphMLM-pythia8.root
```

## Summary

```
cmsrel CMSSW_12_2_1_patch1
cd CMSSW_12_2_1_patch1/src/
cmsenv
mkdir TestAnalyzer
cd TestAnalyzer/
mkedanlzr TrackDumper
cd TrackDumper
# edit the plugins/TrackDumper.cc and plugins/BuildFile.xml file, or just get them from this repo:
wget https://raw.githubusercontent.com/SPRACE/sprace-cmssw-tutorial/main/TrackDumper.cc -O plugins/TrackDumper.cc
wget https://raw.githubusercontent.com/SPRACE/sprace-cmssw-tutorial/main/BuildFile.xml -O plugins/BuildFile.xml
scram b
# get the config file from this repo:
wget https://raw.githubusercontent.com/SPRACE/sprace-cmssw-tutorial/main/testTrackDumper_cfg.py -O test/testTrackDumper_cfg.py
cmsRun test/testTrackDumper_cfg.py

```

## Further resources
 * ROOT documentation: https://root.cern.ch/doc/master/index.html
 * The Nevis ROOT tutorials: https://www.nevis.columbia.edu/~seligman/root-class/
 * The official CMS `TTree` format: https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookNanoAOD