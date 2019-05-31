
[Hugo's built-in shortcodes](https://gohugo.io/content-management/shortcodes/)

#### Images
`{{< img src="UID" alt="ALT_TEXT" >}}`
- example: `{{< img src="peace-corps-customer-satisfaction" alt="A bar graph showing User Satisfaction: Task Completion vs. Content Comprehension" >}}`

#### Images, Right Aligned
`{{< img-right src="UID" alt="ALT_TEXT" >}}`
- example: `{{< img-right src="peace-corps-customer-satisfaction" alt="A bar graph showing User Satisfaction: Task Completion vs. Content Comprehension" >}}`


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
- `{{< ref "DESTINATION" >}}`
- by filename: `{{< ref "communities.md" >}}`
- by anchor: `{{< ref "communities.md#social" >}}`
- by relative url: `{{< linkref"author/nirmala-ramprasad" >}}`
  - This is useful if the linked file is a generated file (like an author page) with no `.md` file to reference

#### External link
_No shortcode required_

Use standard markdown: `[LINK_TEXT](LINK_URL)`

#### Legacy image
- `{{< legacy-img src="IMAGE_PATH" alt="ALT_TEXT" >}}`
- example: `{{< legacy-img src="/2015/09/600-x-147-howto-icons-left-text.jpg" alt="Icons from FCPCCS toolkit" >}}`

#### Legacy image right
- `{{< legacy-img-right src="IMAGE_PATH" alt="ALT_TEXT" >}}`
- `{{< legacy-img-right src="2016/07/250-x-444-FEMA-app-Heat-Advisory-pg-1-for-Washington-DC-area-July-25th-2016.jpg" alt="Screen capture of the FEMA app's Heat Advisory for the Washington, DC area on July 25, 2016." >}}`

#### Legacy file
- `{{< legacy-file "FILE_PATH" >}}`
- example: `{{< legacy-file "2014/07/metadata-in-drupal-epa.pdf" >}}`

