# CHiMaD Phase Field Workshop XIV

## Notes

### Benchmark Proposals

#### Benchmark proposal on Anisotropic Curvature Driving Force

#### Triple Junction Benchmark for Multiphase-field and Multi-order Parameter Models

#### PFC Benchmark Proposal

### Phase Field Best Practices

### GPU Phase Field

### New Upload Scheme for PFHub Benchmark Submissions

#### Upload 8a

- What exactly to upload? 
    - Specification is all over the place.
        - https://pages.nist.gov/pfhub/benchmarks/benchmark8.ipynb/#Part-(a)
        - https://pages.nist.gov/pfhub/simulations/upload_form/
        - https://pages.nist.gov/pfhub/simulations/upload/
    - Are `8a/r=0.99r*`, `8a/r=1.02r*`, and `8a/r=1.01r*` separate uploads 
    or all one?
- What do files get called?
    - "The entries should be labeled as `solid_fraction_{i}`, 
    `free_energy_{i}`
    or `particle_count_{i}` depending on the simulation number (1 to 5)"
    
        What's an "entry"?
    - Do I need a `meta.yaml`? Is it in the schema of 
    [Manual Result 
    Upload](https://github.com/usnistgov/pfhub/blob/master/_data/simulations/example/meta.yaml)?
    - How do I see Version 0 of the specification?
        - I have one run, not 5 and I only ran to `t=100`. Is there no way 
        to upload that to reflect that it was requested at the time? 
        Otherwise I need to rerun my simulations, which is alienating.
    - Any way to get faster feedback from the CI?
- Why does code need to be manually changed to account for a new upload? 

    Shouldn't notebook be able to render any properly validated list of 
    DOIs with appropriate metadata?
    
#### Schema

- What's the phase-field-unique aspect here?
- Ron Boivert has thought a lot about mathematical software
- Chandler Becker (and probably many others) has already done a lot about 
describing materials software and attribution
    
### Lightning Talks

- Bring back for XV
- How to lightning talk
- Make point quickly
- Objective is to provoke follow-ups
- Don't overprepare
