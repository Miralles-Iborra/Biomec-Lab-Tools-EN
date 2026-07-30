# Biomec-Lab-Tools-EN

Tools and scripts for processing, analysing and visualising biomechanical, physiological and sports-performance data with Python.

## Introduction

The analysis of human movement and sports performance often involves handling large volumes of data from different sources, including motion-capture systems, force platforms, electromyography, GPS devices, heart-rate monitors, video-analysis applications and ratings of perceived exertion questionnaires.

Although many tasks can initially be completed using spreadsheets or commercial software, these resources do not always allow procedures to be automated, analyses to be reproduced consistently or processing methods to be adapted to the specific characteristics of each project. In these situations, programming provides a flexible alternative for developing tailored and reproducible solutions.

This repository contains scripts, Google Colab notebooks and practical examples aimed primarily at biomechanics, physiotherapy and sports medicine. The tools have been developed to facilitate procedures that would otherwise require a considerable amount of manual work.

Each tool addresses a specific need and, whenever possible, includes an explanation of how it works, the required input files, the methodological decisions applied and guidance on interpreting the results.

The purpose of this repository is not to provide universal solutions, but to share transparent, modifiable and reproducible resources that can be adapted to different research and professional-practice contexts.

## Using the tools in Google Colab

In the Google Colab notebooks, processing is carried out through executable cells, so there is no need to install Python or use an external application.

1. Open the notebook using the **Open in Google Colab** button.
2. Run the cells in the indicated order.
3. Select the data-input mode.
4. Upload the requested files or use the example data.
5. Review the signals and select the events of interest.
6. Check the results and download the generated files.

## Disclaimer

The scripts should be regarded as supporting tools for research, teaching and professional practice. Users are responsible for checking data quality, the suitability of the procedures and the interpretation of the results.

## Contributions

Suggestions, corrections and proposals for improvement are welcome. You may also open an issue or propose changes through a pull request.

## Available scripts

### Heart-rate zone analysis

Interactive tool for calculating the accumulated time spent in different heart-rate zones during the strength, functional and endurance components of each session.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://drive.google.com/file/d/12Ty7U9angkoyk7MubRY4YtIsXj53OPaf/view?usp=sharing)

### Force-platform jump analysis

Tool developed in Google Colab to import, process and visualise data recorded using one or two force platforms during different types of vertical jump.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://drive.google.com/file/d/1d_Fbtbi0FKoxgGgjXnEL2yr1gIYydajv/view?usp=sharing)

The notebook supports three input modes:

1. Upload a file exported directly from the force platform.
2. Upload a previously organised data matrix.
3. Use the example data included in the notebook.

The tool facilitates inspection of the recorded signals and analysis of the main mechanical variables related to jumping.

Its features include:

- Detection and selection of jump events.
- Visualisation of vertical force over time.
- Calculation of total force when two platforms are used.
- Estimation of centre-of-mass acceleration.
- Calculation of velocity by integrating acceleration.
- Estimation of vertical centre-of-mass displacement.
- Combined visualisation of force, acceleration, velocity and displacement.
- Interactive plots with panning, zooming and interval selection.
- Visual selection of the event of interest within the time series.
- Export of results for subsequent analyses.

## Licence

[![Creative Commons Attribution 4.0 International Licence](https://i.creativecommons.org/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/deed.en)

This work is licensed under a [Creative Commons Attribution 4.0 International Licence](https://creativecommons.org/licenses/by/4.0/deed.en).

## Author

**Aarón Miralles Iborra**

## Last updated

30 July 2026
