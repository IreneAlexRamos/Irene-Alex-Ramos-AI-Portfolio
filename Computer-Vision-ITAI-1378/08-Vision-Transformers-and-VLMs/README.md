# Lab 08: Vision Transformers and VLMs

## Problem Statement

This lab explores how a vision-language model answers questions about images and whether its answers are reliable enough for workplace use.

## Approach

The notebook visualizes image patches, then uses SmolVLM-500M-Instruct for classification, counting, image descriptions, accessibility alt text, and chart reading. It also tests misleading questions and audits e-commerce product descriptions across three prompt phrasings. Written reflections and the audit memo are included in the notebook.

## Results

The saved outputs show both useful answers and clear limitations:

- The model identified June as the highest-sales month and read March's value as 140. It incorrectly said sales increased between April and May, when they fell from 180 to 165.
- More specific alt-text prompts produced shorter descriptions.
- Product descriptions changed across prompt phrasings, including conflicting color and material claims and a bracelet-versus-collar interpretation.
- The generated receipt test returned the correct $25.00 total and $15.00 glue-gun price.
- The audit memo recommends deployment with human review.

These are observations from the supplied notebook's saved run, not production benchmarks. The original notebook, answers, and outputs are preserved as uploaded.

## Key Findings

- A plausible chart answer can reverse a trend. Compare answers with the source values.
- Product descriptions changed with phrasing and sometimes asserted unsupported details. Use human review before publication.
- Specific prompts helped constrain alt text length. Check factual accuracy separately.

## Data and preprocessing

The notebook downloads a public sample from Hugging Face documentation-images for the patch exercise and generates the sales chart and receipt locally. User-selected images support image questions and the product audit. Pillow loads images and the model processor prepares inputs. The separate personal and product inputs from the original saved run are unavailable here. For a fresh run use your own authorized equivalents, update the file names and compare answers against those inputs.

## Technologies Used

Python, PyTorch, Hugging Face Transformers, Accelerate, SmolVLM, Pillow, Matplotlib, and Google Colab.

## Files

- [Exported chart and patch grid](results/) from the saved notebook outputs.

- [L08_Ramos_Irene_Alex_ITAI1378.ipynb](L08_Ramos_Irene_Alex_ITAI1378.ipynb) — submitted lab with saved outputs, audit memo, and reflections.
- [Open in Google Colab](https://colab.research.google.com/github/IreneAlexRamos/Irene-Alex-Ramos-AI-Portfolio/blob/main/Computer-Vision-ITAI-1378/08-Vision-Transformers-and-VLMs/L08_Ramos_Irene_Alex_ITAI1378.ipynb)

## How to Run

1. Open the notebook in Google Colab. A T4 GPU is recommended; the notebook also includes a CPU fallback.
2. Run the setup cells to install Transformers and Accelerate and download the model. Internet access is required.
3. Upload your chosen image when prompted in Section 2.
4. Before Section 9, upload the original product images named `frenchie collar.jpg`, `catcollar.jpg`, and `humancollar.jpg`, or update the code to point to your own files.
5. The optional bonus section also expects `papimydog.jpg`, `20260922_164811.jpg`, `20260926_152347.jpg`, and `20261003_221838.jpg`.

Those separate source images are not included in this repository, so a fresh run needs the uploads above. Saved outputs can be reviewed without rerunning the notebook. Model inference was not rerun as part of adding this lab to the portfolio.

## Attribution

The instructor-provided template credits Patricia McManus and Claude (Anthropic). Model and data notes are in [ATTRIBUTION.md](../../ATTRIBUTION.md).

[Back to course index](../README.md)
