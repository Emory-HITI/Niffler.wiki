Niffler uses major and minor versions to track its progress and significant updates.

# Niffler-0.1.0
* Starts from 0.1.0 as this is a direct import from an existing [Sharmalab](https://github.com/sharmalab) private repository.
* First Alpha Release as a public repository.
* meta-extraction module for real-time DICOM receiver based on DCM4CHE storescp and pydicom.
* cold-exraction module for on-demand DICOM receiver with <EMPI, Accession> or <Accession>
* png-extraction module based on pydicom to convert DICOM to PNG.
* Scanner utilization scripts
* Scanner clock-calibration scripts
* IVC Filter scripts

# Niffler-0.1.1
* On-demand extraction extended to include date-based extractions, <EMPI, date>

# Niffler-0.2.0
* A night-only mode for on-demand extractions
* Refactor cold-extraction module

# Niffler-0.2.1
* Bug fixes