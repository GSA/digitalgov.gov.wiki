## How to upload a PDF

### File naming
Follow these criteria to name your files:

- All letters should be lower case (use `selfie-sara-cope` not `selfie-Sara-Cope` and not `selfieSaraCope`)
- Do not include spaces between words (use `my-image-file` not `my image file`)

### Stage 1: Add the .pdf(s)
1. Create a new branch 
1. Go to https://github.com/GSA/digitalgov.gov/tree/main/static/pdf (open in a new tab)
1. Select `Add File` -> `Upload File` and upload your PDF. **Note:** ensure there are no spaces or characters in your file name _(e.g. bananas-are-great.pdf)_
1. Commit the change in your own branch that you created
1. Create a pull request (PR) to add the PDF(s)
1. Request that the PR be reviewed and merged

After that pull request is merged, your PDF will be available at: **https://digital.gov/pdf/FILENAME.pdf**

### Stage 2: Linking to the PDF(s)
1. Find the page you want to add your PDF to
2. Add a markdown formatted link to the PDF that includes the file size and number of pages after the link (see example below)
3. Create a pull-request that will add the PDF link to the page

---

### Examples

**markdown:**
```
[link text](https://digital.gov/pdf/FILENAME.pdf) (PDF, 372 KB, 8 pages)
```
**link:**<br/>
[link text](#) (PDF, 372 KB, 8 pages)
