# rfdetr-finetune

Fine-tunes the **RF-DETR** object detector on the COCO datasets produced by
[`dataset-tools`](../dataset-tools/), at several low input resolutions / model
sizes. Pre-downscales images, rescales bboxes, and logs each run's metrics to a
Google Sheet.

## Contents

- `rf_detr_finetune.ipynb` — the notebook (Colab, GPU). Output-stripped for a
  clean diff; the three large output-laden backups from the old folder were
  deleted.
- `requirements.txt` — `rfdetr[logger,train,onnx]>=1.4.0`, `supervision`,
  `torch`, `Pillow`, `pandas`, `tqdm`, `gspread`, `gspread-dataframe`,
  `google-auth`.

## Run

Open in Google Colab (GPU runtime). The notebook `!pip install`s from
`requirements.txt`, checks `nvidia-smi`, and unzips a `dataset_coco.zip` — zip up
a COCO dataset from **dataset-tools** and upload it, or point the data cell at
your own.

### Config to set before running

- `SHEET_ID_OR_URL` in the CONFIG cell is a placeholder
  (`PASTE_YOUR_GOOGLE_SHEET_URL_HERE`) — set it to your own Google Sheet, shared
  with the Google account you authenticate as. Metrics logging is optional.
- Google Sheets auth uses Colab's `authenticate_user()` — no credentials are
  stored in the notebook.

Terminal sink of the training pipeline: **sample-generator → dataset-tools →**
here.

---

Part of the **axscan** accessibility-tree toolset.
