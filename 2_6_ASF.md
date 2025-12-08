# 2.6. Use ASF On Demand InSAR Products

ASF On Demand InSAR Products can be processed instead of COMET Sentinel-1 LiCSAR products.

## 2.6.1 Ordering On Demand InSAR Products in ASF

Please see the following documents to order on demand InSAR products.

- [Ordering On Demand InSAR Products](https://hyp3-docs.asf.alaska.edu/guides/insar_product_guide/#ordering-on-demand-insar-products)
- [Sentinel-1 InSAR Product Guide](https://hyp3-docs.asf.alaska.edu/guides/insar_product_guide/)
- [InSAR On Demand!](https://storymaps.arcgis.com/stories/68a8a3253900411185ae9eb6bb5283d3)

## 2.6.2 Convert to LiCSBAS format

Once the on demand InSAR products got ready, download them and run

```
LiCSBAS_asf2geoc.py
```

to create the LiCSBAS format GEOC directory. Please see the help message by `LiCSBAS_asf2geoc.py -h` for options.

## 2.6.3 Run LiCSBAS

Run from step02 by `batch_LiCSBAS.sh`.
