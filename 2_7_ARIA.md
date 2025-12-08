# 2.7. Use ARIA GUNW InSAR Products

ARIA GUNW InSAR Products can be processed instead of COMET Sentinel-1 LiCSAR products.

## 2.7.1 Downloading ARIA GUNW InSAR Products

Please see the following documents to download the ARIA GUNW InSAR products.

- [ARIA Sentinel-1 GUNW Product Guide](https://hyp3-docs.asf.alaska.edu/guides/gunw_product_guide/)
- [aria-tools/ARIA-tools: Tools for exploiting ARIA standard products](https://github.com/aria-tools/ARIA-tools)
- [Downloading GUNW products using ariaDownload.py](https://github.com/aria-tools/ARIA-tools-docs/blob/master/JupyterDocs/ariaDownload/ariaDownload_tutorial.ipynb)

Then, prepare time series data by `ariaTSsetup.py` in [ARIA-tools](https://github.com/aria-tools/ARIA-tools). Please see the following tutorial for more details:

- [ariaTSsetup_tutorial.ipynb](https://github.com/aria-tools/ARIA-tools-docs/blob/master/JupyterDocs/ariaTSsetup/ariaTSsetup_tutorial.ipynb)

`-l 'unwrappedPhase,coherence,amplitude,lookAngle'` option needs to be specified. You can crop the data by `-b` option.


## 2.7.2 Convert to LiCSBAS format

Run

```
LiCSBAS_aria2geoc.py
```

to create the LiCSBAS format GEOC directory. Please see the help message by `LiCSBAS_aria2geoc.py -h` for options.

## 2.7.3 Run LiCSBAS

Run from step02 by `batch_LiCSBAS.sh`.
