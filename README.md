# DTNtuples
Ntuples for the analysis of the CMS drift tubes detector performance

## Preliminary instructions
**Note**: 
In the present days this code is evolving fast, hence the installation recipe may change often. Please keep an eye on this page to check for updates.

### Installation:
```bash
cmsrel CMSSW_13_0_0
cd CMSSW_13_0_0/src/
cmsenv

git cms-init
# To be updated
git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v11.6
git clone https://github.com/battibass/DTNtuples.git DTDPGAnalysis/DTNtuples

scramv1 b -j 5
```

### Ntuple production:
```
cd DTDPGAnalysis/DTNtuples/test/
cmsRun dtDpgNtuples_slicetest_cfg.py nEvents=10000
# or
cmsRun dtDpgNtuples_phase2_cfg.py nEvents=10000
```

> [!NOTE]
> *Update to Ntuples with shower algorithm emulation: 17/12/26*
> ### Installation:
> The ntuples need the DT shower emulator **v1.2**. Pick the recipe for your release cycle
> (tested with CMSSW_15_1_2, CMSSW_16_1_4 and CMSSW_17_0_0):
> ```bash
> cmsrel CMSSW_17_0_0   # or any 15_1_X / 16_1_X / 17_0_X release
> cd CMSSW_17_0_0/src
> cmsenv
> git cms-init
> # Shower emulator v1.2:
> #  - 17_0_X >= 17_0_0_pre7: already included in the release, just add the package
> git cms-addpkg L1Trigger/DTTriggerPhase2
> #  - 15_1_X, 16_1_X or 17_0_X < pre7: merge the backport instead (<cycle> = 15_1_X, 16_1_X or 17_0_X)
> # git cms-merge-topic DanielEstrada971102:dt_showers-v1.2_<cycle>
> git clone git@github.com:dtp2-tpg-am/L1Trigger-DTTriggerPhase2.git L1Trigger/DTTriggerPhase2/data -b newluts
> # Now install the code to produce ntuples
> git clone https://github.com/INTREPID-hep/DTNtuples.git DTDPGAnalysis/DTNtuples -b shower_ntuples
>
> scram b -j 8
> ```
>
> ### Ntuple production:
> ```
> cd DTDPGAnalysis/DTNtuples/test/
> cmsRun dtDpgNtuples_phase2_wshowers_cfg.py nEvents=1000
> ```
> See a few more details in `test/README.md`.
>
> ### Shower emulator versions:
> Version history and the release <-> version map of the DT shower emulator: see [INTREPID-hep/DTNtuples#4](https://github.com/INTREPID-hep/DTNtuples/issues/4).

### Analysis:
```
root -b
root [0] .x loadExampleAnalysis.C

root [1] DTNtupleExampleAnalyzer analysis("DTDPGNtuple_run333510.root","results.root")
// or
root [1] DTNtupleExampleAnalyzer analysis("DTDPGNtuple_11_0_2_Phase2_Simulation.root","results.root")

root [2] analysis.Loop()
```
