# LaTeX Report Guide for Molecular GNN Project

## Files Created

- **report.tex** - Main LaTeX report document

## How to Compile the Report

### Option 1: Using Online LaTeX (Recommended for Quick Setup)
1. Go to https://www.overleaf.com
2. Create a new project
3. Upload or copy-paste the `report.tex` file
4. Click "Recompile" to generate PDF

### Option 2: Local Compilation (Windows)
1. Install TeX Live or MiKTeX from https://miktex.org
2. Save the report.tex file
3. Open Command Prompt and navigate to the file directory
4. Run: `pdflatex report.tex` (may need to run twice for references)
5. Alternatively, use TeXworks or VS Code with LaTeX Workshop extension

### Option 3: Using VS Code
1. Install LaTeX Workshop extension (James Yu)
2. Open report.tex in VS Code
3. Click the "Build LaTeX project" button (or use Ctrl+Alt+B)
4. PDF will be generated automatically

## Adding Figures to the Report

The report includes references to figures. To add them:

### Step 1: Copy Figure Files
Copy the following images from `molecularGNN_3Dstructure/figures/` to the same directory as `report.tex`:
- `learning.jpeg` - Training curve showing loss and MAE over epochs
- `train.jpeg` - Screenshot of training on Google Colab
- `setting.jpeg` - Model hyperparameter configuration
- `data.jpeg` - Dataset format example

### Step 2: Insert Figure Placeholders in Report
The report is ready for figures. To add them, edit `report.tex` and add the following wherever appropriate:

#### Figure 1: Learning Curve (After Results Section)
```latex
\subsection{Learning Curves}

\begin{figure}[H]
\centering
\includegraphics[width=0.8\textwidth]{learning.jpeg}
\caption{Training and validation curves for the GNN model. The left plot shows 
the decrease in training loss (MSE) over epochs. The right plot shows the 
validation and test mean absolute error (MAE). The model converges to a test 
MAE of approximately 7.4-7.6 kcal/mol.}
\label{fig:learning}
\end{figure}
```

#### Figure 2: Google Colab Training (After Experimental Setup)
```latex
\subsection{Training Environment}

\begin{figure}[H]
\centering
\includegraphics[width=0.8\textwidth]{train.jpeg}
\caption{Molecular GNN training execution on Google Colab platform. The screenshot 
shows the command-line interface where the training script processes the QM9 
dataset and updates the model parameters across epochs.}
\label{fig:colab}
\end{figure}
```

#### Figure 3: Hyperparameter Settings (In Implementation Details)
```latex
\subsection{Configuration Interface}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\textwidth]{setting.jpeg}
\caption{Model hyperparameter configuration screen. Key parameters include: 
embedding dimension (200), number of hidden GNN layers (6), output layers (6), 
learning rate (1e-3), and training iterations (3000).}
\label{fig:settings}
\end{figure}
```

#### Figure 4: Data Format (In Dataset Section)
```latex
\subsection{Data Format Visualization}

\begin{figure}[H]
\centering
\includegraphics[width=0.8\textwidth]{data.jpeg}
\caption{QM9 dataset format example. Each molecule is represented by: (1) unique ID, 
(2) atomic coordinates (atom type, x, y, z), and (3) molecular properties including 
the target property U0 (internal energy).}
\label{fig:dataformat}
\end{figure}
```

## Report Structure

The generated LaTeX report includes:

### 1. **Title Page & Abstract**
   - Professional title
   - Comprehensive abstract summarizing the work

### 2. **Introduction** (Section 1)
   - Motivation: Why molecular properties are important
   - Problem statement
   - Overview of GNN approach

### 3. **Related Work** (Section 2)
   - Reference to Tsubaki & Mizoguchi (2018) paper
   - Context in molecular ML literature
   - Applications of the approach

### 4. **Methodology** (Section 3)
   - Graph representation formalization
   - Mathematical equations for:
     * Distance matrix computation
     * Atomic embedding
     * GNN update equations
     * Gaussian RBF interactions
     * Output layer
     * Loss function

