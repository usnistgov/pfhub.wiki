# Discussion Topics

## Meta
- Drop the chat meetings? Just have this document monthly and discuss? Please share your thoughts in the [chat](https://gitter.im/usnistgov/chimad-phase-field).
- Other platforms, services, or media for meetings?
    - Blue Jeans
    - Slack
    - Hangouts
    - Rocket.Chat
    - ...
- ...

## Announcements (in case you missed it)
- Website title is now *PFHub: Phase Field Community Hub*.

## [Merged pull requests](https://github.com/usnistgov/chimad-phase-field/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclose+merged%3A%3E2017-12-01+)
- Benchmark [3](https://pages.nist.gov/chimad-phase-field/benchmarks/benchmark3.ipynb/) and benchmark [4](https://pages.nist.gov/chimad-phase-field/benchmarks/benchmark4.ipynb/) specs are up
- Fixed a [bunch of bugs](https://github.com/usnistgov/chimad-phase-field/pull/598) raised at the last chat meeting. Please check to see that these have been addressed. See these [action items](https://github.com/usnistgov/chimad-phase-field/wiki/December-Chat-Meeting#action-items)
- Now using [Surge](http://surge.sh/) to publish the website for every pull request allowing us to more easily review pull requests. For example, the branch I'm currently working on is [published here](http://plausible-snow.surge.sh/).
- Reduce number of benchmark variations, [problem 4](https://pages.nist.gov/chimad-phase-field/benchmarks/benchmark4.ipynb/) has 8 variations. People will not run 8 different variations. I think we need two variations per problem.
- I'm currently working on fixing the upload form. It can now be populated from previous simulations. See [this](http://plausible-snow.surge.sh/simulations/upload_form//?sim=fipy_1a_travis#!), which uses the parameters in the URL to populate the form. It's populated from [this simulation](http://plausible-snow.surge.sh/simulations/display/?sim=fipy_1a_travis).
  - Scroll to the bottom and click on the green plus / add button. This adds more data fields.
- I messed with Trello, but don't think it's worth the effort.
- ...

# Action Items
- We'd like to update the [Community Page](https://pages.nist.gov/chimad-phase-field/community) biographical sketches with more targeted content and statically served (rather than hot-linked) portraits. Visit [#589](https://github.com/usnistgov/chimad-phase-field/issues/589) for details.
- Look at the [Engagement Plan](https://github.com/usnistgov/chimad-phase-field/projects/6) and, if you have strong opinions, help us prioritize or clarify items.
- If your benchmark results are camping out in a GitHub gist or on your Google Drive, please consider migrating to an archival data service. Visit [#491](https://github.com/usnistgov/chimad-phase-field/issues/491) for details.

## Telcon Items
- Trevor:
    - [ ] tweak homepage text
- Olle:
    - [ ] send out overview essays for PF Basics and (separately) Benchmarks
    - [ ] UQ problem on the website by 6 February (jupyter notebook?)
- Daniel: 
    - [ ] migrate us to https://pages.nist.gov/pfhub and similarly for gitter, etc., with redirects
    - [ ] Problem 3 & 4 upload event
    - [ ] Problem 5 & 6 specifications (Publication version) online by 20 February
- Steve:
    - [ ] MMS problem on the website by 20 January (jupyter notebook/spec)