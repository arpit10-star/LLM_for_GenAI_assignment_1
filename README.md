# LLM_for_GenAI_assignment_1

## Assignment 1A

The `assignment_1a_data` folder contains the 27 cleaned texts and 1,200 instruction pairs generated from the included PDFs with CPU-only preprocessing. It also contains the 960-example training and 240-example evaluation splits.

Open `LLM_For_GenAI_A1.ipynb` in Colab and select a CUDA GPU runtime. Put the clinical PDFs from `Raw_dataset` in `MyDrive/LLM_For_GenAI_Clinical_data`, or set `PDF_DIR` to their location. Run the notebook from top to bottom. Qwen is downloaded in the Colab runtime, so a local model installation is unnecessary.

The notebook prints the path to its timestamped Drive run folder. That folder contains the cleaned texts, instruction dataset, checkpoints, loss plot, and evaluation tables. Review the generated comparison tables and write the qualitative observations in the notebook before saving it with outputs.

Download the saved notebook from Colab and export its HTML with:

```sh
jupyter nbconvert --to html LLM_For_GenAI_A1.ipynb
```

Submit the saved notebook, the HTML export, `instruction_dataset.jsonl`, and `domain_corpus/*.txt`. Use the data from the same run if you change the PDFs or preprocessing settings.
