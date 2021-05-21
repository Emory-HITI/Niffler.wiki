Niffler uses major and minor versions to track its progress and significant updates.

# Niffler-0.1.0
* Starts from 0.1.0 as this is a direct import from an existing [Sharmalab](https://github.com/sharmalab) private repository.
* First Alpha Release as a public repository.
* **meta-extraction** module for real-time DICOM receiver based on DCM4CHE storescp and pydicom.
* **cold-exraction** module for on-demand DICOM receiver with <EMPI, Accession> or <Accession>
* **png-extraction** module based on pydicom to convert DICOM to PNG.
* Scanner utilization scripts
* Scanner clock-calibration scripts
* IVC Filter scripts

## Niffler-0.1.1
* On-demand extraction extended to include date-based extractions, <EMPI, date>

# Niffler-0.2.0
* A night-only mode for on-demand extractions
* Refactor cold-extraction module

## Niffler-0.2.1
* Bug fixes

## Niffler-0.2.2
* Automatically stop the on-demand extraction processes when the retrieval is complete.

## Niffler-0.2.3
* More descriptive error logs

# Niffler-0.3.0
* Allow safe parallel executions of on-demand extraction.

# Niffler-0.4.0
* Refactor module structure to follow Apache Maven 3 folder style.

## Niffler-0.4.1
* Pickle with a human-readable protocol for png-extraction.

## Niffler-0.4.2
* Distributed version of png-extraction with slurm and multiple local processes.
* Remove hard-coded values from meta-extraction

## Niffler-0.4.3
* Refactor meta-extraction and png-extraction.

## Niffler-0.4.4
* Skip accessions with no valid EMPI.

## Niffler-0.4.5
* An email sender to inform the completion of cold-extraction and png-extraction.

## Niffler-0.4.6
* Make the number of processes for the png-extraction configurable.

## Niffler-0.4.7
* Optimizations to the png-extraction module.

## Niffler-0.4.8
* Make split into chunks in png-extraction a configurable parameter.


# Niffler-0.5.0
* Refactor png-extractor

# Niffler-0.5.1
* Fixes to png-extraction.
* *  Anonymize the file name.
* *  Flexible hierarchy of png storage.
* *  Troubleshoot instructions.

