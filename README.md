# WordPress XML to CSV Processor

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A tool that processes WordPress XML export files and extracts content into a structured CSV format for further processing, AI ingestion, or content migration.

## Overview

The processor script (`xml_to_csv.py`) parses WordPress export XML files and extracts the following information for each post:

- **Title**: The post title
- **Slug**: The URL-friendly slug of the post
- **Content**: The main content of the post (cleaned of HTML tags and recognized shortcodes)
- **Date**: The publication date
- **URL**: The full URL of the post
- **Status**: Publication status (published, draft, etc.)
- **Category**: Categories assigned to the post
- **Tags**: Tags assigned to the post

## Getting the WordPress Export File

In your WordPress admin: **Tools → Export → Posts → Download Export File**

Save the export in a private input folder **outside this repository**. Even a posts-only export can include unpublished text and personal data. Keep the CSV outside the checkout too.

## Project Structure

```text
text-processing/
├── LICENSE           # MIT License
├── README.md         # This documentation file
├── tests/            # Synthetic test cases
├── requirements.txt  # Project dependencies
└── xml_to_csv.py     # Main processing script
```

## Requirements

- A maintained Python 3 release (for example, Python 3.12) with pip
- `defusedxml` for safely parsing WordPress XML exports

## Installation

Clone the repository:

```bash
git clone https://github.com/tobyrosen/text-processing.git
cd text-processing
```

Create a virtual environment and install the runtime dependency. On Windows, activate it with `.venv\Scripts\activate`.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Usage

Use an input folder containing only the exports you want to process. Create the output directory first.

```bash
python xml_to_csv.py --input-dir "$HOME/private/wp-exports" --output-file "$HOME/private/posts.csv"
```

With no arguments, the script reads `Raw_XML/` and writes `processed_content.csv` beside the script. Prefer those defaults for synthetic examples only.

- A successful run replaces the destination atomically. A valid empty `<channel>` produces a header-only CSV.
- Malformed XML, a missing `<channel>` or a skipped item causes exit code 1 and preserves an existing destination. If there are no good rows, no new file is created.
- For a mixed batch with good rows and a new destination, the script saves the good rows as partial output using a hard link and still exits 1. Check stderr, correct the input and rerun before using the CSV.

## Output Format

| Column   | Description                                      |
| -------- | ------------------------------------------------ |
| Title    | Post title                                       |
| Slug     | URL-friendly post name                           |
| Content  | Post text with HTML and known shortcodes removed |
| Date     | Publication date (see fallback below)            |
| URL      | Full post URL                                    |
| Status   | Publication status (published, draft, etc.)      |
| Category | Comma-separated list of post categories          |
| Tags     | Comma-separated list of post tags                |

## Notes

- Only processes items with `post_type` set to `post` (skips pages, attachments, etc.)
- The converter formats `wp:post_date` values matching `YYYY-MM-DD HH:MM:SS` as `YYYY-MM-DD`. It preserves unrecognized values as supplied and leaves missing dates blank.
- The converter strips HTML tags and decodes HTML entities.
- Known WordPress and WPBakery tags such as `[gallery]`, `[caption]` and `[vc_row]` are removed. Enclosed text, unknown tags and editorial insertions such as `[sic]` are preserved.
- Categories and tags are extracted as comma-separated lists
- Multiple XML files in the input folder are processed in alphabetical order

## Tests

From the repository root, with the virtual environment active and runtime dependencies installed, run the synthetic tests.

```bash
python -m pip install pytest
python -m pytest -q
```

See [SECURITY.md](SECURITY.md) for private reporting instructions.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
