
At the moment, images are difficult to add into the site. Mostly because we still need to build in the image upload process through another means.

**Requirements**
- Local Development
- Gulp
- GitHub Desktop

**How to**

1. Check out the repo locally to your computer
2. Add your images in the `/content/images/_inbox/ folder`
3. In Terminal, run `gulp process-img` — this will cut all the image sizes you need, upload them to S3 (the cloud) and create the data files in your repo that will be used in the templates.