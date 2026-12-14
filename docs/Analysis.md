# Object Segmentation Sweep | Sweep thresholds and read the selected settings

[Use the Fiji interface](FIJI.md) | [Arguments](#arguments) | [Result object](#result-object) | [Worked example](#worked-example) | [Export CSV](#export-csv)

## Quick example

[Install the plugin](FIJI.md#install). [Download Practice.groovy](https://raw.githubusercontent.com/Jay2owe/Object-Segmentation-Sweep/main/demo/Practice.groovy) with **Save link as**. Open the file in the Fiji Script Editor, select **Language > Groovy** and click **Run**. The script creates its own input and prints the row count and first row. It requires no plots.

The script defines `analyze(image)`. To change settings, edit its opening lines. This is the complete wrapper around the plugin call.

```groovy
def analyze(image) {
    def options = segsweep.SegSweepParameters.builder()
        .image(image).channel(1)
        .axis(segsweep.sweep.ParameterId.THRESHOLD, 10d, 60d, 5d)
        .pickCriterion(segsweep.SegSweepParameters.PickCriterion.BOTH).build()
    def result = segsweep.SegSweep.run(options)
    def table = result.sweepTable()
    return [result: result, table: table]
}
```

## Arguments

These are the settings used in this example. Optional alternatives are marked separately.

| Input or setting | Meaning |
| --- | --- |
| `image` | Single-channel intensity stack. |
| `channel(1)` | First channel, numbering from one. |
| `axis(THRESHOLD, 10d, 60d, 5d)` | Inclusive range from 10 through 60 in steps of 5. |
| `pickCriterion(BOTH)` | Combine the selection criteria available for this sweep. |

## Result object

`run.table` is an ImageJ ResultsTable ready for export. It has **11 rows** in this run. `run.result` holds the plugin output, including details outside the table. The following names apply to `r = run.result` unless stated otherwise. Optional outputs may be empty or unavailable.

| Member | Meaning |
| --- | --- |
| `sweepTable()` | One row per tested setting. Objects is the count at that threshold. |
| `results()` | Underlying measurements for the combinations. |
| `pick(), pickTable(), pickedCombo()` | Decision, decision table and selected parameter combination. |
| `pickedSettingsToken()` | Encoded settings for reuse. |
| `pickedLabelMap()` | Optional selected segmentation. Check availability before dereferencing. |
| `provenance(), warnings()` | Run settings and interpretation limits. |

## Accessing results

Insert these lines immediately after `def run = analyze(image)` in [the script](../demo/Practice.groovy). Row indices start at zero. Use the exact column heading, including spaces and units.

```groovy
def r = run.result
println r.sweepTable().getValue("Objects", 0)
println r.pickedSettingsToken()
println run.table.getHeadings()
if (run.table.size()) {
    println run.table.getValue("Combination", 0)
}
```

## Worked example

Eleven thresholds test four blocks with intensities from 50 to 200. Compare the first and last counts to see where the weakest object drops out.

Selected columns from the practice CSV. For longer tables the first two rows and last row are shown.

| Combination | threshold | Objects | Flags |
| --- | --- | --- | --- |
| 1 | 10 | 4 | UNCALIBRATED |
| 2 | 15 | 4 | UNCALIBRATED |
| 11 | 60 | 3 | UNCALIBRATED |

To inspect all rows, uncomment `table.show("Measurements")` in the script.

## Export CSV

Insert this after the analysis call. The temporary filename prevents overwriting earlier results. The printed path identifies the saved file.

```groovy
def csv = File.createTempFile("measurements-", ".csv", new File(System.getProperty("user.home")))
run.table.saveAs(csv.path)
println csv.path
```

## Use your own data

Save the downloaded script in your home folder. In a **new** Groovy script, load its method without running the practice input. Select the input image first.

```groovy
def script = new GroovyShell(this.class.classLoader).parse(new File(System.getProperty("user.home"), "Practice.groovy"))
def image = ij.IJ.getImage()
def run = script.analyze(image)
def r = run.result
println run.table.size()
```

## Troubleshooting

UNCALIBRATED means physical scale is missing. Set pixel and slice spacing before comparing volumes across images.
