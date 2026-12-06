# Kenyan Crop Classification — ResNet50 Transfer Learning

Mastery exercise: classify **maize**, **beans**, and **bananas** with a pre-trained CNN (ResNet50), frozen base layers, custom head, augmentation, and training curves


## Project files

| File | Purpose |
|------|---------|
| `kenyan_crop_classification.ipynb` | Full Colab notebook (code + graphs + report notes) |
| `REPORT.md` | Brief written report for submission |
| `requirements.txt` | Local dependencies (optional; Colab already has TF) |

## What the notebook does

1. Builds image folders for maize / beans / bananas  
2. Applies data augmentation  
3. Loads **ResNet50** (ImageNet), **freezes** the base, adds a custom head  
4. Trains while logging accuracy & loss  
5. Plots train/val curves and a confusion matrix  
6. Optional fine-tuning of top ResNet layers  
7. Zips outputs for download from Colab  

## Submission checklist

- [ ] Python notebook (`.ipynb`) run in Colab  
- [ ] Graphs: `training_validation_curves.png`, `confusion_matrix.png`  
- [ ] Brief report (`REPORT.md` — fill in your accuracy after training)  
- [ ] Optional: saved model `.keras`  

## Local run (optional)

```bash
pip install -r requirements.txt
jupyter notebook kenyan_crop_classification.ipynb
```

Paths in the notebook use `/content/...` (Colab). For local runs, change `BASE_DIR` / `OUTPUT_DIR` to a folder on your machine.
