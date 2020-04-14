
At the moment, images are difficult to add into the site. Mostly because we still need to build in the image upload process through another means.

## Getting started

You'll need:
- Local development environment
- GitHub Desktop
- Terminal

First, check out [the digital.gov repo](https://github.com/GSA/digitalgov.gov/) locally to your computer and follow the [Installation instructions](https://github.com/GSA/digitalgov.gov#installation) to setup the project.

## Processing Images
Starting in the git branch for your change:
1. Add your images in the `/content/images/_inbox/` folder
1. In Terminal, run `gulp img` 
1. After this job has completed you should have output similar to [sample output](https://github.com/GSA/digitalgov.gov/wiki/Adding-Images#sample-output-from-running-gulp-img) below
1. You should find several new files (detailed below) in your working directory. These should be edited and committed to your working git branch. You can see the files that have been added/changed by typing `git status` in your terminal or checking the GitHub Desktop app if you use that.
    * the image *.yml data file which contains info on the image (in the `data/images` folder)
    * a low-resolution copy of the image used for faster page load (located in the `static/img/proxy` folder)
1. Open the files in your text editor and add the `caption` and `alt` information to the `.yml` file for each image. An `alt ` tag is always needed. A `caption` is sometimes needed.
1. You can then update the Front M                         atter in a site page or post to include the image using one of the [hugo shortcodes](https://github.com/GSA/digitalgov.gov/wiki/Hugo-shortcodes)
    * The `UID` for the image is taken from the image `yml` data file
1. Commit the changes and submit a new Pull Request based on the [digital.gov Pull Request workflow](https://github.com/GSA/digitalgov.gov/wiki/Repository-Management#pull-requests).

Once the new image files are submitted and merged into master using a Pull Request, the [digital.gov/images](https://digital.gov/images/) page will upload to show the available images.

## How it Works

Gulp runs a series of actions on the images which clean the file names, create responsive image variants, uploads the images to the Amazon S3 bucket, and creates the data files that will be used in the templates. The files for these gulp actions are in the `config/gulp` folder.

## Known Issues

Processing of .jpg files seems to cause errors. If giving a .jpg file, follow these steps to convert it to .png:
* Save the file to your computer
* Open it in a photo editor (Preview if you're on a Mac)
* Export the file to .png
* Then add the .png file to the `inbox` folder and follow the regular steps for uploading the image

### _Sample output from running `gulp img':_

<details>
  <summary>click to expand</summary>

```
➜  digitalgov.gov git:(master) ✗ gulp img
[12:02:37] Using gulpfile ~/Documents/Projects/digital-gov/digitalgov.gov/gulpfile.js
[12:02:37] Starting 'img'...
[12:02:37] Starting 'img-upload'...
[12:02:37] Starting 'cleanup'...
[12:02:37] Starting 'done'...
[12:02:37] Starting 'upload'...
[12:02:37] Starting 'img-variants'...
[12:02:37] Starting 'img-proxy'...
[12:02:37] Starting 'mkdir'...
[12:02:37] Starting 'mkdir'...
[12:02:37] Starting 'write-data-file'...
[12:02:37] Starting 'write-data-file'...
[12:02:37] Starting 'clean-inbox'...
[12:02:37] Starting 'clean-inbox'...
[12:02:37] Starting 'file-tidy'...
[12:02:37] Starting 'file-tidy'...
[12:02:37] Starting '<anonymous>'...
[12:02:37] Starting '<anonymous>'...
[12:02:37] Finished '<anonymous>' after 68 ms
[12:02:37] Finished 'file-tidy' after 69 ms
[12:02:37] Starting '<anonymous>'...
[12:02:37] Finished '<anonymous>' after 70 ms
[12:02:37] Finished 'file-tidy' after 71 ms
[12:02:37] Starting '<anonymous>'...
[12:02:37] Finished '<anonymous>' after 6.45 ms
[12:02:37] Finished 'clean-inbox' after 77 ms
[12:02:37] Starting '<anonymous>'...
[12:02:37] Finished '<anonymous>' after 7.36 ms
[12:02:37] Finished 'clean-inbox' after 79 ms
[12:02:37] Starting '<anonymous>'...
[12:02:37] Finished '<anonymous>' after 6.79 ms
[12:02:37] Finished 'write-data-file' after 85 ms
[12:02:37] Starting '<anonymous>'...
[12:02:37] Finished '<anonymous>' after 7.06 ms
[12:02:37] Finished 'write-data-file' after 88 ms
[12:02:37] Starting '<anonymous>'...
image file written
image file written
[12:02:37] Finished '<anonymous>' after 6.01 ms
[12:02:37] Finished 'mkdir' after 93 ms
[12:02:37] Starting '<anonymous>'...
[12:02:37] Finished '<anonymous>' after 8.39 ms
[12:02:37] Finished 'mkdir' after 97 ms
[12:02:37] Starting '<anonymous>'...
[12:02:37] gulp-responsive: Created 1 image (matched 1 of 1 image)
[12:02:37] Finished '<anonymous>' after 759 ms
[12:02:37] Finished 'img-proxy' after 859 ms
[12:02:37] gulp-responsive: Created 21 images (matched 1 of 1 image)
[12:02:37] Finished '<anonymous>' after 784 ms
[12:02:37] Finished 'img-variants' after 878 ms
[12:02:37] Starting '<anonymous>'...
starting upload
[12:02:38] Uploading .....  train-track_bw.jpeg
[12:02:38] Uploading .....  train-track_bu.jpeg
[12:02:38] Uploading .....  train-track_w200bw.webp
[12:02:38] Uploading .....  train-track_w200.jpeg
[12:02:38] Uploading .....  train-track.jpeg
[12:02:38] Uploading .....  train-track.webp
[12:02:38] Uploading .....  train-track_w400bw.webp
[12:02:38] Uploading .....  train-track_w400bw.jpeg
[12:02:38] Uploading .....  train-track_w400.jpeg
[12:02:38] Uploading .....  train-track_bw.webp
[12:02:38] Uploading .....  train-track_w600.webp
[12:02:38] Uploading .....  train-track_w400.webp
[12:02:38] Uploading .....  train-track_w200bw.jpeg
[12:02:38] Uploading .....  train-track_w800.webp
[12:02:38] Uploading .....  train-track_w600.jpeg
[12:02:38] Uploading .....  train-track_w600bw.jpeg
[12:02:38] Uploading .....  train-track_w600bw.webp
[12:02:38] Uploading .....  train-track_w800.jpeg
[12:02:38] Uploading .....  train-track_w800bw.jpeg
[12:02:38] Uploading .....  train-track_w200.webp
[12:02:38] Uploading .....  train-track_w800bw.webp
[12:02:38] Uploaded! .....  train-track_bu.jpeg
[12:02:38] Uploaded! .....  train-track_w200bw.jpeg
[12:02:38] Uploaded! .....  train-track_w200.webp
[12:02:38] Uploaded! .....  train-track_w400.webp
[12:02:38] Uploaded! .....  train-track_w400bw.webp
[12:02:38] Uploaded! .....  train-track_w200bw.webp
[12:02:38] Uploaded! .....  train-track_w600bw.webp
[12:02:38] Uploaded! .....  train-track_w200.jpeg
[12:02:38] Uploaded! .....  train-track_w400bw.jpeg
[12:02:38] Uploaded! .....  train-track_w400.jpeg
[12:02:38] Uploaded! .....  train-track_bw.jpeg
[12:02:38] Uploaded! .....  train-track_w600.webp
[12:02:38] Uploaded! .....  train-track_w600.jpeg
[12:02:39] Uploaded! .....  train-track_w600bw.jpeg
[12:02:39] Uploaded! .....  train-track_w800bw.webp
[12:02:39] Uploaded! .....  train-track_w800.webp
[12:02:39] Uploaded! .....  train-track_w800.jpeg
[12:02:39] Uploaded! .....  train-track_w800bw.jpeg
[12:02:39] Uploaded! .....  train-track.webp
[12:02:39] Uploaded! .....  train-track_bw.webp
[12:02:39] Uploaded! .....  train-track.jpeg
[12:02:39] Finished '<anonymous>' after 1.44 s
[12:02:39] Finished 'upload' after 2.32 s
[12:02:39] Starting '<anonymous>'...
[12:02:39] Finished '<anonymous>' after 2.99 ms
[12:02:39] Finished 'done' after 2.32 s
[12:02:39] Starting '<anonymous>'...
[12:02:39] Finished '<anonymous>' after 8.49 ms
[12:02:39] Finished 'cleanup' after 2.33 s
[12:02:39] Finished 'img-upload' after 2.33 s
[12:02:39] Finished 'img' after 2.34 s
```
</details>