Trevor Keller ([@tkphd]) and Daniel Wheeler ([@wd15])

- Save the data from your published work as much as possible, with meta data
- Save the inputs used to produce the results from all your published work

## FAIR Data

We discussed the [FAIR Principles] at [CHiMaD Phase-Field XIII][fair-phase-field]:

### Findable

- [ ] (Meta)data are assigned a globally unique and persistent identifier
- [ ] Data are described with rich metadata (defined by R1 below)
- [ ] Metadata clearly and explicitly include the identifier of the data they describe
- [ ] (Meta)data are registered or indexed in a searchable resource

### Accessible

- [ ] (Meta)data are retrievable by their identifier using a standardized
   communications protocol
   - [ ] The protocol is open, free, and universally implementable
   - [ ] The protocol allows for an authentication and authorisation procedure,
         where necessary
- [ ] Metadata are accessible, even when the data are no longer available

### Interoperable

- [ ] (Meta)data use a formal, accessible, shared, and broadly applicable language
      for knowledge representation.
- [ ] (Meta)data use vocabularies that follow FAIR principles
- [ ] (Meta)data include qualified references to other (meta)data

### Reusable

- [ ] (Meta)data are richly described with a plurality of accurate and relevant attributes
   - [ ] (Meta)data are released with a clear and accessible data usage license
   - [ ] (Meta)data are associated with detailed provenance
   - [ ] (Meta)data meet domain-relevant community standards

## Zenodo

Historically, [PFHub] has accepted datasets linked from any host on the Web.
At this time, we recommend using [Zenodo] to host your benchmark data. Why? *It's not "just" a shared folder.*

* Guided prompts to describe what you're uploading
* DOI is automatically assigned to your dataset
* Basic metadata exported in multiple formats
* Browser-based viewers for CSV, Markdown, PDF, images, videos

### Metadata Examples

