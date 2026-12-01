# Notebooks of the SanCarGo mood AI

These are copies of the Google Colab notebooks (the originals are stored in the proponents' Google Drive) in which the mood AI was built and tested. They are saved with their outputs. Each notebook is explained cell by cell in the appendix "Colab Notebooks of the Mood AI" of the manuscript, and Section 3.7.11 of Chapter 3 shows how they fit together.

Section and table numbers below are those of the manuscript build of 1 December 2026, and each match was checked against the LaTeX. A blank means no match was found.

| Notebook | Purpose | Manuscript section or table |
|---|---|---|
| `01_Model_And_Dataset_Selection.ipynb` | Checks YAMNet, builds the speech data (RAVDESS) and the music data (DEAM, PMEmo), compares the embeddings for the speech head, finds where neutral falls on the DEAM scale, and tunes the sound-type cutoffs on MUSAN | Sections 3.7.5 and 3.7.6; Tables 3.8, 3.9, 3.10, 3.11 |
| `02_Window_Level_Validation.ipynb` | Compares the music head trained on windows with the head trained on whole excerpts (DEAM, PMEmo), and checks the speech head on 5.3 s windows | Section 3.7.6; Tables 3.9, 3.10 |
| `03_Build_And_Verify_AI_Package.ipynb` | Trains the final heads, writes the package that the app uses, builds the golden clips, and checks that the package reproduces the originals | Section 4.1.1; Table 4.1 |
| `04_Build_Speech_Music_Clip_Kit.ipynb` | Cuts the 200 speech clips and 250 music clips of the clip kit from MUSAN | Sections 3.7.7 and 3.7.8; Table 3.12 |
| `04_Mixed_Audio_Test.ipynb` | Mixes speech and music at eight levels and measures how one source changes the other's label and which order of the two heads to use | Section 3.7.7 |
| `05_Confirm_Rule_Simulation.ipynb` | Simulates the confirm rule (N identical labels in a row) and picks N | Section 3.7.8; Table 3.13 |
| `06_Update_Interval_And_Smoothing_Simulation.ipynb` | Builds the pool of window labels, then simulates update intervals and smoothing and picks the interval | Section 3.7.8; Tables 3.12, 3.14 |
| `07_Car_Recording_Rating_Check.ipynb` | Compares the AI's labels on 30 car recordings with the labels of two blind raters | Section 4.1.2; Tables 4.2, I.4 |

`archive/` holds earlier versions that are kept for the record and are not cited in the manuscript:

| Notebook | Note |
|---|---|
| `archive/03a_Export_Package_Draft_V5.ipynb` | Earlier draft of the package export. Its cells 3 to 5 convert YAMNet to TFLite and the x-vector model to ONNX, so it is kept as the source of those two files, which notebook 03 needs |
| `archive/04a_Mixed_Audio_Test_Superseded.ipynb` | Uses the whole-excerpt music head, not the shipped first-and-last-window reading |

## How to run them

- The notebooks run in Google Colab with Google Drive mounted.
- They read and write files in a Drive folder called `SanCarGo_AI` (features, heads, the clip kit, the pools of labels, and the `ai_package` folder). Do not rename those Drive files, because later notebooks look for them by name.
- The data sets (RAVDESS, DEAM, MUSAN, and PMEmo) are downloaded by the notebooks and are not stored in this repository. PMEmo is read from a `PMEmo.zip` that has to be placed in the `SanCarGo_AI` Drive folder first.
- Run them in the order of their numbers, except that notebook 05 loads `sim_pool.pkl`, which cell 2 of notebook 06 writes.

## Notes from the files

- Notebook 03 expects `yamnet_embeddings.tflite` and `xvector.onnx` to be in `ai_package` already. Cells 3 to 5 of the archived draft `03a` make them, so run those cells first if the files are missing. No result in the manuscript is taken from `03a`.
- In the saved output of `04_Mixed_Audio_Test.ipynb`, the one-line check in cell 3 prints `True`. After a fresh run of cell 2 it is expected to print `False`, because the check looks for the older whole-excerpt reading.
