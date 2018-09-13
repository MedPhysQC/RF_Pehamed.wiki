# QC RF Pehamed Module

## Summary
This module analyses RF images with a Pehamed Alpha phantom. Analysis comprises XRay Edges, Bar Pattern, Cu steps, Low contrast, Uniformity. This module was build starting from the CR_Pehamed_Wellhofer module, so most information given for CR_Pehamed_Wellhofer also applies to this module.

The results of the QC are strongly dependent on the acquisition protocol used.

## Status
Released. The code needs a cleanup.

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* pillow
* numpy
* pydicom
* scipy
* matplotlib

## Acquisition protocol
<FIXME!>

## Selector

### input data
The analysis module expects a dicom_series.

### config
Several config.json files for analysis at dicom_series level are provided. Most configs are for Philips machines. Generally each combination of tube and detector has its own config and its own selector.

The config describes 3 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. Needs the same parameters as qc_series, but the only meaningful parameter is "auto_suffix".
* **qc_series** The actual image analysis. The parameters for this action mostly define the details of the specific phantom used (e.g. type of bar pattern).

### meta
<FIXME!>

### rules
<FIXME!>

## Analysis
<FIXME!>
### Uniformity
### Resolution from bar pattern
### Low contrast resolution
### Cu steps

## Results
<FIXME!>
