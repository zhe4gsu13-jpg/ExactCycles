# ExactCycles

Reproducibility materials for **Exact Linear-Time DP-to-Pufferfish Conversion on Binary Cycles**.

[Download ExactCycles_TDSC_Compact_Artifact.zip](https://github.com/zhe4gsu13-jpg/ExactCycles/releases/download/v1.0.0/ExactCycles_TDSC_Compact_Artifact.zip) (60.54 MiB) · [Release v1.0.0](https://github.com/zhe4gsu13-jpg/ExactCycles/releases/tag/v1.0.0)

The named release asset contains the code, datasets, fitted models, experimental results, external comparisons, certificate generators and reference PDFs. GitHub’s automatic source archives contain only the repository files.

## Verify the download

The ZIP is 63,476,911 bytes. Its SHA-256 digest is

```text
524f6164f73990a51485c99a15a2dabc6cfc2c6a2b909f2e10bfec26535a3ee3
```

## Verify the results offline

Extract the ZIP into a writable directory. From that directory, run the following with CPython 3.12 and assertions enabled.

```sh
python -B verify.py --legacy --jobs 2
```

The verifier uses only the Python standard library. It regenerates missing certificates on the first run. Allow several minutes and about 300 MiB of disk space. A successful run ends with `PASS` after 41 verification modules, 462 finite certificates and 650 window bundles.

Inside the ZIP, see `README.md` for verification options, `EVIDENCE.md` for the records behind the paper’s claims, `BASELINES.md` for the comparison methods and `REPLAY.md` for experiment commands and dependencies.

The optional file checks use the original companion document hashes. The submission manuscript adds the GitHub link on page 16. To check the abstract and six main tables against the updated LaTeX archive, place it one directory above the extracted artifact and run

```sh
python -B crosscheck.py ../ExactCycles_TDSC_Submission_LaTeX.zip
```
