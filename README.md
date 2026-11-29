<p align="center">
  <img src=".github/readme/banner.svg" alt="Local PDF Toolbox" width="100%"/>
</p>

<h1 align="center">Local PDF Toolbox</h1>

<p align="center"><b>Merge, split, compress and convert PDFs locally in one Streamlit app</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/PyMuPDF-00A3E0?style=for-the-badge" alt="PyMuPDF"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
</p>

<p align="center">
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-problem-statement">Problem</a> •
  <a href="#-solution">Solution</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-code-snippet">Code</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Core** | Python, Streamlit, PyMuPDF, Pandas |

## ❗ Problem Statement

> Online PDF tools ask you to upload private files and show ads or paywalls.

## 💡 Solution

A local Streamlit toolbox that merges, splits and compresses PDFs and converts PDF to Word or Excel, all on your own machine.

## 🔄 Workflow

<p align="center">
  <img src=".github/readme/workflow.svg" alt="Workflow diagram" width="100%"/>
</p>

<details>
<summary><b>Step by step</b></summary>

1. Upload PDF
2. Choose tool
3. Merge / split / compress
4. Or convert to Word / Excel
5. Download result

</details>

## 🧩 Code Snippet

From [`merge.py`](merge.py):

```python
def merge_pdfs(files):
    merger = PdfMerger()
    for file in files:
        merger.append(file)
    output = BytesIO()
    merger.write(output)
    merger.close()
    return output
```

## 🚀 Getting Started

```bash
git clone https://github.com/chyk2468/My_love_pdf.git
cd My_love_pdf
pip install -r requirements.txt
streamlit run ui.py
```

## 📁 Project Structure

```text
My_love_pdf/
├── assets/  (5 files)
├── docs/  (2 files)
├── app.py
├── architecture.html
├── compresspdf.py
├── merge.py
├── pdf2excel.py
├── pdf2word.py
├── README.md
├── requirements.txt
├── splitpdf.py
└── ui.py
```

---

<p align="center">Built by <a href="https://github.com/chyk2468"><b>@chyk2468</b></a> · ⭐ Star this repo if it helped you</p>
