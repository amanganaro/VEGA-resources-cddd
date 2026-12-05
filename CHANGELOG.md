# Changelog

## 1.2.0 - 2026-12-04

Republished on 2026-12-05, with the same version and before anyone used it, to carry
`VEGA_global_V4.yml` in place of `VEGA_global_V3.yml`: the Python environment was renamed when the
dead `tensorflow==2.10.0` dependency was taken out of it. Every other entry of the zip is unchanged,
byte for byte. **Requires Core 1.4.0 as republished on 2026-12-05**, which looks for
`VEGA_global_V4`.
- `descriptor/cddd.zip` (590 MB) replaced by `descriptor/cddd_1_1_0.zip` (98 MB): the runtime files of
  `descriptors/cddd_1_1_0` of VEGA-python-models commit 2cce522, under a top folder of the same name. The encoder runs
  in NumPy, without TensorFlow, and needs only the `VEGA_global_V3` environment of the Python models, whose file is
  the only environment file left in the zip: `VEGA_global_V2.yml`, used by nothing, is gone.
- Reproducibility: the filler molecules up to a multiple of 128 rows that `app-cddd.py` added are gone; the encoder
  always multiplies blocks of 16 rows, padded with empty rows, so a molecule's descriptors do not depend on what is
  computed with it.
- Descriptor values differ from the TensorFlow ones by at most 3.2e-06. On the training sets and the golden dataset
  of the 29 models that use them, four molecules change class, all within 0.02 of the 0.5 boundary: three of
  ACE_ONTOX and one of BMP_ONTOX. Details in the CHANGELOG of VEGA-python-models.
- Requires Core 1.4.0, which extracts the zip into its own versioned folder.

## 1.1.1 - 2026-11-22
- `cddd/app-cddd.py` inside `cddd.zip` updated to the version of VEGA-python-models commit 3af8015: it reads the
  trained model from the `default_model` folder next to the script, where the zip extracts it, and falls back to the
  default location of the cddd library (appdirs) when that folder is missing. VEGA Core can then keep every CDDD file
  in its own folder; Core releases up to 1.3.24, which move the model to the library location, keep working through
  the fallback. Descriptors are byte-identical. All other entries of the zip are unchanged.

## 1.1.0 - 2026-11-21
- `cddd/app-cddd.py` inside `cddd.zip` updated to the version of VEGA-python-models commit 90be04e: it fills the
  encoder tensor up to a multiple of 128 rows, which makes the CDDD descriptors reproducible between processes.
  1.0.0 still carried the older script, so every fresh extraction ran without the fix. All other entries of the zip
  are unchanged. Published on Nexus `protoqsar-maven-releases`.
- Installations that already extracted CDDD keep their own copy of the script: extraction happens only when the
  CDDD folders are missing.

## 1.0.0 - 2026-11-21
- Serialized CDDD model `descriptor/cddd.zip`, moved here unchanged (byte-identical) from VEGA Core 1.3.23.
  Published on Nexus `protoqsar-maven-releases`.
