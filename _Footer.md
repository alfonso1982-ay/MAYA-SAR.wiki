Summary

MAYA-SAR is a specialized SAR processing pipeline focused on mapping ecological change through multi-temporal analysis of VV/VH polarization data. Operating over the 2018-2025 period, the system provides automated processing from raw satellite data to ecological change products, supporting research and monitoring applications in forestry, agriculture, conservation, and land use planning. The dual-polarization approach enables detailed characterization of vegetation structure and surface properties, while the multi-year temporal scope supports detection of both gradual trends and abrupt changes in ecological systems.

MAYA-SAR Overview
Purpose and Scope

This document provides an introduction to the MAYA-SAR system, its core objectives, and operational scope. It covers the fundamental concepts of multi-temporal SAR analysis, the dual-polarization (VV/VH) approach, and the seven-year study period (2018–2025). For detailed information about specific subsystems, see:

System architecture and pipeline components: System Architecture

SAR data processing techniques: SAR Data Processing

Temporal analysis methodology: Multi-Temporal Analysis

Analytical methods and algorithms: Radar Analysis Methods

What is MAYA-SAR?

MAYA-SAR (Mapping Ecological Change through Multi-Temporal VV/VH Radar Analysis) is a Synthetic Aperture Radar (SAR) processing pipeline designed to detect, quantify, and map ecological changes over time. The system leverages dual-polarization radar data (VV and VH channels) from satellite missions to identify transformations in vegetation structure, land cover, and surface characteristics across a seven-year period from 2018 to 2025.

The project name combines "MAYA" with "SAR" to create a memorable identifier for this specialized ecological monitoring system focused on temporal radar analysis.
Core Objectives

MAYA-SAR is designed to achieve the following primary objectives:

* Multi-Temporal Monitoring:Track ecological changes across consecutive years from 2018 to 2025, enabling detection of both gradual and abrupt transformations
* Dual-Polarization Analysis:Utilize VV (vertical-vertical) and VH (vertical-horizontal) polarization channels to capture different scattering mechanisms related to vegetation structure and surface properties
* Ecological Change Mapping:Generate spatially explicit maps showing the location, type, and magnitude of ecological transformations
* Year-to-Year Comparison:Implement systematic comparison methodologies to identify statistically significant changes between temporal acquisitions
* Automated Processing:Provide a pipeline architecture that processes raw SAR data through to final ecological products with minimal manual intervention

Temporal Scope: 2018–2025

The MAYA-SAR system operates over a seven-year study period spanning from 2018 to 2025. This temporal window was selected to:

* Capture medium-term ecological trends and transitions
* Enable detection of both seasonal variations and inter-annual changes
* Provide sufficient temporal depth for trend analysis and anomaly detection
* Cover a period of significant environmental change and monitoring interest
* The multi-year scope allows for various temporal comparison strategies, including:
* Sequential comparison: Year N vs. Year N+1
* Baseline comparison: Each year vs. reference year (e.g., 2018)
* Trend analysis: Statistical analysis of changes across all years
* Anomaly detection: Identification of unusual patterns relative to the temporal baseline

For detailed temporal analysis methodology, see Multi-Temporal Analysis and Temporal Coverage (2018–2025).
<img width="1693" height="373" alt="image" src="https://github.com/user-attachments/assets/b21ddbd6-7520-4c5f-97ce-00b1150ad208" />

VV/VH Polarization Fundamentals

MAYA-SAR employs dual-polarization SAR data, specifically VV and VH channels, to extract ecological information:

* VV Polarization (Vertical-Vertical)
* Transmit and receive: Vertical polarization in both directions
* Primary sensitivity: Surface roughness, soil moisture, and volume scattering from vertical structures
* Ecological applications: Detecting changes in canopy height, biomass, and surface water
* VH Polarization (Vertical-Horizontal)
* Transmit: Vertical polarization
* Receive: Horizontal polarization
* Primary sensitivity: Volume scattering from complex vegetation structures
* Ecological applications: Monitoring vegetation density, forest structure, and land use changes

VV/VH Ratio

The ratio between VV and VH backscatter provides enhanced discrimination between different land cover types and vegetation conditions. Changes in this ratio over time indicate structural transformations in the landscape.

<img width="562" height="736" alt="image" src="https://github.com/user-attachments/assets/6f1cedbb-75cc-43df-a4ab-b14257fd6324" />
Ecological Change Detection Approach

MAYA-SAR employs a systematic approach to detecting ecological changes:

* Baseline Establishment: Use early-period data (2018–2019) to establish reference conditions
* Temporal Monitoring: Continuously process new acquisitions (2020–2025) with consistent methodology
* Statistical Comparison: Apply change detection algorithms to identify significant deviations
* Ecological Interpretation: Classify detected changes into meaningful ecological categories (deforestation, reforestation, land use conversion, etc.)
* Validation: Cross-reference detected changes with ground truth or complementary datasets
* The system focuses on identifying:
* Gradual changes: Slow trends in vegetation health or land cover composition
* Abrupt changes: Sudden transformations such as deforestation events or natural disturbances
* Cyclic patterns: Seasonal or inter-annual variations that may indicate management practices or climate impacts

System Capabilities Overview

MAYA-SAR provides six major functional capability areas:
<img width="1705" height="147" alt="image" src="https://github.com/user-attachments/assets/36289777-e51a-4292-ac80-d24590c7e1cf" />

Repository Structure and Key Components

While MAYA-SAR is in early development, the repository is organized around the following conceptual structure:

README.md:Project overview and branding	                   
Data ingestion modules:SAR data acquisition and validation	           
Preprocessing pipeline:Calibration, correction, filtering	                   
Polarimetric processing:VV/VH analysis and ratio computation	           
Temporal database:Multi-year data storage and indexing	           
Change detection algorithms:Statistical and threshold-based methods	           
Output generation:Map production and reporting	  

System Architecture at a Glance
The following diagram illustrates how the MAYA-SAR pipeline transforms raw satellite data into ecological change products:
<img width="1724" height="322" alt="image" src="https://github.com/user-attachments/assets/b3f017a2-579f-4e36-a065-2ed2aee33080" />
                 
Data Sources and Satellite Missions
MAYA-SAR is designed to work with SAR data from satellite missions providing VV/VH dual-polarization data, including:

* Sentinel-1: European Space Agency's C-band SAR mission with global coverage
* Other C-band missions: Compatible SAR satellites with dual-polarization capability
* Archive data: Historical acquisitions from 2018 onwards

The system requires:

Dual-polarization capability (VV + VH)
Consistent spatial resolution across temporal acquisitions
Regular revisit frequency to support multi-temporal analysis
Metadata for precise georeferencing and calibration

Use Cases and Applications
MAYA-SAR supports various ecological monitoring and research applications:
<img width="698" height="318" alt="image" src="https://github.com/user-attachments/assets/fb7704f3-da39-44d9-a97d-29c5e4870df7" />

Next Steps
To explore specific aspects of the MAYA-SAR system:

* Understanding the architecture: See System Architecture for pipeline design and component organization
* SAR processing details: See SAR Data Processing for preprocessing and calibration methods
* Temporal analysis methods: See Multi-Temporal Analysis for year-to-year comparison techniques
* Analytical techniques: See Radar Analysis Methods for feature extraction and change detection algorithms
* Output products: See System Outputs for information on maps and reports
* Technical terminology: See Key Terminology for definitions of SAR and ecological concepts
