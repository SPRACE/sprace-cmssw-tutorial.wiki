In Run 2, one of the trigger paths used for the Disappearing Tracks analysis was `HLT_MET105_IsoTrk50`. That path was available in many HLT menus used in 2018, including in the `/online/collisions/2018/2e34/v3.5/HLT/V10` menu. That path, as it name suggests, selected events with missing Et above 105 GeV and an isolated track with pt above 50 GeV. It went like this:

```
process.HLT_MET105_IsoTrk50_v9 = cms.Path( process.HLTBeginSequence + process.hltL1sETM80ToETM150 + process.hltPreMET105IsoTrk50 + process.H\
LTRecoMETSequence + process.hltMET105 + process.HLTHBHENoiseCleanerSequence + process.hltMetClean + process.hltMETClean65 + process.HLTRecoJ\
etSequenceAK4PrePF + process.HLTDoLocalPixelSequence + process.HLTDoLocalStripSequence + process.HLTRecopixelvertexingSequence + process.HLT\
IterativeTrackingIter02 + process.hltDeDxEstimatorProducer + process.hltTrk50Filter + process.HLTEndSequence )
```

Let us look at it in detail:

## L1 seed

```
>>> process.hltL1sETM80ToETM150
cms.EDFilter("HLTL1TSeed",
    L1EGammaInputTag = cms.InputTag("hltGtStage2Digis","EGamma"),
    L1EtSumInputTag = cms.InputTag("hltGtStage2Digis","EtSum"),
    L1GlobalInputTag = cms.InputTag("hltGtStage2Digis"),
    L1JetInputTag = cms.InputTag("hltGtStage2Digis","Jet"),
    L1MuonInputTag = cms.InputTag("hltGtStage2Digis","Muon"),
    L1ObjectMapInputTag = cms.InputTag("hltGtStage2ObjectMap"),
    L1SeedsLogicalExpression = cms.string('L1_ETMHF90_HTT60er OR L1_ETMHF100 OR L1_ETMHF100_HTT60er OR L1_ETMHF110 OR L1_ETM150 OR L1_ETMHF110_HTT60er OR L1_ETMHF120 OR L1_ETMHF120_HTT60er OR L1_ETMHF150'),
    L1TauInputTag = cms.InputTag("hltGtStage2Digis","Tau"),
    saveTags = cms.bool(True)
)
```

The L1 seed is a big OR of many L1 algorithms. The names of the algorithms described what they do. For instance, `L1_ETMHF90_HTT60er` stands for missing Et (ETM), calculated including HF, above 90 GeV, AND total Ht, in an eta-restricted region (i.e. no HF), above 60 GeV.

## Prescaler

```
>>> process.hltPreMET105IsoTrk50
cms.EDFilter("HLTPrescaler",
    L1GtReadoutRecordTag = cms.InputTag("hltGtStage2Digis"),
    offset = cms.uint32(0)
)
```
This is the prescaler that selects 1 out of N events. The offset tells you which is the first event accept, e.g. accepting 1 out of 4 events means you accept events, `0,4,8,...` or events `1,5,9,...`.

## Calo MET

```
>>> process.HLTRecoMETSequence
cms.Sequence(hltEcalDigis+hltEcalUncalibRecHit+hltEcalDetIdToBeRecovered+hltEcalRecHit+hltHcalDigis+hltHbhePhase1Reco+hltHbhereco+hltHfprereco+hltHfreco+hltHoreco+hltTowerMakerForAll+hltMet)

>>> process.hltMET105
cms.EDFilter("HLT1CaloMET",
    MaxEta = cms.double(-1.0),
    MaxMass = cms.double(-1.0),
    MinE = cms.double(-1.0),
    MinEta = cms.double(-1.0),
    MinMass = cms.double(-1.0),
    MinN = cms.int32(1),
    MinPt = cms.double(105.0),
    inputTag = cms.InputTag("hltMet"),
    saveTags = cms.bool(True),
    triggerType = cms.int32(87)
)
```

This sequences reconstructs the MET from calorimeter objects only (CaloMET), and applies a cut of 105 GeV. Notice that this path uses CaloMET only; other paths usually also use MET from ParticleFlow objects (PFMET) and use CaloMET as a preliminary cut only.

## Clean MET

```
process.HLTHBHENoiseCleanerSequence + process.hltMetClean + process.hltMETClean65
```

This tries to clean the HCAL noise and applies another cut, this time at 65 GeV.