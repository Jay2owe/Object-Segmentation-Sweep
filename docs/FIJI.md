# Object Segmentation Sweep

Choose a segmentation threshold.

[Run in Fiji](#run-in-fiji) | [Read and save results](#read-and-save-results) | [Worked example](#worked-example) | [Automation](#automation) | [Numerical results and CSV](Analysis.md)

## Install

Download the plugin JAR from [Releases](https://github.com/Jay2owe/Object-Segmentation-Sweep/releases/latest). Put one version in the Fiji `plugins` folder and restart Fiji. Check for **Plugins > Object Segmentation Sweep**.

## Prepare your data

Open one image. Select a representative area with dim objects, bright objects and background.

### Practice images

To make three example stacks without downloading data, run the [practice macro](#create-practice-stacks). Sweep Practice signal. The four objects have different intensities. Increasing the threshold above 50 removes the dimmest object.

## Run in Fiji

1. Open **Plugins > Object Segmentation Sweep**.
2. Choose the channel and classical engine.
3. Sweep threshold from 10 to 60 in steps of 5. Inspect the grid, pick a setting and enable auto-save.

## Settings

From and To bound the sweep. Step controls sampling. A nonrectangular selection uses its bounding box.

## Read and save results

Read sweep_results.csv by combination and compare counts against grid.png. Check pick_summary.csv. A completed pick adds picked_settings.txt and a TIFF under labels.

## Worked example

An inclusive 10 through 60 sweep at step 5 gives 11 values. Compare the first and last masks for merged objects or lost dim objects before choosing.

![Example sweep grid for comparing segmentation settings](../images/grid.png)

Example sweep grid for comparing segmentation settings.

### Example output

Eleven thresholds test four blocks with intensities from 50 to 200. Compare the first and last counts to see where the weakest object drops out.

| Combination | threshold | Objects | Flags |
| --- | --- | --- | --- |
| 1 | 10 | 4 | UNCALIBRATED |
| 2 | 15 | 4 | UNCALIBRATED |
| 11 | 60 | 3 | UNCALIBRATED |

[Reproduce this table with the practice script](Analysis.md#worked-example).

## Automation

[Run a self-contained Groovy example and export measurements](Analysis.md).

Open **Plugins > New > Macro** in Fiji. Replace the input path. Remove hide_display to inspect the interactive output. Paste the command and choose **Run**.

```java
run("Object Segmentation Sweep",
    "image=[C:/data/image.tif] channel=1 engine=classical " +
    "sweep=threshold from=10 to=60 step=5 pick=both hide_display");
```

### Create practice stacks

Open **Plugins > New > Macro** and run this block separately. It creates two label images and one raw signal. Use the window names in your analysis.

```java
// Run in Fiji with no project required. Creates three new images, leaving existing images alone.
newImage("Practice A", "16-bit black", 64, 64, 5);
a = getImageID();
newImage("Practice B", "16-bit black", 64, 64, 5);
b = getImageID();
newImage("Practice signal", "16-bit black", 64, 64, 5);
signal = getImageID();
for (z=2; z<=4; z++) {
    for (id=1; id<=4; id++) {
        x = 16 + 32*((id-1)%2);
        y = 16 + 32*floor((id-1)/2);
        selectImage(a);
        setSlice(z);
        square(x-4,y-4,id);
        selectImage(b);
        setSlice(z);
        square(x-2,y-4,id);
        selectImage(signal);
        setSlice(z);
        square(x-4,y-4,50*id);
    }
}
ids = newArray(a,b,signal);
for (i=0; i<ids.length; i++) {
    selectImage(ids[i]);
    setSlice(3);
    resetMinAndMax();
}
function square(left,top,value) {
    for (yy=top; yy<top+8; yy++)
        for (xx=left; xx<left+8; xx++)
            setPixel(xx,yy,value);
}
```

## Troubleshooting

If the label file is absent, check whether a combination was picked.

## Command reference

- **Plugins > Object Segmentation Sweep**
- **Plugins > Object Segmentation Sweep Batch**
