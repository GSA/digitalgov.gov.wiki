## Repositories

As a product, [digital.gov](https://digital.gov) maintains a collection of repositories. 

The repositories below are all used to maintain [digital.gov:](https://digital.gov)  


<details>
  <summary>Platform</summary>

| Project                                                                                       | Description                                                                                                                                                                                                                                                                                      |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | 
| [GSA/**digitalgov.gov**](https://github.com/GSA/digitalgov.gov)                               | (This repo) Site platform currently deployed as a static site built with [Hugo](https://gohugo.io/) and hosted by [Cloud.gov](https://cloud.gov/).| 
| [18F/**dns**](https://github.com/18F/dns)                              | DNS configuration for digital.gov domains managed by GSA TTS.| 
| [uswds/**uswds**](https://github.com/uswds/uswds)                              | This site is developed using the U.S. Web Design System v3, managed by GSA TTS.| 

</details>

<details>
  <summary>Tools - projects we have created in order to better aid our work on the digital.gov platform.</summary>

| Project                                                                                       | Description                                                                                                                                                                                                                                                                                      |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | 
| [GSA/**digital.gov-design**](https://github.com/GSA/digital.gov-design)      | A collection of design assets used for the digital.gov platform.                                                          | 
| [GSA/**digitalgov-workflow** (Archived)](https://github.com/GSA/digitalgov-workflow)                           | A tool for managing the digital.gov editorial workflow on GitHub.                                                                                                                                                                            | 
| [GSA/**redir**](https://github.com/GSA/redir)                   | A basic [Jekyll](https://jekyllrb.com/) template to use for temporary redirects.    

</details>  


---

## Development Guide

### Technologies used to build digital.gov
- [Hugo](https://gohugo.io/documentation/) - The primary site engine that builds digital.gov code and content.
- [Front Matter](https://gohugo.io/content-management/front-matter#readout) - The top of each page/post includes keywords within `---` tags. This is meta data that helps Hugo build the site, but you can also use it to pass custom variables.
- [U.S. Web Design System v3.0](https://designsystem.digital.gov) - the design system used in digital.gov.
- [Gulp](https://gulpjs.com/) - the asset pipeline.
- [GitHub Actions](https://github.com/features/actions)
- [CircleCI](https://circleci.com/)
- [Cloud.gov](https://cloud.gov/)
- [AWS](https://aws.amazon.com/)