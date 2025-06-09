# 2.1. Identify Frame ID

## Identify Frame ID on COMET-LiCS Web

First, you need to identify the frame to process which includes your area of interest. LiCSAR products are provided on a predefined LiCSAR frame basis. You can see the area of frames, frame IDs, and the number of available interferograms on the [COMET-LiCS web portal](https://comet.nerc.ac.uk/COMET-LiCS-portal/).

<img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS2/images/comet-lics-web_039A_053.png"  width="600">

## Prepare Processing Directory

Once you identified the frame ID to process and confirmed that the sufficient interferograms are available on the frame, make a processing directory and change to the directory, e.g., if the frame ID is 039A_05373_131313,

```bash
mkdir 039A_05373_131313
cd 039A_05373_131313
```

