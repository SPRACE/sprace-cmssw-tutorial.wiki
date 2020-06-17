# Initial setup

Assert that CVMFS is installed in the machine. Then:

    export VO_CMS_SW_DIR=/cvmfs/cms.cern.ch
    source $VO_CMS_SW_DIR/cmsset_default.sh
    export SCRAM_ARCH=slc7_amd64_gcc820

(I suggest you add those lines to your `.bashrc` of `.bash_profile`)

# Setting up a CMSSW development area

The version for CMSSW that we are working with for the time being is `CMSSW_11_1_0_pre6`. So:

    cmsrel CMSSW_11_1_0_pre6
    cd CMSSW_11_1_0_pre6/src
    cmsenv

The `cmsrel` command creates the area, and needs to be run only once. The `cmsenv` command should be used every time to setup the environment development (correct versions of gcc, python, ...)

# Information about the CMSSW computing model and framework
* https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookComputingModel
* https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookCMSSWFramework

# Running a simple premade configuration

Check the file [test_WToMuNu.py](https://github.com/SPRACE/hlt-phase2/blob/master/test_WToMuNu.py)