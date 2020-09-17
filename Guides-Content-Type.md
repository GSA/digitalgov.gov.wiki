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

The basic layout of a Guide includes a navigation sidebar on the left side. The `Overview` item is added by default to the top of the navigation in the template and corresponds to the `_index.md` file in the guides folder. The template then orders the navigation alphabetically by the page title. It is possible to change the order of the navigation by creating a custom navigation data file. See this [guide PR](https://github.com/GSA/digitalgov.gov/pull/3253/files?file-filters%5B%5D=.html&file-filters%5B%5D=.yml) as an example.

***Note:*** When using a custom navigation `.yml` file it must have the same name as the guide in order for the template to find it. For example, if your guide is named `guide: fancy-jeans` (as set in the guide front matter) then your custom navigation data file must be named `fancy-jeans.yml`.