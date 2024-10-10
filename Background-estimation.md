
Background estimation is performed using the `esplinemap` tool, which generates a background map for each detector by fitting a spline to the image. This step enhances source detection by accounting for the background noise in each image.

### **Key Command:**

```bash
esplinemap bkgimageset=MOS1_bkg.ds scut=0.005 imageset=MOS1_image_full.ds \
    nsplinenodes=16 withdetmask=yes detmaskset=MOS1_mask.ds withexpimage=yes \
    expimageset=MOS1_expmap.ds boxlistset=eboxlist_local_1.ds
```
## Parameters:

   * `scut`: Sets the threshold for excluding bright sources when fitting the background.
   * `nsplinenodes`: Defines the number of nodes for the spline fitting algorithm. More nodes provide a more detailed background model.

The background maps (`MOS1_bkg.ds`, `MOS2_bkg.ds`, `PN_bkg.ds`) are then used in the second pass of source detection to improve accuracy.