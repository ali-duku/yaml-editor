# YAML Textbook Metadata Editor

A single-file web tool (HTML/CSS/JS) for loading, editing, and saving YAML textbook metadata. Open `index.html` in a browser—no server required.

## What it does

- **Load YAML** — Open a `.yaml` or `.yml` file from your computer. The tool parses it and shows editable metadata plus a read-only view of the rest.
- **Edit metadata** — Toggle (on by default) enables editing of:
  - **Title**, **Subtitle**, **Version**
  - **Unit titles** (one field per unit in the `units` array)
- **Live previews** — Editable fields and read-only scalar values support Markdown and LaTeX; a rendered preview appears under each.
- **Other metadata (read-only)** — A collapsible tree shows every other key and nested value from the YAML. You can see the full structure; only title, subtitle, version, and unit titles are editable.
- **Input YAML** — Tab showing the exact YAML as originally loaded (LTR, monospace).
- **Output YAML** — Tab showing the YAML that would be saved (reflects your edits), updated live (LTR, monospace).
- **Save YAML** — Writes only the allowed edits back into the file. Uses the File System Access API when possible; otherwise offers a download. Saving is blocked if any non-editable field was changed (data integrity).
- **Open PDF** — Load a PDF in the right panel for viewing (page navigation and zoom). Independent of the YAML file.

## Usage

1. Open `index.html` in a modern browser.
2. Click **Load YAML** and choose a textbook metadata YAML file.
3. Optionally turn **Edit metadata** off to lock the form and only view.
4. Edit title, subtitle, version, or unit titles as needed; use the **Output YAML** tab to confirm the result.
5. Click **Save YAML** to write back (same file when possible, or download).
6. Use **Open PDF** in the header to view a PDF alongside the metadata if needed.

Dark mode only. Form fields and previews use RTL by default; raw YAML tabs use LTR.
