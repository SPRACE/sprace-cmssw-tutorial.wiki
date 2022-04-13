Prepare a CMSSW area, including a "SubSystem" (in our case we can just call it `TestAnalyzer`)

```
cmsrel CMSSW_12_2_0
cd CMSSW_12_2_0/src/
cmsenv
mkdir TestAnalyzer
cd TestAnalyzer/
```

Use `mkedanlzr` to create a skeleton analyzer.

```
mkedanlzr TrackPrinter
```

You will see the structure of the new directory. Go to the `TrackAnalyzer/plugins` subdirectory, and look at the structure of the `TrackPrinter.cc` file.

### Include files

Basic infrastructure to setup an `EDAnalyzer` (EDAnalyzer.h), 
access the `Event` (Event.h),
access the CMSSW configuration file (ParameterSet.h)
and
get data from the event with a given "tag" (InputTag.h).

The example uses Tracks, so it automatically includes the Track.h and TrackFwd.h files.

## Preamble

Let's focus on some of the preamble.

```
class TrackPrinter : public edm::one::EDAnalyzer<edm::one::SharedResources> {
```

Your analyzer (`TrackPrinter`) *inherits* from the `EDAnalyzer` type.