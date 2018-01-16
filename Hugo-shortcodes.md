
[Hugo's built-in shortcodes](https://gohugo.io/content-management/shortcodes/)

#### Images
`{{< img src="UID" alt="ALT_TEXT" >}}`
- example: `{{< img src="peace-corps-customer-satisfaction" alt="A bar graph showing User Satisfaction: Task Completion vs. Content Comprehension" >}}`


#### Facebook video
`{{< fb-video "FULL_VIDEO_LINK" >}}`
- example: `{{< fb-video "https://www.facebook.com/nih.nccih/videos/1405263649496849/" >}}`

#### YouTube embed
`{{< youtube EMBED_STRING >}}`
- example: `{{< youtube iLD4Bu6I2I8 >}}`

#### Instragram
`{{< instagram PHOTO_ID HIDECAPTION* >}}`
- example: `{{< instagram BWNjjyYFxVx >}}`
- example with hidden caption: `{{< instagram BWNjjyYFxVx hidecaption >}}`

#### Tweet
- `{{< tweet TWEET_ID >}}`
- example: `{{< tweet 877500564405444608 >}}`

#### Internal link
- `{{< link "DESTINATION" >}}`
- by filename: `{{< link "communities.md" >}}`
- by anchor: `{{< link "communities.md#social" >}}`
- by relative url: `{{< link "author/nirmala-ramprasad" >}}`
  - This is useful if the linked file is a generated file (like an author page) with no `.md` file to reference

#### External link
_No shortcode required_

Use standard markdown: `[LINK_TEXT](LINK_URL)`

#### Legacy image
- `{{< legacy-img src="IMAGE_PATH" alt="ALT_TEXT" >}}`
- example: `{{< legacy-img src="/2015/09/600-x-147-howto-icons-left-text.jpg" alt="Icons from FCPCCS toolkit" >}}`

#### Legacy file
- `{{< legacy-file "FILE_PATH" >}}`
- example: `{{< legacy-file "2014/07/metadata-in-drupal-epa.pdf" >}}`

