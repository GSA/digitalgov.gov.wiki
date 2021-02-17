Archiving News posts
* Remove any references to the post in any other content
    * Search for the post slug to find these references. They will look like: `{{< ref "2015-03-12-the-new-fedramp-gov-is-here.md" >}}`
    * If these references don’t get removed, the Hugo build will fail
* Add an `expirydate` in the post front matter
* Add an alias to redirect the page to another piece of content if needed


*Note: this only seems to work for News content items, need to investigate how to best archive other pieces of content