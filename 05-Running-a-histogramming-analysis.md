# 04 Running a histogramming analysis

Prepare a CMSSW area, including a "SubSystem" (in our case we can just call it `TestAnalyzer`

```
cmsrel CMSSW_12_3_0
cd CMSSW_12_3_0/src/
cmsenv
mkdir TestAnalyzer
cd TestAnalyzer/
```