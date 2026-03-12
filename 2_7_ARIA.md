# 2.7. Use ARIA GUNW InSAR Products

ARIA GUNW InSAR Products can be processed instead of COMET Sentinel-1 LiCSAR products.

## 2.7.1 Downloading ARIA GUNW InSAR Products

Please see the following documents to download the ARIA GUNW InSAR products.

- [ARIA Sentinel-1 GUNW Product Guide](https://hyp3-docs.asf.alaska.edu/guides/gunw_product_guide/)
- [Accessing NISAR Data Overview](https://nisar-docs.asf.alaska.edu/access-overview/)
- [aria-tools/ARIA-tools: Tools for exploiting ARIA standard products](https://github.com/aria-tools/ARIA-tools)
- [Downloading GUNW products using ariaDownload.py](https://github.com/aria-tools/ARIA-tools-docs/blob/master/JupyterDocs/ariaDownload/ariaDownload_tutorial.ipynb)

Then, prepare time series data by `ariaTSsetup.py` in [ARIA-tools](https://github.com/aria-tools/ARIA-tools). Please see the following tutorial for more details:

- [ariaTSsetup_tutorial.ipynb](https://github.com/aria-tools/ARIA-tools-docs/blob/master/JupyterDocs/ariaTSsetup/ariaTSsetup_tutorial.ipynb)

For example, NISAR products can be prepared by 

```
area="37.2 38.1 138.7 139.4"
track=38
ariaDownload.py -t $track -b "$area" --mission NISAR
ariaTSsetup.py -f 'products/*' -b "$area" -l 'unwrappedPhase,coherence,amplitude,lookAngle' -of GTiff
```

For Sentinel-1 products,

```
area="35.3 35.6 140.2 140.5"
ariaDownload.py -t 46 -b "$area" -s 20230101 -e 20230301
ariaTSsetup.py -f 'products/*' -b "$area" -l 'unwrappedPhase,coherence,amplitude,lookAngle' -of GTiff
```

## 2.7.2 Convert to LiCSBAS format

Run

```
LiCSBAS_aria2geoc.py
```

to create the LiCSBAS format GEOC directory. Please see the help message by `LiCSBAS_aria2geoc.py -h` for options.

## 2.7.3 Run LiCSBAS

Run from step02 by `batch_LiCSBAS.sh`.
