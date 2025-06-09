# 2. Running LiCSBAS & Quick Start

## Quick Start

Make a working directory with the [frame ID of interest](https://github.com/yumorishita/LiCSBAS2/wiki/2_1_Identify_frame) and move, e.g.,

```bash
mkdir 124D_04854_171313
cd 124D_04854_171313
```

Copy the batch script:

```bash
copy_batch_LiCSBAS.sh
```

then edit the copied `batch_LiCSBAS.sh` , e.g., for Campi Flegrei from September 2016 to May 2018:

```
cat << EOF > params.txt
do05op_clip y
p05_clip_range_geo 14.03/14.22/40.78/40.90
p01_start_date 20160909
p01_end_date 20180508
EOF

edit_batch_LiCSBAS.sh batch_LiCSBAS.sh params.txt
```

Run the batch script:

```bash
./batch_LiCSBAS.sh
```

then all steps from 0-1 (downloading GeoTIFF files) to 1-6 (time series analysis) will run, and `GEOC`, `GEOCml1`, `GEOCml1clip`, `TS_GEOCml1clip` and `log` directories (~26 GB in total) will be created.

You can display the derived time series and velocity:

```bash
LiCSBAS_plot_ts.py -i TS_GEOCml1clip/cum_filt.h5 &
```

<img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS2/images/sample_vel.png"  height="250"><img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS2/images/sample_ts.png"  height="250"> 

To improve the result, edit parameters in `batch_LiCSBAS.sh` and re-run it.

## Workflow

<img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS2/images/workflow.png"  width="500">

Details can be found in the following pages.

1. [Identify Frame ID](https://github.com/yumorishita/LiCSBAS2/wiki/2_1_Identify_frame)
2. [Steps 0-1 to 0-5: Prepare Stack of UNW Data](https://github.com/yumorishita/LiCSBAS2/wiki/2_2_step01_5)
3. [Steps 1-1 to 1-6: Time Series Processing](https://github.com/yumorishita/LiCSBAS2/wiki/2_3_step11_16)
4. [Batch Processing](https://github.com/yumorishita/LiCSBAS2/wiki/2_4_batch_proc)

