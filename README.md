# Website Image Downloader (Python, Tkinter)

> Small program that shows all images of a website and downloads the selected ones.

## Origin

Based on a repository by [ranim699](https://github.com/ranim699).

## What it does

You enter a URL and a target folder. The program finds all `<img>` elements, shows thumbnails with checkboxes and saves the selected images with a random file name (e.g. `image_3fa9c2d1.jpg`). Scanning and downloading run in their own threads so the window does not freeze.

## Tech stack

| Technology | Used for |
|---|---|
| Python | Programming language. |
| Tkinter | Window with input fields and a scrollable preview. |
| requests + BeautifulSoup | Load the page and find the images. |
| Pillow | Create thumbnails. |

## Project structure

| Path | Content |
|---|---|
| `images_scrapper.py` | The whole program (about 230 lines, class `ImageScraperGUI`). |
| `scan_website()` | Loads the page and collects the image URLs. |
| `download_images()` | Saves the selected images. |

## How to run

1. Run `pip install requests beautifulsoup4 Pillow`.
2. Run `python images_scrapper.py`.

## Key concepts

- Web scraping basics: load HTML, find elements, turn relative into absolute URLs.
- Event-driven GUI programming (button clicks).
- Writing files.

## Known issues

- Legal: respect `robots.txt` and the copyright of the images.

## Ideas for improvements

- Filter by image size or file type.
- Progress bar and download as ZIP.
- Save the image list (URL, size) as CSV or in SQLite.

## My changes

- _(describe here what you built or improved yourself)_
