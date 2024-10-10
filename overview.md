# XMM-Newton Data Processing Wiki
## Overview

Welcome to the XMM-Newton Data Processing Wiki! This wiki provides detailed instructions and guidelines on how to process X-ray observation data from XMM-Newton using a comprehensive Zsh script. The script automates various data processing tasks including image creation, exposure map generation, source detection, background estimation, and sensitivity map production.

The purpose of this page is to walk you through the combined functionality of four distinct scripts that manage the data pipeline, ensuring smooth and efficient processing of multiple observation datasets.
[Overview](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/overview)

## Table of Contents

*     [Overview](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/overview)
*     [Requirements](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/requirements)
*     [Script Workflow](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#script-workflow)
    *     [Folder Navigation and Setup](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#folder-navigation-and-setup)
    *     [Image Creation](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#image-creation)
    *     [Exposure Map Generation](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#exposure-map-generation)
    *     [Mask Creation](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#mask-creation)
    *     [Source Detection](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#source-detection)
    *     [Background Estimation](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#background-estimation)
    *     [Maximum Likelihood Source Detection](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#maximum-likelihood-source-detection)
    *     [Sensitivity Map Generation](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#sensitivity-map-generation)
*     [Error Handling and Logging](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#error-handling-and-logging)
*     [Running the Script](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#running-the-script)
*     [Troubleshooting](https://github.com/DavidBrynnHouse/AGN_XMM/wiki/_new#troubleshooting)