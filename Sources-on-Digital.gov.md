Digital.gov has 2 content types in the news feed:

1. [Short link posts](#short-link-posts)
1. [Regular, full blog posts](#full-blog-posts)

### Short link posts  
Are used to highlight content from another source without directly re-posting the content. We use this in a few ways.
1. To link to content outside of digital.gov. This could be an article, video, social media, or really anything with a URL. 
1. To link to content digital.gov has recently published or updated elsewhere on the site i.e. and new Resource page.  

These should only be links to federal government sources to eliminate any conflict with promoting outside sources.

An example short link post:
<img width="1060" alt="Screen Shot 2020-10-13 at 11 05 58 AM" src="https://user-images.githubusercontent.com/2197515/95879243-21be7800-0d44-11eb-838e-e12961dfc627.png">


### Full blog posts  
Are generally used as content marketing to post original content which leads the reader to raise awareness of a program, resource, service, or topic.

### View the Sources we have on digital.gov
The focus of this page is Sources which are used for short link posts. Each link post needs to have a source created before we can post content from that source. You can view the list of our current sources in several ways:
1. Using the [Sources API](https://digital.gov/sources/index.json)
1. Use the digital.gov [workflow tool](https://digital.gov/workflow/#/collections/sources)
1. View the [source markdown files in GitHub](https://github.com/GSA/digitalgov.gov/tree/main/content/sources)

### Add a new Source
Before adding a new source, check to be sure it doesn't already exist by [viewing the sources list](https://github.com/GSA/digitalgov.gov/tree/main/content/sources).  

There are several ways to add a new Source:
1. Use the [workflow tool](https://digital.gov/workflow/#/collections/sources) (preferred method)
1. Create a new markdown file using the front matter listed below.
* location: create a new file in the `content/sources` folder
* filename: name it `source_sourcename.md` Example: `source_digitalgov.md`. The filename is used for the `source:` frontmatter, not the slug. For DAP, the filename is `source_dap.md` so you would use `dap` as the `source` in link posts. If the filename were `source_digital-analytics-program.md` then you would use `digital-analytics-program` as the `source:` in link posts.
* image: each source needs a logo; see the [Source image logos](source-image-logos) section below. If you're adding a new logo for the Source, do that step first!
  
The frontmatter fields below are required for a new Source:  


`Example: /content/sources/source_digitalgov.md`
```
---
slug: 'digitalgov'
name: 'Digital.gov'
summary: 'Guidance on building better digital services in government'
domain: 'https://digital.gov'
logo: "digitalgov"
topics: 
  - content-strategy
  - ux
---
```

### Source image logos
Each source has a logo associated with it. This is displayed along with the content.
<img width="791" alt="Screen Shot 2020-06-26 at 11 38 13 AM" src="https://user-images.githubusercontent.com/2197515/85876734-26b2e800-b7a4-11ea-89a6-9b7558f53e28.png">

Logo files are located in the [`static/logos` folder](https://github.com/GSA/digitalgov.gov/tree/main/static/logos). 

If a source does not have a logo listed, the platform will attempt to use the Favicon that Google stores for the site. This usually does not display well and is not preferred. (The code for that logic is in [card-elsewhere.html](https://github.com/GSA/digitalgov.gov/blob/ae1994352b11cc750e7f16d6cb1bbfbf7b133e8e/themes/digital.gov/layouts/news/card-elsewhere.html))
#### Use an existing logo
When creating a new Source, you can use a logo file that is already in this folder. For example, Section508.gov is a GSA property so it uses the GSA logo. In that case, you would use `logo: gsa` in the frontmatter of the source to reference the `gsa_logo.png` file.  

#### Adding a new logo
Before adding a new logo, check to see if we already have a [logo file](https://github.com/GSA/digitalgov.gov/tree/main/static/logos) for the Source. If you're not using and existing logo file for the Source, you'll want to add a new one. This step should be done before created the new markdown file for the Source.

Image requirements:
* image must be 200x200px with a transparent background
* must be named `source-logo.png`. The `-logo.png` piece is essential as it's hard coded in the display of link posts. See: [card-elsewhere.html](https://github.com/GSA/digitalgov.gov/blob/ae1994352b11cc750e7f16d6cb1bbfbf7b133e8e/themes/digital.gov/layouts/news/card-elsewhere.html).
* must be added to the `/static/logos/` folder

After the logo file is added, it can be referenced in the Source markdown file. For example, if you uploaded `digitalgov-logo.png` you would add `logo: "digitalgov"` to the frontmatter in the `source_digital.md` file. [See this in the code](https://raw.githubusercontent.com/GSA/digitalgov.gov/main/content/sources/source_digitalgov.md)
