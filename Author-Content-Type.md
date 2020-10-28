Each content piece on digital.gov can have one or more Author. In order to be added as an Author, the person must first have an Author page created. The best way to do that is by using the Netlify Workflow at digital.gov/workflow.

Author pages are saved in the [`content/authors`](https://github.com/GSA/digitalgov.gov/tree/main/content/authors) folder.


An example author page:

```
---
display_name: Sara Cope
first_name: Sara
last_name: Cope
# List your pronoun(s) if you want them displayed alongside your name.
# If blank, we'll use just your name. Learn more http://mypronouns.org
pronoun: she/her
# If you include an email address, it will be displayed on your profile page
email: sara.cope@gsa.gov
# Keep it under 50 words and only one paragraph
bio: Sr. Engineer, Open Source and Innovations at Digital.gov
# Where can people learn more about your work?
# Provide a full URL [e.g. 'https://www.example.gov/']
bio_url: null
# e.g. U.S. General Services Administration
agency_full_name: U.S. General Services Administration
# Agency Acronym [e.g., GSA]
agency: GSA
# Tell us where you live and work [e.g. 'New York City' or 'Portland, OR']
location: Dayton, OH
# [e.g. 'jeremyzilar'] — A GitHub account will allow you to edit pages on Digital.gov.
# Also, the image used in your GitHub account can be used to populate your digital.gov profile photo.
# Learn more about getting a Github account at [URL]
#
github: saracope
# See [URL] for a full list of profile photo options
profile_photo: github
twitter: sarassassin
facebook: ""
instagram: ""
linkedin: saracope
youtube: ""
slug: sara-cope
---
```

Some things to note: 
* the bio should only be a single paragraph and should be kept to only a few sentences
* the author avatar is pulled in from a linked github account
* social media accounts need only to include the username, not the full profile URL

All Authors can be viewed at [digital.gov/authors](https://digital.gov/authors/).

