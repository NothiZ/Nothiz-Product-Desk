# User guide

**English** · [简体中文](user-guide.zh-CN.md) · [Back to README](../README.md)

The app interface is in Chinese; button names are shown in Chinese where they matter.

## Workflow

The screenshots show a cigar-cabinet job as an example: **30 candidates** found, **16 products** selected, and **15 products** passed the image check and got details.

### 1. Product search

- Enter keywords. You can also set a category name, a code prefix, the number of search pages, a candidate limit, and title filter words. When the candidate limit or the last page is reached, the app saves the candidates found so far.
- When the search finishes, click "Open candidate image wall". In the browser you can see the local main images with sharpness labels, open a larger view, and tick items across pages.
- Click "Export selected" to download a CSV, then go back to the desktop app and click "Import selected results". The app checks product IDs and links against the current candidates, assigns product codes, and creates this job's `选品结果.xlsx`. The rest of the workflow uses this job sheet.

<p align="center">
  <a href="../assets/screenshots/candidate-wall.png"><img src="../assets/screenshots/candidate-wall.png" alt="Offline candidate image wall with main image, title, resolution, sharpness and a tick box" width="100%" /></a>
</p>
<p align="center"><sub>The image wall opens offline. Sharpness labels are there to help manual selection.</sub></p>

### 2. Image collection

After the import, the app opens "Image collection" with this job's sheet loaded. Choose an image mode, confirm the sharpness threshold and the save folder, then click "Start collection".

| Image mode | What is collected | Default pass condition |
| --- | --- | --- |
| Regular product images | The first 5 main images | At least 4 clear images, shortest side no less than 600 px |
| Flat-lay images | Up to 8 candidate images, for manual picking | At least 2 clear images, shortest side no less than 600 px |

The app checks resolution and sharpness. Whether the image content is right still needs a human check. Images are saved by "category / product code", named `01.jpg`, `02.jpg` and so on. A product that fails the check but has saved images gets `-跳过` ("skipped") added to its folder name, for example `CH01-跳过`.

Collection status and clear-image counts are written back to the job sheet. If you change the number of clear images or the shortest side, a resumed run re-evaluates against the new rule. When you use a different save location, pick an empty folder for this job.

<p align="center">
  <a href="../assets/screenshots/image-output-folders.png"><img src="../assets/screenshots/image-output-folders.png" alt="File Explorer showing image folders by product code, with CH01 carrying the skipped marker" width="560" /></a>
</p>
<p align="center"><sub>Folders follow the product code. A folder that failed the check but has images carries the "skipped" marker.</sub></p>

### 3. Details generation

On the image collection page, click "Go to details generation" (去生成详情). The app processes only products marked as completed, and keeps the product codes from the job sheet. You can also import your own `.xlsx` link sheet; the first row should use the column name `链接` ("link"), with one product detail page link per row.

Choose the AI service, model and template, then click "Start generation". The output goes to the same folder as the input by default, with `_详情.xlsx` added to the file name. Click "Choose folder" to change it. If a file with the same name belongs to another job, the app asks you to pick another folder.

| Setting or field | Notes |
| --- | --- |
| Details template | Template 1 uses a Key: Value list. Template 2 is split into Details and Specifications. |
| Collected price and listing price | The listing price defaults to **1.25 ×** the collected price, and the multiplier can be changed. Both ends of a price range are calculated separately. |
| Specs and bilingual copy | Outputs color, size and other specs, plus Chinese and English titles and descriptions. |
| Needs review and failure reason | The review column marks matched flagged words for manual checking. The failure-reason column records collection, API or missing-copy problems. |

<p align="center">
  <a href="../assets/screenshots/details-excel.png"><img src="../assets/screenshots/details-excel.png" alt="Generated Excel with product code, collected price, listing price, bilingual descriptions and specs" width="100%" /></a>
</p>
<p align="center"><sub>The details sheet keeps the original product codes, so you can find the matching images by code. In this example CH01 did not pass, so the sheet starts at CH02.</sub></p>

More detail on review flags, stop and resume, and data location is in the [desktop usage notes](../DESKTOP_USAGE.txt) (Chinese).

## Taobao and Tmall login

Taobao and Tmall share one login flow. If a verification code is needed, keep "Show browser" on, complete the check, then return to the app and click "Continue". Product specs follow the options listed on the page, and real stock is whatever the platform shows.

## Where files are saved

After you pick a parent folder on first launch, the app creates `ProductDetailsDesktop` inside it. Each sourcing batch gets its own job folder and its own numbering. With default paths, the main files of one complete job look like this.

```text
ProductDetailsDesktop/
└─ jobs/
   └─ <job time>_选品搜索/
      ├─ candidates.html          candidate image wall
      ├─ candidates/              candidate main images
      ├─ 选品结果.xlsx             selection record and image collection status
      ├─ 图片/                    saved by category and product code
      └─ 选品结果_详情.xlsx        generated bilingual details sheet
```

If the output file is open in Excel on the final save, the app tries a free `_backup.xlsx` or a numbered backup name, and shows where it actually saved.

## FAQ

**Why are there fewer results than the pages or candidate limit I set?**
Pages and candidate count are upper limits. When the last page is reached, the app saves whatever it found, and title filtering and de-duplication also affect the final number.

**What should I check if the CSV import fails?**
Use the CSV exported from the image wall that is currently open. The app checks that product IDs and links appear in the current candidates. Once the import is confirmed, you only need to keep the Excel files in the job folder.

## Roadmap

- [ ] Browser verification: reduce repeat checks and resume collection automatically after verification.
- [ ] Configurable blocked terms: let users set the list of terms to avoid in generated product details.
- [ ] Product page validation: check that links point to valid product detail pages before collection.
- [ ] More platforms: add collection support for Amazon, 1688 and other platforms over time.
- [ ] Image screening: use a vision model to identify product-focused images and filter out factory and workshop photos.