### 5. **Dataset Description** (Section 4)
   - QM9 dataset overview
   - Preprocessing pipeline
   - Dataset statistics table

### 6. **Experimental Setup** (Section 5)
   - Hyperparameter configuration table
   - Training procedure
   - Learning rate schedule

### 7. **Results & Analysis** (Section 6)
   - Results table with MAE and MSE values
   - Key observations about convergence
   - Error analysis
   - Placeholder for learning curves

### 8. **Implementation Details** (Section 7)
   - Forward pass algorithm with code
   - Batching strategy with code
   - Commentary on design decisions

### 9. **Discussion** (Section 8)
   - Why GNNs work for molecules
   - Limitations
   - Future improvements

### 10. **Conclusion** (Section 9)
   - Summary of contributions
   - Key findings
   - Future work directions

### 11. **References**
   - Tsubaki & Mizoguchi (2018) - Main paper
   - QM9 dataset paper
   - GCN paper by Kipf & Welling
   - NeurIPS 2020 reference

## Customization Options

### Modify Title and Author
Edit these lines in report.tex:
```latex
\title{\textbf{Your Revised Title Here}}
\author{Your Name}
\date{\today}
```

### Add Your Name and Affiliation
```latex
\title{\textbf{Graph Neural Networks for Molecular Property Prediction}}
\author{Your Name \\ Department of Computer Science \\ Your University}
\date{\today}
```

### Change Margins
```latex
\usepackage[margin=1.25in]{geometry}  % Changed from 1in
```

### Adjust Font Size
```latex
\documentclass[14pt,a4paper]{article}  % Changed from 12pt
```

## Compiling to PDF

After setting up the files:

```bash
# First compilation
pdflatex report.tex

# If there are references, run again
pdflatex report.tex

# Clean temporary files (optional)
del *.aux *.log *.out
```

The final PDF will be named `report.tex.pdf` (or `report.pdf` depending on your LaTeX distribution).

## Adding Results Table Data

The report includes a selection of results. To add the complete results:

1. Open the results file: `output/result--QM9_under14atoms--U0(kcalmol^-1)--dim200--layer_hidden6--layer_output6--batch_train32--batch_test32--lr1e-3--lr_decay0.99--decay_interval10--iteration3000.txt`

2. Extract rows at different epochs and create a table like:

```latex
\begin{table}[H]
\centering
\caption{Complete Training Results}
\begin{tabular}{ccccc}
\toprule
Epoch & Time (s) & MSE Loss & Val MAE & Test MAE \\
\midrule
% Insert your data rows here
\bottomrule
\end{tabular}
\end{table}
```

## Troubleshooting

### If figures don't appear:
- Make sure .jpeg files are in the same directory as report.tex
- Check file names match exactly (case-sensitive on Linux)
- Use relative paths like `./figures/learning.jpeg` if in a subfolder

### If LaTeX won't compile:
- Ensure all brackets and backslashes are properly closed
- Run `pdflatex` twice for bibliography
- Check for special characters that need escaping (%, $, &, #)

### Font or formatting issues:
- Update your LaTeX distribution
- Try a simpler minimal example first
- Check for conflicting packages

## Output Quality

The report will include:
- ✓ Professional formatting with headers and footers
- ✓ Automatic equation numbering
- ✓ Table of contents (add with `\tableofcontents` after `\maketitle`)
- ✓ Hyperlinked references and citations
- ✓ Code formatting with syntax highlighting
- ✓ Mathematical equations with proper typography
- ✓ High-quality PDF output suitable for submission

## Additional Features

To enhance your report further, consider:

1. **Add Table of Contents** - Add after `\maketitle`:
   ```latex
   \newpage
   \tableofcontents
   \newpage
   ```

2. **Add Page Numbers for TOC** - Use `\setcounter{page}{1}` to restart numbering

3. **Create Appendix** - Add before references:
   ```latex
   \appendix
   \section{Additional Results}
   \section{Code Listings}
   ```

4. **Add Glossary or Notation** - For explaining GNN, MSE, MAE, etc.

Good luck with your submission! 📊
