# ExactCycles

Reproducibility materials for **Exact DP-to-Pufferfish Conversion on Binary Cycles** by Zaobo He, Yulin Cao and Zhipeng Cai.

**[Download ExactCycles_TDSC_R48_Artifact.zip](https://github.com/zhe4gsu13-jpg/ExactCycles/releases/download/r48/ExactCycles_TDSC_R48_Artifact.zip)** (61.8 MiB) · [R48 release](https://github.com/zhe4gsu13-jpg/ExactCycles/releases/tag/r48)

The release asset contains the data splits, fitted priors, verification code, experimental records and certificate generators for the paper and its technical appendix. GitHub’s automatic source archives contain only the repository files.

## Verify the download

The ZIP contains 64,803,203 bytes. Its SHA-256 digest is

```text
864c27deb13fd5a331dea6d18e3dc945706276ceefcb9b4e85cf48ea408afc0c
```

## Run the offline checks

Extract the ZIP into a writable directory. Run these commands there with CPython 3.12 and assertions enabled.

```sh
python -B verify.py --integrity-only
python -B verify.py --legacy --jobs 2
```

Both commands use the Python standard library. The full run generates two certificate collections from the supplied inputs. Allow several minutes and about 310 MiB of disk space including the extracted files. A successful run ends with `PASS` after 64 verification modules, 462 finite certificates and 650 window bundles.

## Reproduce the experiments

Inside the ZIP, `README.md` describes the verification options. `EVIDENCE.md` maps the manuscript tables and appendix results to the data. `BASELINES.md` explains the comparison methods. `REPLAY.md` lists the commands and dependencies for fitting, timing, simulations and figure generation.
