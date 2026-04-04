# DL Spring 2026 — Text-to-SVG Generation

## Google Drive Setup

Before running, ensure the following folder structure exists in your Drive:

```
MyDrive/
└── svg_competition/
    ├── train.csv
    ├── test.csv
    └── outputs_g4/
```

The competition data files (`train.csv`, `test.csv`) should be placed directly inside `svg_competition/`.

A shared Drive folder containing the data files and the trained LoRA adapter is available at:
[https://drive.google.com/drive/folders/1MuZoUA6-Ibis1R-rHaTverfoKQV1eVY6?usp=sharing](https://drive.google.com/drive/folders/1MuZoUA6-Ibis1R-rHaTverfoKQV1eVY6?usp=sharing) 
(Please make sure to use the NYU gmail account)

---

## Hardware Requirements


| Task           | Runtime  |
| -------------- | -------- |
| Training       | G4 GPU   |
| Inference only | A100 GPU |


To set the runtime in Google Colab: **Runtime → Change runtime type → select GPU → A100**

---

## Running the Full Pipeline (Training + Inference)

Run all cells top to bottom in order:


| Cell    | Description                           |
| ------- | ------------------------------------- |
| Cell 2  | Mount Drive and verify data files     |
| Cell 4  | Install dependencies                  |
| Cell 6  | GPU check and master config           |
| Cell 8  | Load and clean train.csv              |
| Cell 10 | Format dataset                        |
| Cell 12 | Load model and apply LoRA             |
| Cell 14 | Train the model                       |
| Cell 16 | Load fine-tuned model for inference   |
| Cell 17 | Run inference and save submission.csv |


---

## Running Inference Only (Skipping Training)

If the trained LoRA adapter is already saved to Drive, you can skip training entirely. The adapter is saved at:

```
MyDrive/svg_competition/outputs_g4/lora_adapter/
```

Run only these cells:


| Cell    | Description                           |
| ------- | ------------------------------------- |
| Cell 2  | Mount Drive and verify data files     |
| Cell 4  | Install dependencies                  |
| Cell 6  | Master config                         |
| Cell 16 | Load fine-tuned model                 |
| Cell 17 | Run inference and save submission.csv |


---

## Inference Checkpointing

Cell 17 saves a checkpoint to Drive after each of the 5 generation passes:

```
MyDrive/svg_competition/outputs_g4/inference_checkpoints/
├── config_0_struct-0.2.pkl
├── config_1_color-0.4.pkl
├── config_2_simple-0.3.pkl
├── config_3_struct-0.1.pkl
└── config_4_struct-0.3.pkl
```

If the cell crashes mid-run, rerunning it will automatically load completed configs from these checkpoints and only regenerate the missing ones. To force a full regeneration, delete the checkpoint folder before running.

---

## Output

The final submission file is saved to:

```
MyDrive/svg_competition/outputs_g4/submission.csv
```

---

## Dependencies

Installed automatically by Cell 4:

```
transformers==4.51.3
peft==0.14.0
trl==0.15.2
bitsandbytes==0.45.5
accelerate==1.6.0
datasets==3.5.0
cairosvg
lxml
scikit-image
open_clip_torch
```

