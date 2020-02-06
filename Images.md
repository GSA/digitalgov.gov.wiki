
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

1. Add your images in the `/content/images/_inbox/` folder
1. In Terminal, run `gulp img` — this will cut all the image sizes you need, upload them to S3 (the cloud) and create the data files in your repo that will be used in the templates.
1. After this job has completed you should have output similar to sample output below.
1. You should find several new files in your working directory (detailed below). These should be committed in your working git branch.
  - the image *.yml data file which contains info on the image (in the `data/images` folder)
  - a low-resolution copy of the image used for faster page load (located in the `static/img/proxy` folder)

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

## How it Works

1. Gulp runs a series of actions on the images which include cleaning the file names, creates responsive image variants, and uploading them to the Amazon S3 bucket. The files for these are in the `config/gulp` folder.