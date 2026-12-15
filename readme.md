
# Excel Cost Sheet Batch Generator

A simple web app and automation tool that converts raw jewelry line sheets (containing style numbers, sketch images, and diamond details) into standardized, individual Excel Cost Sheets—all in one click.

**Live App:** [mhj-line-sheet-from-twt.streamlit.app](https://mhj-line-sheet-from-twt.streamlit.app/)

---

## 🎯 Overall Purpose

Manually copying diamond weights, sieve sizes, stone shapes, settings, and product sketches from a master line sheet into separate cost sheet templates is repetitive and prone to human error. 

This tool automates the entire process:
1. It reads a single master Excel file containing multiple jewelry styles.
2. It extracts each style's number, sketch image, and diamond breakdown.
3. It maps shorthand codes (like `RD(F/C)` or `PRONG`) into official template dropdown values.
4. It generates a clean, ready-to-use `.xlsx` cost sheet for every style while keeping existing Excel formulas intact, and bundles them into a single downloadable `.zip` file.

---

## 🔄 Flow of Information

```text
[Master Line Sheet (.xlsx)]
       │
       ├──► 1. Finds "Style No." blocks & detects Lab vs. Natural diamonds
       ├──► 2. Extracts the sketch image anchored near each style (Column O)
       └──► 3. Reads diamond rows (Shape, Sieve, MM, Qty, Weight, Setting)
                 │
                 ▼
      [Data Cleaning & Mapping] (uses mappings.json)
       ├──► Converts short shape codes  ──► Template dropdown names
       ├──► Converts setting terms      ──► Template setting descriptions
       └──► Splits Sieve ranges (e.g., "1.5-2.0") into Min & Max columns
                 │
                 ▼
[Master Template: L-RG-84927-150.xlsx] ("COST SHEET" tab)
       ├──► Places Style Number (Cell D9) & resizes Sketch Image (Anchor T7)
       ├──► Fills diamond details starting at Row 39
       └──► Clears unused rows up to Row 53 (preserving built-in formulas)
                 │
                 ▼
[Output: generated_cost_sheets.zip]
       └──► Contains individual {Style_No}.xlsx files for every style

```

---

## ✨ Key Features

* **Batch Processing:** Generates dozens of individual cost sheets in seconds from a single input workbook.
* **Automatic Image Fitting:** Extracts product sketches from the input file and resizes them proportionally to fit neatly inside the template's image box without stretching.
* **Smart Stone Detection:** Automatically labels stones as `DIAMOND (LAB)` if the style number starts with `"L"`, and `DIAMOND (NAT)` otherwise.
* **Formula Preservation:** Clears leftover rows in the template without overwriting existing calculation formulas in columns `M`, `S`, `V`, and `W`.
* **Customizable UI Settings:** Change shape/setting mappings, input column letters, or target template cells directly inside the Streamlit web interface and save them permanently to `mappings.json`.
* **Dual Mode (Web UI + Local CLI):** Run the interactive Streamlit web app in the browser, or use the standalone Python scripts (`extractor.py` and `excel_generator.py`) for local command-line processing.

---

## 📁 Project Structure

| File | Description |
| --- | --- |
| `app.py` | The main **Streamlit web application**. Handles the UI, configuration tabs, in-memory Excel processing, and `.zip` download. |
| `L-RG-84927-150.xlsx` | The **master cost sheet template** used as the base for every generated file (must contain a `"COST SHEET"` tab). |
| `mappings.json` | Stores custom lookup rules for converting input **Shapes** and **Settings** into template values. |
| `extractor.py` | Standalone CLI script (Step 1) that parses the input Excel and saves `extracted_data.json` + `extracted_images/`. |
| `excel_generator.py` | Standalone CLI script (Step 2) that reads `extracted_data.json` and creates individual `.xlsx` files in `output/`. |
| `requirements.txt` | Lists the required Python libraries (`streamlit`, `openpyxl`, `pillow`, `pandas`). |

---

## 📊 Default Column & Cell Mapping

### Input File (`Line Sheet`)

* **Style Number:** Detected where Column `A` contains `"Style No."` (reads value from Column `C`).
* **Sketch Image:** Extracted from images anchored in **Column `O**` near the style block.
* **Diamond Rows:** Starts 2 rows below `"Style No."` and reads until Column `H` (Qty) is empty:
* `Col D`: Shape
* `Col E`: Sieve Size (automatically splits `min-max` ranges)
* `Col F`: MM Size
* `Col H`: Quantity (Qty)
* `Col I`: Total Weight
* `Col J`: Setting Description



### Output File (`COST SHEET` Tab)

* **`D9`:** Style Number
* **`T7`:** Resized Sketch Image
* **Rows `39` to `53`:** Diamond breakdown:
* `Col B`: Stone Type (`DIAMOND (LAB)` or `DIAMOND (NAT)`)
* `Col C`: Mapped Shape
* `Col G`: Treatment (defaults to `"NO"`)
* `Col I`: Quantity
* `Col K`: Total Weight
* `Col N`: MM Size
* `Col P`: Min Sieve
* `Col R`: Max Sieve
* `Col X`: Mapped Setting Description



---

## 🚀 How to Use

### Option 1: Using the Web App (Recommended)

1. Open the live app: **[mhj-line-sheet-from-twt.streamlit.app](https://mhj-line-sheet-from-twt.streamlit.app/)**
2. *(Optional)* Click **⚙️ View / Modify Mappings & Column Settings** to update shape/setting translations or adjust column letters, then click **💾 Save Mappings Permanently**.
3. Upload your master line sheet (`.xlsx`).
4. Click **Generate Cost Sheets**.
5. Click **📥 Download Generated Files (.zip)** to get all your finished Excel files.

### Option 2: Running Locally on Your Computer

1. **Clone the repository:**
```bash
git clone <your-repo-url>
cd <your-repo-folder>

```


2. **Install dependencies:**
```bash
pip install -r requirements.txt

```


3. **Start the Streamlit app:**
```bash
streamlit run app.py

```


