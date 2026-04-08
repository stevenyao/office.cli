# Office-CLI Specification

A CLI tool for processing office documents and data files.
Format auto-detected from file extension.

Binary: `office-cli`

---

## Commands

### office-cli convert

```
office-cli convert -i <file> -o <file> [options]
```

Convert files between formats. Output format detected from `-o` extension.

| Option | Description |
|--------|-------------|
| `-i <file>` | Input file (required) |
| `-o <file>` | Output file (required) |
| `--overwrite` | Overwrite existing output file |
| `--dry-run` | Preview conversion without executing |
| `--quality <n>` | Quality setting (1-100) |

**Examples:**
```bash
office-cli convert -i report.docx -o report.pdf
office-cli convert -i data.xlsx -o data.csv
office-cli convert -i doc.md -o doc.docx
```

---

### office-cli extract

```
office-cli extract -i <file> -t <type> [-o <file>] [options]
```

Extract content from documents.

#### Extract Types

| Type | Description | Format Options (`-f`) |
|------|-------------|----------------------|
| `text` | Text content | `text`, `markdown` (default), `json` |
| `table` | Tabular data | `csv` (default), `tsv`, `json`, `md` |
| `image` | Embedded images | `auto` (default), `jpeg`, `png` |
| `meta` | Document metadata | `json` (default), `yaml` |

#### Extract Options

| Option | Description |
|--------|-------------|
| `-i <file>` | Input file (required) |
| `-t <type>` | Extract type: `text`, `table`, `image`, `meta` (required) |
| `-o <file>` | Output file (default: stdout) |
| `-f <format>` | Output format (type-specific) |
| `-a, --all` | Extract all items (images) |
| `-n <index>` | Extract specific item (0-indexed, images) |
| `--header` | Treat first row as header (table) |
| `--no-header` | No header row (table) |

**Examples:**
```bash
office-cli extract -i doc.docx -t text -f markdown -o text.md
office-cli extract -i workbook.xlsx -t table -f csv > data.csv
office-cli extract -i doc.docx -t image -a -o ./images
office-cli extract -i doc.pdf -t meta -f json
```

---

### office-cli create

```
office-cli create -t <template> -d <data> -o <file> [options]
```

Generate documents from templates and data.

| Option | Description |
|--------|-------------|
| `-t <template>` | Template type: `docx`, `xlsx` |
| `-d <file>` | Data file (JSON, YAML, CSV) |
| `-o <file>` | Output file |

**Examples:**
```bash
office-cli create -t invoice.docx -d data.json -o invoice_final.docx
```

---

### office-cli info

```
office-cli info -i <file> [-f json|text|yaml] [--validate] [options]
```

Display file information and metadata.

| Option | Description |
|--------|-------------|
| `-i <file>` | Input file (required) |
| `-f <format>` | Output format: `json`, `text`, `yaml` (default: `text`) |
| `--validate` | Validate document structure; output `true` or `false` |

**Examples:**
```bash
$ office-cli info -i report.xlsx
File:     report.xlsx
Type:     excel-spreadsheet
Size:     24.5 KB
Modified: 2024-01-15 09:32:00
Sheets:   3 (Summary, Details, Charts)
Rows:     1,247 total
Encoding: UTF-8

$ office-cli info -i report.xlsx -f json
{"file":"report.xlsx","type":"excel-spreadsheet","size":25088,...}

$ office-cli info -i doc.docx --validate
File:     doc.docx
Type:     word-document
Size:     128 KB
Modified: 2024-01-15 09:32:00
Valid:    true

$ office-cli info -i corrupt.xlsx --validate
File:     corrupt.xlsx
Type:     excel-spreadsheet
Size:     24 KB
Modified: 2024-01-15 09:32:00
Valid:    false

$ office-cli info -i corrupt.xlsx --validate -f json
{"file":"corrupt.xlsx","type":"excel-spreadsheet","size":24576,"modified":"2024-01-15T09:32:00Z","valid":false,"errors":["Missing required sheet: Sheet1","Corrupted cell data at B4"]}
```

---

### office-cli print

```
office-cli print -i <file> -o <destination> [options]
```

Print documents or convert to image format.

#### Print Destinations

| Destination | Description |
|-------------|-------------|
| `printer` | Send to physical printer |
| `image` | Convert to image/PDF |

#### Printer Options (`-o printer`)

| Option | Description |
|--------|-------------|
| `-P, --printer <name>` | Target printer (default: system default) |
| `-c, --copies <n>` | Number of copies (default: 1) |
| `-d, --duplex` | Enable duplex printing |
| `-s, --paper <size>` | Paper size: `A4`, `Letter`, `Legal` |
| `--range <pages>` | Page range (e.g., `1-5`, `1,3,5`) |
| `-n, --no-color` | Grayscale |

#### Image Options (`-o image`)

| Option | Description |
|--------|-------------|
| `-f <format>` | Output format: `png`, `jpg`, `pdf` |
| `-o <file>` | Output file |
| `--dpi <n>` | Resolution (default: 300) |

**Examples:**
```bash
office-cli print -i report.pdf -o printer
office-cli print -i doc.docx -o printer -P "Office Printer" --copies 2
office-cli print -i report.pdf -o image -f png
```

---

### office-cli batch

```
office-cli batch <command> -i <dir> -o <dir> [options]
```

Execute commands on multiple files in a directory.

| Option | Description |
|--------|-------------|
| `--pattern <glob>` | File pattern (default: `*`) |
| `--recursive` | Process subdirectories |
| `--continue` | Continue on errors |

**Examples:**
```bash
office-cli batch convert -i ./docs -o ./pdfs --pattern "*.docx"
office-cli batch extract -i ./images -o ./meta -t meta -f json --recursive
```

---

## Global Flags

| Flag | Description |
|------|-------------|
| `-v, --verbose` | Verbose output |
| `-q, --quiet` | Minimal output (errors only) |
| `--force` | Overwrite without asking |
| `--dry-run` | Preview without executing |
| `--help, -h` | Show help |
| `--version` | Show version |

---

## Help System

```bash
office-cli --help              # Global help
office-cli <cmd> --help        # Command-specific help
office-cli help                # List all commands
office-cli completions <shell> # Generate shell completions
```

---

## File Type Detection

| Extension | Type |
|-----------|------|
| `.docx` | word-document |
| `.xlsx` | excel-spreadsheet |
| `.pptx` | powerpoint-presentation |
| `.odt` | opendocument-text |
| `.ods` | opendocument-spreadsheet |
| `.csv` | csv-data |
| `.tsv` | tsv-data |
| `.json` | json-data |
| `.yaml` | yaml-data |
| `.md` | markdown |
| `.pdf` | pdf-document |
| `.png`, `.jpg` | image |

When extension is ambiguous or missing:
```bash
office-cli convert -i data --from csv --to xlsx
```

---

## Exit Codes

| Code | Description |
|------|-------------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid arguments |
| 3 | File not found |
| 4 | Unsupported format |
| 5 | Conversion/validation failed |
| 6 | Permission denied |
| 7 | Batch partially failed |

---

## Pipeline Support

```bash
office-cli convert -i - -o output.pdf < input.docx
office-cli extract -i - -t text -f json < document.docx
office-cli info -i file.xlsx -f json | jq '.sheets'
```

- stdin: `-i -` or omitted (command reads from pipe)
- stdout: `-o` omitted

---


