# YAML Textbook Metadata Editor

Single-file web tool (HTML/CSS/JS) to load, edit, and save YAML textbook metadata. Editable fields: title, subtitle, version, and unit titles. Dark mode, RTL by default for form fields, PDF viewer, and Input/Output YAML preview tabs.

## Usage

Open `index.html` in a browser. Use **Load YAML** to open a `.yaml`/`.yml` file, edit metadata (toggle on by default), then **Save YAML** to write back (same filename by default; File System Access API or download fallback).

## Push this repo to GitHub

1. On [GitHub](https://github.com/new), create a new repository (e.g. `yaml-editor`). Do **not** initialize with a README.
2. In this folder, run:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/yaml-editor.git
   git branch -M main
   git push -u origin main
   ```
   Replace `YOUR_USERNAME` with your GitHub username.
