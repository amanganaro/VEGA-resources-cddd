# VegaResources-Cddd

Maven artifact `InSilico:VegaResources-Cddd` holding only the CDDD descriptor calculator, as a versioned zip:
`src/main/resources/descriptor/cddd_1_1_0.zip` (~98 MB, stored with Git LFS).

The zip is the runtime content of `VEGA-python-models/descriptors/cddd_1_1_0`, under a top folder of the same
name:

| Entry | |
| --- | --- |
| `app-cddd.py` | Entry point: reads a CSV of SMILES, writes one descriptor file per molecule. |
| `cddd_preprocessing.py`, `cddd_encoder.py` | Preprocessing and the NumPy encoder (no TensorFlow). |
| `encoder_model/cddd_encoder.npz` | Trained encoder weights and token vocabulary. |
| `VEGA_global_V2.yml`, `VEGA_global_V3.yml` | Environment files; the descriptors run under `VEGA_global_V3`. |
| `LICENSE` | MIT license of the original CDDD implementation the scripts derive from. |

The documentation, the verification report and the development tools of that folder are not packed.

`insilico.core.python.CdddDescriptors` (VEGA Core) knows which CDDD version it expects (the folder name,
`cddd_1_1_0`), reads `/descriptor/cddd_1_1_0.zip` from the classpath and extracts it to
`<VEGA root>/descriptors/cddd_1_1_0` the first time the descriptors are computed. As for the Python models, the
version in the folder name is what tells an installation that it has to extract a new release: an older CDDD folder
is never reused, and the Core removes it.

## Reproducibility

The same molecule always gets the same descriptors, whatever else is computed with it: the encoder multiplies
matrices of a fixed number of rows (16), padded with empty rows, so the math library always sees the same shape.
This replaces the filler molecules up to a multiple of 128 rows that `app-cddd.py` added up to 1.1.1. The guarantee
holds within one installation; the README of VEGA-python-models explains what depends on the installed BLAS and why
`tools/check_encoder_determinism.py` has to pass on every machine VEGA is deployed to.

## Updating

The source of truth is the `descriptors/cddd_<version>` folder of VEGA-python-models. When it changes:

1. the CDDD version there changes too, and so does the folder name;
2. rebuild the whole zip from that folder, named after it, with a tool that writes sizes in the local headers
   (Python `zipfile`, or `java.util.zip`; never update a zip in place with .NET or Explorer), remove the old zip and
   check every entry with `java.util.zip.ZipInputStream`;
3. release a new version here, and a Core release that expects the new folder name.

Only the model modules that use CDDD descriptors declare this artifact (with the default compile scope, not
`optional`, so that it reaches `VegaModels-All` and the GUI transitively):

- `VegaModels-ApicalCardioTox`, `VegaModels-CardioToxMultitask`, `VegaModels-DiliBayer`,
  `VegaModels-MitochondrialDysfunction` (VEGA-models-human)
- `VegaModels-ONTOX-assay` (VEGA-models-other)

```xml
<dependency>
    <groupId>InSilico</groupId>
    <artifactId>VegaResources-Cddd</artifactId>
    <version>1.2.0</version>
</dependency>
```

Release: `mvn deploy` (Nexus `protoqsar-maven-releases`), then an annotated tag named after the version and a
fast-forward of the `release` branch.
