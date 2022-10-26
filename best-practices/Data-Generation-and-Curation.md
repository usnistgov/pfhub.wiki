Trevor Keller ([@tkphd]) and Daniel Wheeler ([@wd15])

* Save the data from your published work as much as possible, with meta data
* Save the inputs used to produce the results from all your published work

---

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

---

We are building a [structured data schema] for phase-field using [Schema.org] and the [schemaorg] library for Python. This is a medium-term project.

<!-- links -->

[@tkphd]: https://github.com/tkphd
[@wd15]: https://github.com/wd15
[FAIR Principles]: https://www.go-fair.org/fair-principles/
[Schema.org]: https://www.schema.org
[fair-phase-field]: https://zenodo.org/badge/latestdoi/489108751
[schemaorg]: https://github.com/openschemas/schemaorg
[structured data schema]: https://en.wikipedia.org/wiki/Data_model
