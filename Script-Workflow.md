# Script Workflow
This section outlines the key tasks performed by the script in the order they are executed. Each task is explained below, with relevant details on the processing steps.
## Folder Navigation and Setup

The script begins by setting the working directory where your observation folders are located and the SAS calibration file path. It loops through each observation folder, checking for the presence of necessary files (e.g., attitude files, calibration files) before proceeding with further analysis.

If any required files are missing, the script skips that folder and logs an error for later review.