Zenodo gives you the option to import a repository directly from GitHub. The original [FAIR Phase-field talk](https://doi.org/10.5281/zenodo.6540105) was "uploaded" this way, producing the following record. While basic authorship information was captured, this tells an interested person or machine nothing meaningful about the dataset.

```json
{
  "@context": "https://schema.org/",
  "@id": "https://doi.org/10.5281/zenodo.6540105", 
  "@type": "SoftwareSourceCode", 
  "name": "tkphd/fair-phase-field-data: CHiMaD Phase-field XIII",
  "description": "FAIR Principles for Phase-Field Practitioners", 
  "version": "v0.1.0",
  "license": "", 
  "identifier": "https://doi.org/10.5281/zenodo.6540105", 
  "url": "https://zenodo.org/record/6540105", 
  "datePublished": "2022-05-11", 
  "creator": [{
      "@type": "Person", 
      "givenName": "Trevor",
      "familyName":  "Keller",
      "affiliation": "NIST"}], 
  "codeRepository": "https://github.com/tkphd/fair-phase-field-data/tree/v0.1.0"
}
```

The *strongly* preferred method is to upload files directly. The following record represents an upload for [Benchmark 1b using HiPerC](https://doi.org/10.5281/zenodo.1124941). I would consider this metadata ***rich!***

```json
{
  "@context": "https://schema.org/", 
  "@id": "https://doi.org/10.5281/zenodo.1124941", 
  "@type": "Dataset", 
  "name": "hiperc-gpu-cuda-spinodal"
  "description": "Solution to the CHiMaD Phase Field benchmark problem on spinodal decomposition using CUDA, with a 9-point discrete Laplacian stencil", 
  "identifier": "https://doi.org/10.5281/zenodo.1124941", 
  "license": "https://creativecommons.org/licenses/by/4.0/legalcode", 
  "url": "https://zenodo.org/record/1124941", 
  "datePublished": "2017-12-21", 
  "creator": [{
      "@type": "Person", 
      "@id": "https://orcid.org/0000-0002-2920-8302", 
      "givenName": "Trevor",
      "familyName":  "Keller",
      "affiliation": "NIST"}], 
  "keywords": ["phase-field", "pfhub", "chimad"], 
  "sameAs": ["https://doi.org/10.6084/m9.figshare.5715103.v2"], 
  "distribution": [
    {
      "@type": "DataDownload",
      "contentUrl": "https://zenodo.org/api/files/ce1ca4a3-b6bc-4e2c-9b70-8fe45fc243fd/free-energy-9pt.csv", 
      "encodingFormat": "csv"
    }, {
      "@type": "DataDownload",
      "contentUrl": "https://zenodo.org/api/files/ce1ca4a3-b6bc-4e2c-9b70-8fe45fc243fd/spinodal.0000000.png", 
      "encodingFormat": "png"
    }, {
      "@type": "DataDownload",
      "contentUrl": "https://zenodo.org/api/files/ce1ca4a3-b6bc-4e2c-9b70-8fe45fc243fd/spinodal.0005000.png", 
      "encodingFormat": "png"
    }, {
      "@type": "DataDownload",
      "contentUrl": "https://zenodo.org/api/files/ce1ca4a3-b6bc-4e2c-9b70-8fe45fc243fd/spinodal.0010000.png", 
      "encodingFormat": "png"
    }, {
      "@type": "DataDownload",
      "contentUrl": "https://zenodo.org/api/files/ce1ca4a3-b6bc-4e2c-9b70-8fe45fc243fd/spinodal.0020000.png", 
      "encodingFormat": "png" 
    }, {
      "@type": "DataDownload",
      "contentUrl": "https://zenodo.org/api/files/ce1ca4a3-b6bc-4e2c-9b70-8fe45fc243fd/spinodal.0050000.png", 
      "encodingFormat": "png"
    }, {
      "@type": "DataDownload",
      "contentUrl": "https://zenodo.org/api/files/ce1ca4a3-b6bc-4e2c-9b70-8fe45fc243fd/spinodal.0100000.png", 
      "encodingFormat": "png" 
    }, {
      "@type": "DataDownload",
      "contentUrl": "https://zenodo.org/api/files/ce1ca4a3-b6bc-4e2c-9b70-8fe45fc243fd/spinodal.0150000.png", 
      "encodingFormat": "png" 
    }, {
      "@type": "DataDownload",
      "contentUrl": "https://zenodo.org/api/files/ce1ca4a3-b6bc-4e2c-9b70-8fe45fc243fd/spinodal.0200000.png", 
      "encodingFormat": "png" 
    }]
}
```

Is this enough? What if the dataset is on your hard drive instead of a browser?

### Metadata Files

After uploading the HiPerC simulation data, I also registered it with PFHub using `meta.yaml`. This file tells the website-generating machinery what to do with the dataset, and provides additional information about the resources required to perform the simulation.

```yaml
---
benchmark:
  id: 1b
  version: '1'
data:
- name: run_time
  values:
  - sim_time: '200000'
    wall_time: '7464'
- name: memory_usage
  values:
  - unit: KB
    value: '308224'
- description: free energy data
  url: https://f001.backblazeb2.com/file/hiperc-results/gpu-cuda-spinodal/free-energy-9pt.csv
- description: microstructure at t=0
  type: image
  url: https://f001.backblazeb2.com/file/hiperc-results/gpu-cuda-spinodal/spinodal-000000.png
- description: microstructure at t=100,000
  type: image
  url: https://f001.backblazeb2.com/file/hiperc-results/gpu-cuda-spinodal/spinodal-100000.png
- description: microstructure at t=200,000
  type: image
  url: https://f001.backblazeb2.com/file/hiperc-results/gpu-cuda-spinodal/spinodal-200000.png
metadata:
  author:
    email: trevor.keller@nist.gov
    first: Trevor
    github_id: tkphd
    last: Keller
  hardware:
    acc_architecture: gpu
    clock_rate: '1.48'
    cores: '1792'
    cpu_architecture: x86_64
    nodes: 1
    parallel_model: threaded
  implementation:
    repo:
      url: https://github.com/usnistgov/hiperc
      version: b25b14acda7c5aef565cdbcfc88f2df3412dcc46
  simulation_name: hiperc_cuda
  summary: HiPerC spinodal decomposition result using CUDA on a Tesla P100
  timestamp: 18 December, 2017
```

---

We are building a [structured data schema] for phase-field using [Schema.org] and the [schemaorg] library for Python. This is a medium-term project.

<!-- links -->

[@tkphd]: https://github.com/tkphd
[@wd15]: https://github.com/wd15
[FAIR Principles]: https://www.go-fair.org/fair-principles/
[PFHub]: https://pages.nist.gov/pfhub
[Schema.org]: https://www.schema.org
[Zenodo]: https://zenodo.org
[fair-phase-field]: https://doi.org/10.5281/zenodo.7254581
[schemaorg]: https://github.com/openschemas/schemaorg
[structured data schema]: https://en.wikipedia.org/wiki/Data_model
