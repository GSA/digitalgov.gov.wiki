
At the moment, images are difficult to add into the site. Mostly because we still need to build in the image upload process through another means.

## Getting set-up / Installation

You'll need:
- Local Development
- GitHub Desktop
- Terminal

1. Check out [our repo](https://github.com/GSA/digitalgov.gov/) locally to your computer
1. Navigate to the site folder in Terminal
1. Run `npm install` to ensure you have the right packages for processing images
1. add our `.env` file to the root of the repo with the correct AWS credentials

## Processing Images

1. Add your images in the `/content/images/_inbox/ folder`
1. In Terminal, run `gulp img` — this will cut all the image sizes you need, upload them to S3 (the cloud) and create the data files in your repo that will be used in the templates.