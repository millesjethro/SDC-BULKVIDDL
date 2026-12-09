# SDC Bulk Video Downloader

<!-- windows-preview:start -->
**Windows Preview 6** · [Download Windows x64 ZIP](https://github.com/millesjethro/SDC-BULKVIDDL/releases/download/windows-preview-6/SDC-BULKVIDDL-Windows-x64.zip) · [Release notes](https://github.com/millesjethro/SDC-BULKVIDDL/releases/tag/windows-preview-6)
<!-- windows-preview:end -->

A Windows app for queuing social media downloads, choosing media from supported posts, and saving the results to a folder or ZIP.

## Get started

1. Extract the entire Windows ZIP to a writable folder. Keep the files and folders together.
2. Open **Video Bulk Downloader.exe**. The queue opens in an Edge or Chrome app window, or in your default browser.
3. Paste a share link and click **Add Video**. You can also paste or drop a list of links or import a spreadsheet.
4. Choose which media to save on the queue card, when a picker is available. Click the filename field on a card to rename the item.
5. Choose a download folder, set the output name, and select **ZIP** or **NOT ZIP**. Click **Download**.

The ZIP bundles Python, yt-dlp, gallery-dl, browser-cookie3, FFmpeg, the Excel template, and the Chrome companion. Windows x64 and a browser are required. Python setup and PATH changes are unnecessary.

## What it can download

| Platform | Supported downloads |
| --- | --- |
| YouTube, TikTok, Reddit, Vimeo, and other yt-dlp sites | Videos from supported links. Availability and quality depend on what the site exposes for that link. |
| X / Twitter | Videos and GIFs from public posts. Original-post media starts selected. Quoted-post media can be selected separately. GIFs save as looping MP4s. |
| Instagram | Reels, videos, photos, carousels, Stories, and **video-only Highlights**. Choose individual media in supported collections. A post link with `?img_index=` targets that slide. Stories and Highlights must be viewable by your account. |
| Threads | Photos and videos in supported posts. Connect Threads in Chrome when the post requires sign-in, then choose the media on the queue card. |
| Facebook | Supported video and Reel links. Numeric links such as `/username/posts/123:0` are converted to `/reel/123`. For a direct Facebook Story link, the experimental downloader can save one video when the signed-in Story page provides a direct MP4. Photo Stories and full Facebook Highlights are outside that feature's coverage. |

## Connect the Chrome companion

Use **SDC Bulk Downloader Companion** when a supported Instagram, Threads, or Facebook link needs the session from the Chrome profile where you can view it.

1. Open `chrome://extensions` in Chrome and enable **Developer mode**.
2. Click **Load unpacked** and select the **Chrome Extension** folder from the extracted Windows ZIP. When upgrading from an older companion, load the folder from the new ZIP.
3. In the same Chrome profile, sign in to the platform and open the post, Story, or Highlight to confirm you can view it.
4. In the downloader, click **Connect Chrome** to copy a one-time code.
5. Open the **SDC Bulk Downloader Companion** extension. Choose **Instagram**, **Threads**, or **Facebook**, paste the code, and click **Send to Downloader**.
6. Return to the queue and add the link, or click **Retry** on the failed item. Generate a fresh code for each platform you connect.

The app keeps platform sessions separately in memory until it exits. If a code expires, click **Connect Chrome** again. If the platform signs you out, sign back in through Chrome and reconnect. Deleted or expired posts may remain unavailable.

## Import links from Excel or CSV

Click **Open Excel template** to open the reusable `Queue Template.xlsx`. Enter links starting on **row 2**, save the workbook, and click **Import**. Use **Browse Excel file** to select an existing workbook or CSV.

| Column | Enter |
| --- | --- |
| A · URL | One share link per row |
| B · From | Optional first posting date for an Instagram Highlight |
| C · Through/To | Optional last posting date for an Instagram Highlight |
| D · File Name | Optional filename override |

Dates can be Excel date cells or `YYYY-MM-DD`. Both endpoints are inclusive, and a blank end date means today. Legacy two-column sheets and CSVs use **URL** and **File Name**.

For a Highlight added by hand, set **Highlights** and **To** before adding the link. Remove and re-add the link to change its range. Date filtering uses your Windows time zone.

## File names and download options

- **File name date format** offers **January 16, 2001**, **2001-01-16**, and **01-16-2001**. The app uses the posted date when available and `UNKNOWN` otherwise. Exact timestamps use your computer’s local time. The app keeps date-only metadata as supplied by the platform.
- **Farmers File Naming** adds the platform and capture date. For example, `YouTube video captured 12-09-2026, and posted 01-16-2001`. The selected format applies to both automatically generated dates.
- **Quality** defaults to **720p** on new setups. You can change it in the queue. The available resolutions depend on the source.
- **High-res** uses FFmpeg to combine separate video and audio streams when applicable. **Parallel** controls how many queue items download at once.
- **ZIP** packages the results into one archive. **NOT ZIP** saves them in a subfolder. The folder name field names that output.
- The local server stops after **15 minutes of inactivity** and allows active downloads to finish.

## Troubleshooting

- **A post requires login.** Confirm it opens in Chrome, connect the matching platform, then retry the queue item.
- **A Highlight is empty.** Check the date range and confirm the Highlight has video clips you can view.
- **A public link fails.** Use the app’s yt-dlp update button and retry. If the link still fails, check whether it opens in your browser.
- **The preview ZIP is older than a source change.** Download the newest published Windows preview from the link at the top of this page. GitHub publishes Windows ZIP updates as releases.

[Windows quick-start notes](README.txt) · [All releases](https://github.com/millesjethro/SDC-BULKVIDDL/releases)
