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