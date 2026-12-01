# Notebooks of the SanCarGo mood AI

These are copies of the Google Colab notebooks (the originals are stored in the proponents' Google Drive) in which the mood AI was built and tested. They are saved with their outputs. Each notebook is explained cell by cell in the appendix "Colab Notebooks of the Mood AI" of the manuscript, and Section 3.11.1 of Chapter 3 shows how they fit together.

Section and table numbers below are those of the manuscript build of 1 December 2026, and each match was checked against the LaTeX. A blank means no match was found.

| Notebook | Purpose | Manuscript section or table |
|---|---|---|
| `01_Model_And_Dataset_Selection.ipynb` | Checks YAMNet, builds the speech data (RAVDESS) and the music data (DEAM, PMEmo), compares the embeddings for the speech head, finds where neutral falls on the DEAM scale, and tunes the sound-type cutoffs on MUSAN | Tests AI-1, AI-2, AI-3 (planned in Section 3.11.1); results in Sections 4.2.3, 4.2.4, and 4.2.5; Tables 4.6, 4.7, 4.8, 4.9 |
| `02_Window_Level_Validation.ipynb` | Compares the music head trained on windows with the head trained on whole excerpts (DEAM, PMEmo), and checks the speech head on 5.3 s windows | Tests AI-2, AI-3; Sections 4.2.4 and 4.2.5; Tables 4.8, 4.9 |
| `03_Build_And_Verify_AI_Package.ipynb` | Trains the final heads, writes the package that the app uses, builds the golden clips, and checks that the package reproduces the originals | Test AI-6; Section 4.2.8; Table 4.13 |
| `04_Build_Speech_Music_Clip_Kit.ipynb` | Cuts the 200 speech clips and 250 music clips of the clip kit from MUSAN | Tests AI-4 and AI-5 (clip kit described in Section 3.11.1); Sections 4.2.6 and 4.2.7; Table 4.10 |
| `04_Mixed_Audio_Test.ipynb` | Mixes speech and music at eight levels and measures how one source changes the other's label and which order of the two heads to use | Test AI-4; Section 4.2.6 |
| `05_Confirm_Rule_Simulation.ipynb` | Simulates the confirm rule (N identical labels in a row) and picks N | Test AI-5; Section 4.2.7; Table 4.11 |
| `06_Update_Interval_And_Smoothing_Simulation.ipynb` | Builds the pool of window labels, then simulates update intervals and smoothing and picks the interval | Test AI-5; Section 4.2.7; Tables 4.10, 4.12 |
| `07_Car_Recording_Rating_Check.ipynb` | Compares the AI's labels on 30 car recordings with the labels of two blind raters | Test AI-7; Section 4.2.9; Tables 4.14, I.4 |

The tests are planned in the paragraph "Plan for the evaluation of the mood AI" in Section 3.11.1 of Chapter 3, which also has the paragraph and table (Table 3.25) that say how the notebooks fit together.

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
