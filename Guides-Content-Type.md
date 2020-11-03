The Guides content type is used for multi-page presentation of content.

These are located in the https://github.com/GSA/digitalgov.gov/tree/main/content/guides folder. Each guide then is contained in it's own folder. A guide is organized as a page [branch bundle](https://gohugo.io/content-management/page-bundles/#readout) in Hugo. An example guide structure would be:

```
content/guides
├── guide-1
│   ├── guide-content1.md
│   ├── guide-content2.md
│   └── _index.md
└── guide-2
│   ├── guide-content1.md
    ├── _index.md
```

Guides use the [guide layout template](https://github.com/GSA/digitalgov.gov/tree/main/themes/digital.gov/layouts/guides) as well as the partials located in [core/guides](https://github.com/GSA/digitalgov.gov/tree/main/themes/digital.gov/layouts/partials/core/guides).

The basic layout of a Guide includes a navigation sidebar on the left side. The `Overview` item is added by default to the top of the navigation in the template and corresponds to the `_index.md` file in the guides folder. The template then orders the navigation alphabetically by the page title. 

## Custom navigation
It is possible to change the order of the navigation by creating a custom navigation data file. See this [guide nav](https://github.com/GSA/digitalgov.gov/blob/main/data/guidenav/public-participation.yml) as an example.

***Note:*** When using a custom navigation `.yml` file it must have the same name as the guide in order for the template to find it. For example, if your guide is named `guide: fancy-jeans` (as set in the guide front matter) then your custom navigation data file must be named `fancy-jeans.yml`.

The key/value pairs in a `data/guidenav/example-guide.yml` file include:
* `showNextPrevious`: [Optional] Setting this value to `true` will add `Previous` and `Next` buttons after the guide content as appropriate. 

![Previous and next buttons added to a guide](https://user-images.githubusercontent.com/1385752/93558549-4b51d280-f943-11ea-9d8f-c3b18195f4dc.png)

* `nav`: [Required] used to generate the custom navigation list. It should include the following properties:
  * `title`: title you want to display in the navigation
  * `path`: relative page to the page. EX. '/guides/public-participation/evaluate-report.md'  
```
# Navigation YML file for public participation guide
showNextPrevious: true
nav:
- title    : 'Overview'
  path     : '/guides/public-participation/_index.md'
- title    : 'Establish goals'
  path     : '/guides/public-participation/establish-goals.md'
- title    : 'Understand the Playing Field'
```


## Displaying a guide on a topics page list
Guides do not automatically display on the appropriate Topic Tag page after being published. In order to do this, a new resource needs to be created which points to the Guide. Example: The [Eight Principles of Mobile-Friendliness](https://digital.gov/guides/mobile-principles/) Guide shows on the [Mobile Topic Tag](https://digital.gov/topics/mobile/) because it was added as a [resource page](https://raw.githubusercontent.com/GSA/digitalgov.gov/main/content/resources/eight-principles-mobile-friendliness.md) which points to the guide as a Source.