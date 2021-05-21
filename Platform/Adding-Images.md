Ways to add images to the digital.gov site:
1. [Process images locally on your machine](#processing-images-locally)
1. [Via the Workflow tool](#via-the-workflow-tool)
1. [Via GitHub and CircleCi](#Via-GitHub-and-CircleCI)

## How it Works

The platform uses an automation ran by the tool Gulp to process images. Gulp runs a series of actions on the images which cleans the file names, creates responsive image variants, uploads the images to the Amazon S3 bucket, and creates the data files that will be used in the templates. The files for these gulp actions are in the `config/gulp` folder.

This image processing automation is kicked off when the tool detects files in the `/content/images/_inbox/` folder. 

When the automation is ran, it creates 2 new files:
1. A low fidelity version of the image which is uploaded as a .jpeg to the `static/img/` folder
1. A YAML file which includes information about the image. This is where you must add the Alt text information


## Known Issues

Processing of .jpg files seems to cause errors. If giving a .jpg file, follow these steps to convert it to .png:
* Save the image file to your computer
* Open it in a photo editor (Preview if you're on a Mac)
* Export the file to .png
* Then add the .png file to the `inbox` folder and follow the regular steps for uploading the image

## Image file naming

Follow these criteria to name your image
- all letters should be lower case (use `selfie-sara-cope` not `selfie-Sara-Cope`and not `selfieSaraCope`)
- do not include spaces between words (use `my-image-file` not `my image file`)


## Processing Images Locally
### Getting started

You'll need:
- Local development environment
- GitHub Desktop
- Terminal

First, check out [the digital.gov repo](https://github.com/GSA/digitalgov.gov/) locally to your computer and follow the [Installation instructions](https://github.com/GSA/digitalgov.gov#installation) to setup the project.

Starting in the git branch for your change:
1. Start the site build by running `npm start`
1. Find the image you want to upload and name it properly before moving it to the images folder
1. Add your images in the `/content/images/_inbox/` folder, this will kick of a gulp task to process the image
1. After this job has completed you should have output similar to [sample output](https://github.com/GSA/digitalgov.gov/wiki/Adding-Images#sample-output-from-running-gulp-img) below
1. You should find several new files (detailed below) in your working directory. These should be edited and committed to your working git branch. You can see the files that have been added/changed by typing `git status` in your terminal or checking the GitHub Desktop app if you use that.
    * the image *.yml data file which contains info on the image (in the `data/images` folder)
    * a low-resolution copy of the image used for faster page load (located in the `static/img/proxy` folder)
1. Open the files in your text editor and add the `caption` and `alt` information to the `.yml` file for each image. An `alt ` tag is always needed. A `caption` is sometimes needed.
1. You can then update the Front Matter in a site page or post to include the image using one of the [hugo shortcodes](https://github.com/GSA/digitalgov.gov/wiki/Hugo-shortcodes)
    * The `UID` for the image is taken from the image `yml` data file
1. Commit the changes and submit a new Pull Request based on the [digital.gov Pull Request workflow](https://github.com/GSA/digitalgov.gov/wiki/Repository-Management#pull-requests).

Once the new image files are submitted and merged into master using a Pull Request, the [digital.gov/images](https://digital.gov/images/) page will upload to show the available images.


## Via GitHub and CircleCI
1. create your content page (in the workflow tool, on GitHub, or locally) and commit/push changes to GitHub
1. select your new branch in GitHub
1. add the images to the `/content/images/_inbox/` folder
1. commit those changes
1. edit the .yml to add the alt text
1. use the shortcode from the .yml file to insert the image into your page (by editing the page in the branch)

## Via the Workflow Tool
1. `Upload`
1. `Add Selected`
1. `Save` (this creates a new Pull Request in GitHub)   
  a. in the Files Changed list of your PR, you should see your image file(s) and  a markdown, `.md`, file
1. WAIT for the CircleCI job on the PR to finish; this runs the Gulp automation to process the image files
1. Merge your changes  
  a. if you already have a branch started in GitHub with the associated content, then you can merge this new branch into your content branch  
  b. if you have not yet started a branch in GitHub for your new content, then merge this image branch to production (`main`) before starting the content branch so the image will be available in the workflow tool to add to your new content



### _Sample output from running `gulp img':_

<details>
  <summary>click to expand</summary>

```
Change detected, rebuilding site.
2020-05-19 12:55:11.496 -0400
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/originals/test-file.png": CREATE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/to-process/test-file.png": CREATE
Data changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/data/images/test-file.yml": WRITE
Total in 1530 ms
[12:55:14] gulp-responsive: Created 1 image (matched 1 of 1 image)
[12:55:14] Finished '<anonymous>' after 3.59 s
[12:55:14] Finished 'img-proxy' after 3.65 s
[12:55:14] gulp-responsive: Created 33 images (matched 1 of 1 image)
[12:55:14] Finished '<anonymous>' after 3.68 s
[12:55:14] Finished 'img-variants' after 3.75 s
[12:55:14] Starting '<anonymous>'...
starting upload
[12:55:14] Uploading .....  test-file_bu.jpeg
[12:55:14] Uploading .....  test-file_bw.webp
[12:55:14] Uploading .....  test-file_w1200bw.png
[12:55:14] Uploading .....  test-file.webp
[12:55:14] Uploading .....  test-file.png
[12:55:14] Uploading .....  test-file_w1600bw.png
[12:55:14] Uploading .....  test-file_w1200.webp
[12:55:14] Uploading .....  test-file_w1200.png
[12:55:15] Uploading .....  test-file_w2400.webp
[12:55:15] Uploading .....  test-file_w200.png
[12:55:15] Uploading .....  test-file_w1600.webp
[12:55:15] Uploading .....  test-file_w1600bw.webp
[12:55:15] Uploading .....  test-file_bw.png
[12:55:15] Uploading .....  test-file_w1200bw.webp
[12:55:15] Uploading .....  test-file_w2400bw.png
[12:55:15] Uploading .....  test-file_w1600.png
[12:55:15] Uploading .....  test-file_w200.webp
[12:55:15] Uploading .....  test-file_w2400bw.webp
[12:55:15] Uploading .....  test-file_w200bw.png
[12:55:15] Uploading .....  test-file_w200bw.webp
[12:55:15] Uploading .....  test-file_w400.png
[12:55:15] Uploading .....  test-file_w600bw.webp
[12:55:15] Uploading .....  test-file_w2400.png
[12:55:15] Uploading .....  test-file_w400.webp
[12:55:15] Uploading .....  test-file_w600.webp
[12:55:15] Uploading .....  test-file_w600.png
[12:55:15] Uploading .....  test-file_w800.png
[12:55:15] Uploading .....  test-file_w800bw.webp
[12:55:15] Uploading .....  test-file_w800.webp
[12:55:15] Uploading .....  test-file_w600bw.png
[12:55:15] Uploaded! .....  test-file_bu.jpeg
[12:55:15] Uploading .....  test-file_w400bw.webp
[12:55:15] Uploading .....  test-file_w800bw.png
[12:55:15] Uploading .....  test-file_w400bw.png
[12:55:15] Uploaded! .....  test-file_w200.webp
[12:55:15] Uploaded! .....  test-file_w1200.webp
[12:55:15] Uploaded! .....  test-file_w200bw.webp
[12:55:16] Uploaded! .....  test-file_w2400.webp
[12:55:16] Uploaded! .....  test-file.png
[12:55:16] Uploaded! .....  test-file_w200bw.png
[12:55:16] Uploaded! .....  test-file_w200.png
[12:55:16] Uploaded! .....  test-file_w600bw.webp
[12:55:16] Uploaded! .....  test-file_w400bw.webp
[12:55:16] Uploaded! .....  test-file_w400.webp
[12:55:16] Uploaded! .....  test-file_w800.webp
[12:55:16] Uploaded! .....  test-file_w400.png
[12:55:16] Uploaded! .....  test-file_w800bw.webp
[12:55:16] Uploaded! .....  test-file_w1200bw.webp
[12:55:17] Uploaded! .....  test-file_w1600.webp
[12:55:17] Uploaded! .....  test-file_w800bw.png
[12:55:17] Uploaded! .....  test-file_w400bw.png
[12:55:17] Uploaded! .....  test-file_w600.webp
[12:55:17] Uploaded! .....  test-file_w1600bw.webp
[12:55:17] Uploaded! .....  test-file_bw.webp
[12:55:17] Uploaded! .....  test-file_w600bw.png
[12:55:17] Uploaded! .....  test-file.webp
[12:55:17] Uploaded! .....  test-file_w600.png
[12:55:17] Uploaded! .....  test-file_w2400bw.webp
[12:55:17] Uploaded! .....  test-file_w800.png
[12:55:17] Uploaded! .....  test-file_w1200bw.png
[12:55:18] Uploaded! .....  test-file_bw.png
[12:55:18] Uploaded! .....  test-file_w1200.png
[12:55:18] Uploaded! .....  test-file_w1600bw.png
[12:55:18] Uploaded! .....  test-file_w1600.png

Change detected, rebuilding site.
2020-05-19 12:55:18.506 -0400
[12:55:18] Uploaded! .....  test-file_w2400.png
[12:55:19] Uploaded! .....  test-file_w2400bw.png
[12:55:19] Finished '<anonymous>' after 4.93 s
[12:55:19] Finished 'upload' after 8.67 s
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 3.7 ms
[12:55:19] Finished 'done' after 8.68 s
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 9.99 ms
[12:55:19] Finished 'cleanup' after 8.69 s
[12:55:19] Finished 'img-upload' after 8.69 s
[12:55:19] Finished 'img' after 8.69 s
[12:55:19] Starting 'img'...
[12:55:19] Starting 'img-upload'...
[12:55:19] Starting 'cleanup'...
[12:55:19] Starting 'done'...
[12:55:19] Starting 'upload'...
[12:55:19] Starting 'img-variants'...
[12:55:19] Starting 'img-proxy'...
[12:55:19] Starting 'mkdir'...
[12:55:19] Starting 'mkdir'...
[12:55:19] Starting 'write-data-file'...
[12:55:19] Starting 'write-data-file'...
[12:55:19] Starting 'clean-inbox'...
[12:55:19] Starting 'clean-inbox'...
[12:55:19] Starting 'file-tidy'...
[12:55:19] Starting 'file-tidy'...
[12:55:19] Starting '<anonymous>'...
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 4.21 ms
[12:55:19] Finished 'file-tidy' after 8.01 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 4.41 ms
[12:55:19] Finished 'file-tidy' after 4.62 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 1.22 ms
[12:55:19] Finished 'clean-inbox' after 9.63 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 2.66 ms
[12:55:19] Finished 'clean-inbox' after 11 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 3.96 ms
[12:55:19] Finished 'write-data-file' after 14 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 2.66 ms
[12:55:19] Finished 'write-data-file' after 14 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 4.83 ms
[12:55:19] Finished 'mkdir' after 19 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 4.73 ms
[12:55:19] Finished 'mkdir' after 19 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 3.54 ms
[12:55:19] Finished 'img-variants' after 23 ms
[12:55:19] Finished '<anonymous>' after 4.13 ms
[12:55:19] Finished 'img-proxy' after 23 ms
[12:55:19] Starting '<anonymous>'...
starting upload
[12:55:19] Finished '<anonymous>' after 2.02 ms
[12:55:19] Finished 'upload' after 26 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 987 μs
[12:55:19] Finished 'done' after 27 ms
[12:55:19] Starting '<anonymous>'...
[12:55:19] Finished '<anonymous>' after 340 μs
[12:55:19] Finished 'cleanup' after 28 ms
[12:55:19] Finished 'img-upload' after 28 ms
[12:55:19] Finished 'img' after 28 ms

Change detected, rebuilding site.
2020-05-19 12:55:19.495 -0400
Total in 26245 ms
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/uploaded/test-file.png": CREATE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/originals/test-file.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_bw.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w1200.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w1200.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w1200bw.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w1200bw.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w1600.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w1600.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w1600bw.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w1600bw.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w200.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w200.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w200bw.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w200bw.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w2400.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w2400.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w2400bw.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w2400bw.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_bu.jpeg": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_bw.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w400.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w400.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w400bw.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w600.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w600.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w400bw.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w600bw.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w600bw.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w800.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w800.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w800bw.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file_w800bw.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed/test-file.webp": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/to-process/test-file.png": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/to-process": REMOVE|WRITE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working": REMOVE|WRITE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/originals": REMOVE
Source changed "/Users/sarassassin/Documents/Projects/digital-gov/digitalgov.gov/content/images/_working/processed": REMOVE
Total in 28181 ms
```
</details>