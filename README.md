# DLC Assignment 1 | CIC-IDS2017
Study implementation. Confirm the instructor allows AI assistance before using it for assessment. Disclose ChatGPT's role in drafting the notebook, explanations and outline. Describe your actual verification and modifications.

Use Python 3.11 x64 and Git. On Windows, open cmd in this directory.

    py -3.11 -m venv .venv
    .venv\Scripts\activate
    python -m pip install -r requirements.txt
    python -m jupyter lab

Place the official UNB MachineLearningCSV.zip and MachineLearningCSV.md5 in data/ without extracting. Verify with md5sum data/MachineLearningCSV.zip in Git Bash and compare with the MD5 file. DLC.ipynb also verifies the digest. Run from this folder in order in a fresh kernel. Keep counters and outputs. Do not tune after seeing test results. The full pipeline may need more than 16 GB at peak. If reducing data as allowed, sample consistently within each source before concatenation, document fraction, seed, counts and rare labels lost, then regenerate all outputs.

Split and sklearn seed 42. MLP seeds 42, 43, 44. CPU only. Add actual CPU, RAM, OS and elapsed minutes from your run here before submission. Record installed versions with python -m pip freeze > environment.txt.
Manifest entries are zero-based positions after concatenating the sorted CSV members, before filtering. Load with numpy.load('results/manifest.npz'). The original labels and file names remain in meta.
AP denotes average precision (stepwise PR area). Inference is batch prediction time normalized to 10,000 flows, excluding preprocessing. Training time excludes baseline search. MLP times include validation. The naive comparison changes multiple factors including the population, so it cannot isolate scaler leakage.
Keep raw data and inspect_locally.csv private. Submit the executed notebook, README, dependencies, manifest, aggregate results, English PDF and repository URL or git log. Add the team URL here.
