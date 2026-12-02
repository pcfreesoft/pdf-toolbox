
# PDF Toolbox

A lightweight, open-source command-line utility for everyday PDF tasks, built with Python.

PDF Toolbox makes it easy to merge PDF documents, extract specific pages, and inspect basic PDF information directly from your terminal.

## ✨ Features

- **Merge PDFs:** Combine multiple PDF files into one document.
- **Extract Pages:** Select individual pages or page ranges and save them as a new PDF.
- **PDF Information:** Display page count, document title, author, and page dimensions.
- **Simple CLI:** Easy-to-use commands with helpful error messages.
- **Privacy Friendly:** Processes documents locally without uploading them to a server.
- **No Overwriting:** Protects existing files from accidental replacement.

## 🚀 Requirements

- Python 3.10 or newer
- pip

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/pdf-toolbox.git
```

Navigate to the project directory:

```bash
cd pdf-toolbox
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

Install PDF Toolbox:

```bash
python -m pip install -e .
```

## 💻 Usage

### 1. Merge PDF Files

Combine multiple PDF files into a single document:

```bash
pdf-toolbox merge cover.pdf report.pdf appendix.pdf --output complete.pdf
```

The original input order is preserved.

### 2. Extract PDF Pages

Extract specific pages from a PDF document:

```bash
pdf-toolbox extract report.pdf --pages 1,3-5,8 --output selected-pages.pdf
```

This extracts pages 1, 3, 4, 5, and 8.

### 3. Display PDF Information

Get basic information about a PDF file:

```bash
pdf-toolbox info report.pdf
```

The output includes:

- File name
- Number of pages
- Document title
- Document author
- Page dimensions

## 🛠️ Development

Install development dependencies:

```bash
python -m pip install -e ".[dev]"
```

Run automated tests:

```bash
pytest
```

Check code quality:

```bash
ruff check .
```

## 📁 Project Structure

```text
pdf-toolbox/
│
├── .github/
│   └── workflows/
│       └── tests.yml
│
├── src/
│   └── pdf_toolbox/
│       ├── __init__.py
│       └── cli.py
│
├── tests/
│   └── test_cli.py
│
├── .gitignore
├── LICENSE
├── pyproject.toml
└── README.md
```

## 🔒 Privacy & Security

PDF Toolbox processes documents locally on your computer.

- No document uploads.
- No external PDF processing services.
- No unnecessary network connections.
- Uses the pypdf library for PDF operations.

Always keep backups of important documents and only process files you trust.

## ⚠️ Limitations

- Password-protected or encrypted PDFs are not supported.
- Existing output files are never overwritten.
- The tool is intended for standard PDF operations, not PDF repair or sanitization.

## 🔗 Other PDF Tools

If you need a desktop application with a visual editing interface rather than command-line tools, you can browse this overview of [PDF editors for Windows](https://gramfile.com/windows/pdf-editors/).

## 🤝 Contributing

Contributions are welcome!

If you have an idea for improving PDF Toolbox:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Add or update tests.
5. Submit a pull request.

## 📄 License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.

---

**If you find PDF Toolbox useful, consider giving this repository a ⭐ on GitHub!**
