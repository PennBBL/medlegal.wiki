


# fMRI Volumetric Analysis - Standard Operating Procedure

## Purpose

This document provides step-by-step instructions for performing volumetric analysis on fMRI (functional Magnetic Resonance Imaging) scans. This procedure can be followed by both technical and non-technical personnel.

------------------------------------------------------------------------

## Prerequisites

-   Access to MRI/PET imaging data
-   Required software (to be specified)
-   Computing system with adequate processing power

------------------------------------------------------------------------

## Procedure

### Step 1: Acquire Imaging Data from Client

Receive the MRI and PET scan files from the client (law firms or legal institutions)

**Actions:**

1.  Coordinate with the client's legal/compliance department to receive imaging data

2.  Ensure all necessary authorization and consent forms are completed

3.  Verify that you have received: - MRI scans - PET scans (if applicable) - Any accompanying metadata or patient information (de-identified as appropriate)

4.  Document the receipt of files including date and source

**Expected file formats:** DICOM (.dcm), NIfTI (.nii), or other medical imaging formats

------------------------------------------------------------------------

### Step 2: Store Raw Data in Penn Box

Save the original imaging files in a secure cloud storage location as your permanent backup

**Actions:**

1.  Log into Penn Box (University of Pennsylvania's secure cloud storage)

2.  Navigate to the appropriate project folder for this analysis

3.  Create a new folder using the subject's name or ID - **Naming convention:** Use a consistent format (e.g., "SubjectID_LastName_Date" or "Case_2024_001") - **Example:** `Subject_JDoe_20241216` or `Case_2024_045`

4.  Upload ALL received data files into this newly created subject folder

5.  Verify that all files have been successfully uploaded (check file count and sizes)

⚠️ **CRITICAL:** This is your **RAW DATA** folder - Do NOT move files from this location - Do NOT modify or edit any files in this folder - Do NOT delete anything from this folder - This serves as your original backup and reference

**Why this matters:** Raw data preservation ensures you can always return to the original files if something goes wrong during analysis.

------------------------------------------------------------------------

### Step 3: Quality Check with Horos App

Visually inspect the imaging data to ensure T1 images are present and data quality is acceptable

**Actions:**

1.  Download and install Horos app (free DICOM viewer for Mac) - Visit: <https://horosproject.org> - Download and install the application

2.  Open Horos and import the DICOM folder:

    -   Click "File" → "Import" → "Files"
    -   Navigate to and select your DICOM folder
    -   Click "Import"

3.  Check for T1 images:

    -   Look through the imported series list
    -   Identify T1-weighted images (typically labeled as "T1", "T1W", "MPRAGE", or similar)
    -   Verify T1 images are present

4.  Perform Quality Assurance (QA):

    -   **Check file count:** Verify the number of DICOM files matches expected count
    -   **Visual inspection:** Open and scroll through the T1 images
    -   **Look for issues:**
        -   Motion artifacts (blurring or ghosting)
        -   Incomplete scans (missing slices)
        -   Obvious scanner artifacts
        -   Poor image quality or contrast
    -   **Document any problems:** Take notes or screenshots of any issues found

**What to do if problems are found:** - Document all issues clearly - Contact the client if scans are unusable or incomplete - Note issues in your project records before proceeding

------------------------------------------------------------------------

### Step 4: Log into BBL Server

Connect to the Brain Behavior Laboratory computing server where analysis will be performed

**Actions:**

1.  Open a terminal or command prompt on your computer - **Mac/Linux:** Open "Terminal" application - **Windows:** Open "Command Prompt" or "PowerShell"

2.  Type the following command and press Enter: `ssh your_username@bblsub2.pmacs.upenn.edu` - Replace `your_username` with your actual BBL username

3.  Enter your password when prompted (note: the cursor won't move as you type for security)

4.  You should now be connected to the BBL server

**What success looks like:** You'll see a command prompt that shows you're logged into the BBL server

------------------------------------------------------------------------

### Step 4: Navigate to Project Directory

Move to the specific folder on the server where medical imaging projects are stored

**Actions:**

1.  Type the following command and press Enter: `cd /project/bbl_gur_medlegal`

2.  Verify you're in the correct location by typing: `pwd` - This should display: `/project/bbl_gur_medlegal`

**What these commands do:** - `cd` = "change directory" (move to a different folder) - `pwd` = "print working directory" (shows your current location)

------------------------------------------------------------------------

### Step 5: Create Subject Folder

Make a new folder for this specific subject's analysis data

**Actions:**

1.  Type the following command and press Enter: `bash    mkdir SubjectName` - Replace `SubjectName` with the same naming convention used in Step 2 - **Example:** `mkdir Subject_JDoe_20241216` or `mkdir Case_2024_045`

2.  Verify the folder was created:

    ``` bash
    ls
    ```

    -   This lists all folders and you should see your newly created folder

**What this command does:** - `mkdir` = "make directory" (creates a new folder) - `ls` = "list" (shows all files and folders in current location)

------------------------------------------------------------------------

### Step 6: Create Data Organization Folders

Navigate into the subject folder and set up the folder structure for organizing data

**Actions:**

1.  Move into the newly created subject folder: `cd SubjectName` - Replace `SubjectName` with your actual folder name

2.  Create two folders for organizing data:

    ``` bash
    mkdir raw_data processed_data
    ```

3.  Verify both folders were created:

    ``` bash
    ls
    ```

    -   You should see both `raw_data` and `processed_data` folders listed

**What these folders will contain:** - `raw_data` = Original imaging files copied from Penn Box - `processed_data` = Analysis results and modified files

------------------------------------------------------------------------

### Step 7: Transfer DICOM Files to Server

Copy the imaging files from your local computer (or Penn Box) to the server's raw_data folder

**Actions:** 1. Open a **NEW** terminal window on your local computer (keep the server connection open in the other window) - **Mac/Linux:** Open another "Terminal" window - **Windows:** Open another "Command Prompt" or "PowerShell" window

2.  Navigate to where your DICOM folder is located on your local computer:

    ``` bash
    cd /path/to/your/DICOM/folder
    ```

3.  Copy the DICOM folder to the server:

    ``` bash
    scp -r DICOM_folder_name your_username@bblsub2.pmacs.upenn.edu:/project/bbl_gur_medlegal/SubjectName/raw_data/
    ```

    -   Replace `DICOM_folder_name` with your actual folder name
    -   Replace `your_username` with your BBL username
    -   Replace `SubjectName` with your subject folder name

4.  Enter your password when prompted

**What this command does:** - `scp` = "secure copy" (transfers files between computers) - `-r` = "recursive" (copies entire folder and all contents)

**Verification:** After transfer completes, go back to your server terminal and check:

``` bash
ls raw_data/
```

------------------------------------------------------------------------

### Step 8: Run Quality Assurance Script

Execute an automated script that converts DICOM files to NIfTI format and generates quality assessment reports

**Actions:**

1.  Create the QA script file:

    ``` bash
    nano qa_conversion.sh
    ```

2.  Copy and paste the following script into the editor:

    ``` bash
    #!/usr/bin/env bash

    # ==============================
    # Module load (for HPC/server environments)
    # ==============================
    module load dcm2niix
    module load fsl
    module load jq

    # ==============================
    # SET THESE PATHS FOR YOUR SUBJECT
    # ==============================
    DICOM_DIR="/project/bbl_gur_medlegal/SubjectName/raw_data/DICOM"
    OUT_DIR="/project/bbl_gur_medlegal/SubjectName/processed_data"

    # Validate paths exist
    if [[ ! -d "$DICOM_DIR" ]]; then
      echo "Error: DICOM directory does not exist: $DICOM_DIR"
      exit 1
    fi

    # Create output directory if it doesn't exist
    mkdir -p "$OUT_DIR"

    # ------------------------------
    # Directories (clear old outputs)
    # ------------------------------
    ANAT_DIR="$OUT_DIR/anat"
    QA_DIR="$OUT_DIR/qa"

    rm -rf "$ANAT_DIR/T1" "$ANAT_DIR/T2" "$QA_DIR"
    mkdir -p "$ANAT_DIR/T1" "$ANAT_DIR/T2" "$QA_DIR"

    # ------------------------------
    # Convert DICOMs recursively
    # ------------------------------
    echo "Converting DICOMs to NIfTI..."
    dcm2niix -z y -b y -f %p_%s -o "$ANAT_DIR" "$DICOM_DIR"

    # ------------------------------
    # QA header files
    # ------------------------------
    echo -e "filename\tSeriesDescription\tIntendedVoxel_mm\tActualVoxel_mm\tIntendedDimensions\tActualDimensions\tSliceThickness\tTR\tTE\tTI\tFlipAngle\tFieldStrength\tManufacturer" \
    > "$QA_DIR/t1_parameters.tsv"

    echo -e "filename\tSeriesDescription\tIntendedVoxel_mm\tActualVoxel_mm\tIntendedDimensions\tActualDimensions\tSliceThickness\tTR\tTE\tEchoTrainLength\tFieldStrength\tManufacturer" \
    > "$QA_DIR/t2_parameters.tsv"

    # ------------------------------
    # Loop over JSON files
    # ------------------------------
    for json in "$ANAT_DIR"/*.json; do
      base=$(basename "$json" .json)
      series_desc=$(jq -r '.SeriesDescription // "NA"' "$json")

      # Identify T1 and T2 sequences
      is_t1=$(jq -r '(.SeriesDescription // "" | test("T1|MPRAGE|SPGR|BRAVO|TFE"; "i")) and (.MRAcquisitionType == "3D")' "$json")
      is_t2=$(jq -r '(.SeriesDescription // "" | test("T2|SPACE|CUBE|VISTA"; "i"))' "$json")

      # fslinfo extraction (ACTUAL dimensions and voxel size from reconstructed NIfTI)
      fsl_dims=$(fslinfo "$ANAT_DIR/$base.nii.gz" | awk '
        /^dim1/ {d1=$2} /^dim2/ {d2=$2} /^dim3/ {d3=$2}
        END {print d1 "x" d2 "x" d3}'
      )
      fsl_vox=$(fslinfo "$ANAT_DIR/$base.nii.gz" | awk '
        /pixdim1/ {p1=$2} /pixdim2/ {p2=$2} /pixdim3/ {p3=$2}
        END {printf "%.3gx%.3gx%.3g", p1, p2, p3}'
      )

      # Extract INTENDED voxel size from JSON metadata
      intended_vox=$(jq -r 'if .PixelSpacing then (.PixelSpacing[0] | tostring) + "x" + (.PixelSpacing[1] | tostring) + "x" + (.SliceThickness // "NA" | tostring) else "NA" end' "$json")

      # Extract INTENDED dimensions from JSON
      intended_dims=$(jq -r 'if .AcquisitionMatrix then if (.AcquisitionMatrix[0] != 0) then (.AcquisitionMatrix[0] | tostring) + "x" + (.AcquisitionMatrix[1] | tostring) + "x" + (.NumberOfSlices // "NA" | tostring) else (.AcquisitionMatrix[1] | tostring) + "x" + (.AcquisitionMatrix[2] | tostring) + "x" + (.NumberOfSlices // "NA" | tostring) end elif .Rows and .Columns then (.Rows | tostring) + "x" + (.Columns | tostring) + "x" + (.NumberOfSlices // "NA" | tostring) else "NA" end' "$json")

      # ---------------- T1 ----------------
      if [[ "$is_t1" == "true" ]]; then
        mv -f "$ANAT_DIR/$base.nii.gz" "$ANAT_DIR/T1/"
        mv -f "$json" "$ANAT_DIR/T1/"

        slice=$(jq -r '.SliceThickness // "NA"' "$ANAT_DIR/T1/$base.json")
        tr=$(jq -r '.RepetitionTime // "NA"' "$ANAT_DIR/T1/$base.json")
        te=$(jq -r '.EchoTime // "NA"' "$ANAT_DIR/T1/$base.json")
        ti=$(jq -r '.InversionTime // "NA"' "$ANAT_DIR/T1/$base.json")
        flip=$(jq -r '.FlipAngle // "NA"' "$ANAT_DIR/T1/$base.json")
        fs=$(jq -r '.MagneticFieldStrength // "NA"' "$ANAT_DIR/T1/$base.json")
        man=$(jq -r '.Manufacturer // "NA"' "$ANAT_DIR/T1/$base.json")

        echo -e "${base}\t${series_desc}\t${intended_vox}\t${fsl_vox}\t${intended_dims}\t${fsl_dims}\t${slice}\t${tr}\t${te}\t${ti}\t${flip}\t${fs}\t${man}" \
          >> "$QA_DIR/t1_parameters.tsv"

      # ---------------- T2 ----------------
      elif [[ "$is_t2" == "true" ]]; then
        mv -f "$ANAT_DIR/$base.nii.gz" "$ANAT_DIR/T2/"
        mv -f "$json" "$ANAT_DIR/T2/"

        slice=$(jq -r '.SliceThickness // "NA"' "$ANAT_DIR/T2/$base.json")
        tr=$(jq -r '.RepetitionTime // "NA"' "$ANAT_DIR/T2/$base.json")
        te=$(jq -r '.EchoTime // "NA"' "$ANAT_DIR/T2/$base.json")
        etl=$(jq -r '.EchoTrainLength // "NA"' "$ANAT_DIR/T2/$base.json")
        fs=$(jq -r '.MagneticFieldStrength // "NA"' "$ANAT_DIR/T2/$base.json")
        man=$(jq -r '.Manufacturer // "NA"' "$ANAT_DIR/T2/$base.json")

        echo -e "${base}\t${series_desc}\t${intended_vox}\t${fsl_vox}\t${intended_dims}\t${fsl_dims}\t${slice}\t${tr}\t${te}\t${etl}\t${fs}\t${man}" \
          >> "$QA_DIR/t2_parameters.tsv"
      fi
    done

    echo "======================================"
    echo "Conversion and QA complete."
    echo "T1 images: $ANAT_DIR/T1"
    echo "T2 images: $ANAT_DIR/T2"
    echo "QA files:  $QA_DIR"
    ```

3.  **IMPORTANT:** Before saving, replace `SubjectName` in lines 11-12 with your actual subject folder name

4.  Save and exit the editor:

    -   Press `Ctrl + X`
    -   Press `Y` to confirm
    -   Press `Enter` to save

5.  Make the script executable:

    ``` bash
    chmod +x qa_conversion.sh
    ```

6.  Run the script:

    ``` bash
    ./qa_conversion.sh
    ```

**What this script does:** - Loads required software modules (dcm2niix, FSL, jq) - Converts DICOM files to NIfTI format (.nii.gz) - Separates T1 and T2 images into organized folders - Extracts imaging parameters and creates QA reports - Generates TSV files comparing intended vs. actual image parameters

**Expected outputs:** - `processed_data/anat/T1/` - T1-weighted images and metadata -

`processed_data/anat/T2/` - T2-weighted images and metadata -

`processed_data/qa/t1_parameters.tsv` - T1 quality metrics -

`processed_data/qa/t2_parameters.tsv` - T2 quality metrics

------------------------------------------------------------------------

### Step 9: Verify T1 Image Parameters

Check that the T1 images meet quality standards for volumetric analysis

**Actions:**

1.  Open the T1 QA report:

    ``` bash
    cat processed_data/qa/t1_parameters.tsv
    ```

    Or download the file to view in Excel/spreadsheet software

2.  Review the following parameters and confirm they are within acceptable ranges:

    **Critical Parameters to Check:**

    | Parameter | Typical Range | Notes |
    |-----------------------|-------------------------------|------------------|
    | **Voxel Size** | 1mm x 1mm x 1mm (isotropic preferred) | Check both Intended and Actual match |
    | **Dimensions** | 256 x 256 x 176 (typical) | Verify complete brain coverage |
    | **Slice Thickness** | 1.0 - 1.2 mm | Thinner is better for volumetrics |
    | **TR (Repetition Time)** | 1500 - 2500 ms | Protocol dependent |
    | **TE (Echo Time)** | 2 - 5 ms | Should be short for T1 |
    | **TI (Inversion Time)** | 900 - 1100 ms | Important for T1 contrast |
    | **Flip Angle** | 8 - 12 degrees | Typical for MPRAGE/SPGR |
    | **Field Strength** | 1.5T or 3T | Higher is generally better |

3.  **Compare Intended vs. Actual:**

    -   Verify that Intended and Actual voxel sizes match
    -   Verify that Intended and Actual dimensions match
    -   Large discrepancies may indicate reconstruction issues

4.  **Document any issues:**

    -   Parameters outside acceptable ranges
    -   Mismatches between intended and actual values
    -   Missing parameter values (showing as "NA")

**Red Flags:** - Slice thickness \> 2mm (too thick for accurate volumetrics) -

Non-isotropic voxels with large differences between dimensions -

Incomplete brain coverage (check dimensions) - Missing critical parameters (TI, TR, TE)

⚠ **If uncertain about any parameters or if red flags are present, confirm results with an expert (Kosha/Ruben) before proceeding.**

**Note:** Acceptable parameter ranges may vary based on scanner, protocol, and analysis requirements. Consult with your imaging physicist or PI if values are questionable.

------------------------------------------------------------------------

### Step 10: Run FreeSurfer Volumetric Extraction

Use FreeSurfer software to automatically segment brain structures and calculate volumes

**Actions:**

1.  Ensure you're in the subject folder:

    ``` bash
    cd /project/bbl_gur_medlegal/SubjectName
    ```

2.  Create the FreeSurfer processing script:

    ``` bash
    nano freesurfer_recon.sh
    ```

3.  Copy and paste the following script into the editor:

    ``` bash
    #!/usr/bin/env bash

    # ===============================
    # FreeSurfer volumetric extraction
    # ===============================

    # ------------------------------
    # FreeSurfer module and paths
    # ------------------------------
    module load freesurfer/6.0.0
    #module load freesurfer/7.1.1  # Alternative version
    export FREESURFER_HOME="/appl/freesurfer-6.0.0"
    #export FREESURFER_HOME="/appl/freesurfer-7.1.1" # Alternative version
    export SURFER_FRONTDOOR=1
    export SUBJECTS_DIR="/project/bbl_med/SubjectName"
    source $FREESURFER_HOME/SetUpFreeSurfer.sh

    # ------------------------------
    # Input NIfTI and output paths
    # ------------------------------
    T1_FILE="/project/bbl_gur_medlegal/SubjectName/processed_data/anat/T1/t1_mprage_tra_p2_iso_2001.nii.gz"
    OUT_DIR="/project/bbl_gur_medlegal/SubjectName/processed_data/fs_volumes"
    mkdir -p "$OUT_DIR"
    LOGS_DIR="/home/username/logs/fs"
    mkdir -p "$LOGS_DIR"

    # ------------------------------
    # Subject ID (basename without extension)
    # ------------------------------
    SUBJECT="subjectname"  # Replace with actual subject name extraction if needed

    echo "Processing subject: $SUBJECT"

    # ------------------------------
    # Run recon-all
    # ------------------------------
    $FREESURFER_HOME/bin/recon-all -i "$T1_FILE" -subjid "$SUBJECT" -sd "$SUBJECTS_DIR"
    $FREESURFER_HOME/bin/recon-all -all -s "$SUBJECT" -sd "$SUBJECTS_DIR" | tee "$LOGS_DIR/${SUBJECT}_recon-all.log"
    ```

4.  **IMPORTANT:** Before saving, update the following variables:

    -   Line 16: Replace `SubjectName` with your actual subject folder name
    -   Line 22: Replace `SubjectName` with your actual subject folder name (appears twice on this line)
    -   Line 23: Replace `SubjectName` with your actual subject folder name
    -   Line 22: Replace `t1_mprage_tra_p2_iso_2001.nii.gz` with your actual T1 NIfTI filename
    -   Line 26: Replace `username` with your actual BBL username
    -   Line 31: Replace `subjectname` with a short identifier for this subject

5.  Save and exit the editor:

    -   Press `Ctrl + X`
    -   Press `Y` to confirm
    -   Press `Enter` to save

6.  Make the script executable:

    ``` bash
    chmod +x freesurfer_recon.sh
    ```

7.  Run the script:

    ``` bash
    ./freesurfer_recon.sh
    ```

**What this script does:** - Loads FreeSurfer software (version 6.0.0) -

Sets up FreeSurfer environment variables -

Runs `recon-all` which performs: - Skull stripping -

Tissue segmentation (gray matter, white matter, CSF) -

Surface reconstruction - Cortical parcellation - Subcortical segmentation -

Volume calculations for all brain structures - Saves processing logs for troubleshooting

**Processing time:** This step typically takes 6-12 hours to complete. Consider running it as a batch job or in a screen/tmux session.

**Expected outputs:** - A new subject folder in `SUBJECTS_DIR` containing all FreeSurfer outputs -

Processing log in `/home/username/logs/fs/` -

Volumetric data in standard FreeSurfer directory structure

------------------------------------------------------------------------

### Step 11: Convert FreeSurfer Statistics to CSV

Extract volumetric measurements from FreeSurfer output files and convert them to CSV format for easy analysis

**Actions:**

1.  Ensure you're in the subject folder:

    ``` bash
    cd /project/bbl_gur_medlegal/SubjectName
    ```

2.  Create the statistics conversion script:

    ``` bash
    nano convert_stats_to_csv.sh
    ```

3.  Copy and paste the following script into the editor:

    ``` bash
    #!/usr/bin/env bash

    # ==========================================
    # Convert FreeSurfer stats to CSV (only)
    # ==========================================

    # ------------------------------
    # Load FreeSurfer
    # ------------------------------
    #module load freesurfer/6.0.0
    #export FREESURFER_HOME="/appl/freesurfer-6.0.0"
    #export SURFER_FRONTDOOR=1
    #source $FREESURFER_HOME/SetUpFreeSurfer.sh

    module load freesurfer/7.1.1
    export FREESURFER_HOME="/appl/freesurfer-7.1.1"
    source /appl/freesurfer-7.1.1/SetUpFreeSurfer.sh

    # ------------------------------
    # Hardcoded paths
    # ------------------------------
    SUBJECTS_DIR="/project/bbl_gur_medlegal/SubjectName"
    SUBJECT="subjectname"                     # existing FreeSurfer subject
    OUT_DIR="/project/bbl_gur_medlegal/SubjectName/processed_data/fs_stats_csv"

    mkdir -p "$OUT_DIR"

    echo "Extracting FreeSurfer stats for subject: $SUBJECT"

    # ------------------------------
    # Sanity check
    # ------------------------------
    if [[ ! -d "$SUBJECTS_DIR/$SUBJECT/stats" ]]; then
      echo "ERROR: stats directory not found:"
      echo "  $SUBJECTS_DIR/$SUBJECT/stats"
      exit 1
    fi

    # ------------------------------
    # aseg volumes → CSV
    # ------------------------------
    asegstats2table \
      --subjects "$SUBJECT" \
      --meas volume \
      --skip \
      --tablefile "$OUT_DIR/${SUBJECT}_aseg_volume.csv"

    # ------------------------------
    # cortical volumes → CSV
    # ------------------------------

    # Left hemisphere
    aparcstats2table \
      --subjects "$SUBJECT" \
      --hemi lh \
      --meas volume \
      --skip \
      --tablefile "$OUT_DIR/${SUBJECT}_lh_aparc_volume.csv"

    # Right hemisphere
    aparcstats2table \
      --subjects "$SUBJECT" \
      --hemi rh \
      --meas volume \
      --skip \
      --tablefile "$OUT_DIR/${SUBJECT}_rh_aparc_volume.csv"

    echo "========================================"
    echo "CSV generation complete"
    echo "Output directory: $OUT_DIR"
    echo "========================================"
    ```

4.  **IMPORTANT:** Before saving, update the following variables:

    -   Line 22: Replace `SubjectName` with your actual subject folder name
    -   Line 23: Replace `subjectname` with the subject ID used in Step 10
    -   Line 24: Replace `SubjectName` with your actual subject folder name

5.  Save and exit the editor:

    -   Press `Ctrl + X`
    -   Press `Y` to confirm
    -   Press `Enter` to save

6.  Make the script executable:

    ``` bash
    chmod +x convert_stats_to_csv.sh
    ```

7.  Run the script:

    ``` bash
    ./convert_stats_to_csv.sh
    ```

**What this script does:** - Loads FreeSurfer version 7.1.1 -

Verifies that FreeSurfer processing completed successfully -

Extracts subcortical volumes using `asegstats2table` -

Extracts cortical volumes for left hemisphere using `aparcstats2table` -

Extracts cortical volumes for right hemisphere using `aparcstats2table` -

Saves all measurements as CSV files for easy viewing in Excel or analysis software

**Expected outputs in `processed_data/fs_stats_csv/`:** - 

`{SUBJECT}_aseg_volume.csv` - Subcortical structure volumes (hippocampus, amygdala, thalamus, etc.) - 

`{SUBJECT}_lh_aparc_volume.csv` - Left hemisphere cortical region volumes -

`{SUBJECT}_rh_aparc_volume.csv` - Right hemisphere cortical region volumes

**Note:** This script uses FreeSurfer 7.1.1 instead of 6.0.0. If you need to match the version used in Step 10, uncomment lines 10-13 and comment out lines 15-17.

------------------------------------------------------------------------

### Step 12: Verify CSV Output Files

Check that the volumetric data was successfully extracted and review measurements for accuracy

**Actions:**

1.  Navigate to the CSV output directory:

    ``` bash
    cd /project/bbl_gur_medlegal/SubjectName/processed_data/fs_stats_csv
    ```

2.  List all generated files:

    ``` bash
    ls -lh
    ```

    -   You should see three CSV files

3.  Preview each CSV file:

    ``` bash
    head -n 5 subjectname_aseg_volume.csv
    head -n 5 subjectname_lh_aparc_volume.csv
    head -n 5 subjectname_rh_aparc_volume.csv
    ```

4.  **Download files for detailed review:**

    -   Use `scp` to download files to your local computer for viewing in Excel/spreadsheet software
    -   Or view directly using `cat` or `less` commands

5.  **Check for accuracy:**

    **Subcortical volumes (aseg file):**

    -   Should contain volumes for structures like:
        -   Left/Right Hippocampus
        -   Left/Right Amygdala
        -   Left/Right Thalamus
        -   Left/Right Caudate
        -   Left/Right Putamen
        -   Left/Right Pallidum
        -   Corpus Callosum segments
        -   Brain stem
        -   Ventricles
    -   Typical volumes should be in mm³ (e.g., hippocampus \~3000-4000 mm³)

    **Cortical volumes (aparc files):**

    -   Should contain volumes for cortical regions like:
        -   Frontal regions (superior frontal, middle frontal, etc.)
        -   Parietal regions (superior parietal, inferior parietal, etc.)
        -   Temporal regions (superior temporal, middle temporal, etc.)
        -   Occipital regions (lateral occipital, lingual, etc.)
    -   Each hemisphere file should have approximately 34 cortical regions

6.  **Red flags to check:**

    -   Missing or empty CSV files
    -   All volumes showing as zero or "NA"
    -   Extremely small volumes (\< 100 mm³ for major structures)
    -   Extremely large volumes that seem unrealistic
    -   Missing expected brain structures

⚠️ **If any issues are found, verify that FreeSurfer processing (Step 10) completed successfully before proceeding.**

------------------------------------------------------------------------

### Step 13: Download Volume CSVs to Desktop

Transfer the volumetric measurement files from the server to your local computer for analysis

**Actions:**

1.  Open a **NEW** terminal window on your local computer (not connected to the server)

    -   **Mac/Linux:** Open another "Terminal" window
    -   **Windows:** Open another "Command Prompt" or "PowerShell" window

2.  Navigate to your Desktop:

    ``` bash
    cd ~/Desktop
    ```

3.  Create a folder for the subject's data:

    ``` bash
    mkdir SubjectName_volumes
    cd SubjectName_volumes
    ```

    -   Replace `SubjectName` with your actual subject folder name

4.  Download all CSV files from the server:

    ``` bash
    scp your_username@bblsub2.pmacs.upenn.edu:/project/bbl_gur_medlegal/SubjectName/processed_data/fs_stats_csv/*.csv .
    ```

    -   Replace `your_username` with your BBL username
    -   Replace `SubjectName` with your actual subject folder name
    -   The `.` at the end means "download to current directory"

5.  Enter your password when prompted

6.  Verify files were downloaded:

    ``` bash
    ls -lh
    ```

    -   You should see all three CSV files:
        -   `subjectname_aseg_volume.csv`
        -   `subjectname_lh_aparc_volume.csv`
        -   `subjectname_rh_aparc_volume.csv`

7.  Open the files in Excel, Google Sheets, or your preferred spreadsheet software for analysis

**Next steps for analysis:** - The CSV files are now ready for statistical analysis -

Compare volumes to normative data or control groups -

Generate reports or visualizations as needed

------------------------------------------------------------------------

### Step 14: Analyze Volumetric Data in R

Compare the subject's brain volumes to normative data and generate a visualization

**Actions:**

1.  **Open RStudio** on your local computer

2.  **Install required packages** (if not already installed):

    ``` r
    install.packages(c("dplyr", "tidyverse", "eeptools", "readxl"))
    ```

3.  **Create a new R script** and copy the following code:

    ``` r
    library(dplyr)
    library(tidyverse)
    library(eeptools)
    library(readxl)

    # Assumes all files are in directory dir
    dir <- "/Users/username/Downloads/normdata/"   # norm data path will be provided
    FS6_Norm <- read_excel(paste0(dir,"FS6_Norm.xlsx"))
    MGIControls <- read_excel(paste0(dir,"MGIControls.xlsx"))
    oracle <- read_excel(paste0(dir,"datescan_oracle.xlsx"))

    # please change the file paths and names according to your project
    subjectname_aseg_volume <- read.delim("~/Desktop/projects/subjectname/fs_stats_csv/subjectname_aseg_volume.csv")
    subjectname_aparc_lh <- read.delim("~/Desktop/projects/subjectname/fs_stats_csv/subjectname_lh_aparc_volume.csv")
    subjectname_aparc_rh <- read.delim("~/Desktop/projects/subjectname/fs_stats_csv/subjectname_rh_aparc_volume.csv")

    # Merge Norm Data with MGIControls, FS6Norm, and oracle scan date
    Norm_Data_pre <- MGIControls %>% 
      inner_join(FS6_Norm) %>% 
      mutate(scanid = as.character(scanid))
    Norm_Data <- oracle %>% 
      inner_join(Norm_Data_pre)

    # Create age of scan variable 
    # Make R read variables as Dates
    Norm_Data$dob <- as.Date(Norm_Data$dob)
    Norm_Data$DOSCAN <- as.Date(Norm_Data$DOSCAN)

    # Create scanage variable
    Norm_Data$ScanAge <- age_calc(Norm_Data$dob, Norm_Data$DOSCAN, units = "years", precise = TRUE)

    # Remove duplicates when variables are present in multiple data sets
    ClientData_Merge <- bind_cols(subjectname_aparc_lh %>% select(-eTIV), 
                                   subjectname_aparc_rh %>% select(-BrainSegVolNotVent,-eTIV), 
                                   subjectname_aseg_volume %>% select(-BrainSegVolNotVent)) %>% 
      select(-`Measure.volume`,-rh.aparc.volume,-lh.aparc.volume)

    # Create variable for Age and Sex (1=male, 2=female)
    ClientData_Merge$sex <- 1   # manual addition
    ClientData_Merge$age <- 99  # manual addition

    # Create age groups from scan age variable
    Norm_Data <- Norm_Data %>% 
      mutate(agegroup = case_when(age < 99 & age > 30 ~ "over 30",
                                   TRUE ~ "Not over 30"))

    # Norm data has an extra X in front of the Ventricle columns -- remove it
    colnames(Norm_Data) <- str_replace_all(colnames(Norm_Data),
                                            pattern = "^X([[:digit:]]..\\.Ventricle)",
                                            replacement = "\\1")
    colnames(ClientData_Merge) <- str_replace_all(colnames(ClientData_Merge),
                                                   pattern = "^X([[:digit:]]..\\.Ventricle)",
                                                   replacement = "\\1")

    # Create vectors which put regions into lobes
    frontal <- c("lateralorbitofrontal","medialorbitofrontal","caudalmiddlefrontal","frontalpole","paracentral","parsopercularis","parsorbitalis","parstriangularis","precentral","rostralmiddlefrontal","superiorfrontal")
    rh_frontal <- paste0("rh_",frontal,"_volume")
    lh_frontal <- paste0("lh_",frontal,"_volume")

    temporal <- c("bankssts","entorhinal","fusiform","inferiortemporal","middletemporal","superiortemporal","temporalpole","transversetemporal")
    rh_temporal <- paste0("rh_",temporal,"_volume")
    lh_temporal <- paste0("lh_",temporal,"_volume")

    parietal <- c("inferiorparietal","postcentral","precuneus","superiorparietal","supramarginal")
    rh_parietal <- paste0("rh_",parietal,"_volume")
    lh_parietal <- paste0("lh_",parietal,"_volume")

    occipital <- c("cuneus","lateraloccipital","lingual","pericalcarine")
    rh_occipital <- paste0("rh_",occipital,"_volume")
    lh_occipital <- paste0("lh_",occipital,"_volume")

    cingulate <- c("caudalanteriorcingulate","isthmuscingulate","posteriorcingulate","rostralanteriorcingulate")
    rh_cingulate <- paste0("rh_",cingulate,"_volume")
    lh_cingulate <- paste0("lh_",cingulate,"_volume")

    limbic <- c("Amygdala","Hippocampus","insula","parahippocampal","Accumbens")
    right_limbic <- c("Right.Amygdala","Right.Hippocampus","rh_insula_volume","rh_parahippocampal_volume","Right.Accumbens.area")
    left_limbic <- c("Left.Amygdala","Left.Hippocampus","lh_insula_volume","lh_parahippocampal_volume","Left.Accumbens.area")

    right_bg <- c("Right.Thalamus.Proper","Right.Caudate","Right.Putamen","Right.Pallidum")
    left_bg <- c("Left.Thalamus.Proper","Left.Caudate","Left.Putamen","Left.Pallidum")

    cc <- c("CC_Posterior","CC_Mid_Posterior","CC_Central","CC_Mid_Anterior","CC_Anterior")

    # Calculate means across lobes
    ClientData_lobes <- ClientData_Merge %>% 
      rowwise() %>% 
      mutate(Frontal_right_mean = mean(c_across(cols = rh_frontal),na.rm = T)) %>% 
      mutate(Frontal_left_mean = mean(c_across(cols = lh_frontal),na.rm = T)) %>% 
      mutate(Temporal_right_mean = mean(c_across(cols = rh_temporal),na.rm = T)) %>% 
      mutate(Temporal_left_mean = mean(c_across(cols = lh_temporal),na.rm = T)) %>% 
      mutate(Parietal_right_mean = mean(c_across(cols = rh_parietal),na.rm = T)) %>% 
      mutate(Parietal_left_mean = mean(c_across(cols = lh_parietal),na.rm = T)) %>% 
      mutate(Occipital_right_mean = mean(c_across(cols = rh_occipital),na.rm = T)) %>% 
      mutate(Occipital_left_mean = mean(c_across(cols = lh_occipital),na.rm = T)) %>% 
      mutate(Cingulate_right_mean = mean(c_across(cols = rh_cingulate),na.rm = T)) %>% 
      mutate(Cingulate_left_mean = mean(c_across(cols = lh_cingulate),na.rm = T)) %>% 
      mutate(Limbic_right_mean = mean(c_across(cols = right_limbic),na.rm = T)) %>% 
      mutate(Limbic_left_mean = mean(c_across(cols = left_limbic),na.rm = T)) %>% 
      mutate(Basal_Ganglia_right_mean = mean(c_across(cols = right_bg),na.rm = T)) %>% 
      mutate(Basal_Ganglia_left_mean = mean(c_across(cols = left_bg),na.rm = T)) %>% 
      mutate(Corpus_Callosum_mean = mean(c_across(cols = cc),na.rm = T)) %>%
      ungroup()

    # Calculate average and sd for each sex/age group, for all regions (including lobes)
    Norm_Data_Final <- Norm_Data %>% 
      rowwise() %>% 
      mutate(Frontal_right_mean = mean(c_across(cols = rh_frontal),na.rm = T)) %>% 
      mutate(Frontal_left_mean = mean(c_across(cols = lh_frontal),na.rm = T)) %>% 
      mutate(Temporal_right_mean = mean(c_across(cols = rh_temporal),na.rm = T)) %>% 
      mutate(Temporal_left_mean = mean(c_across(cols = lh_temporal),na.rm = T)) %>% 
      mutate(Parietal_right_mean = mean(c_across(cols = rh_parietal),na.rm = T)) %>% 
      mutate(Parietal_left_mean = mean(c_across(cols = lh_parietal),na.rm = T)) %>% 
      mutate(Occipital_right_mean = mean(c_across(cols = rh_occipital),na.rm = T)) %>% 
      mutate(Occipital_left_mean = mean(c_across(cols = lh_occipital),na.rm = T)) %>% 
      mutate(Cingulate_right_mean = mean(c_across(cols = rh_cingulate),na.rm = T)) %>% 
      mutate(Cingulate_left_mean = mean(c_across(cols = lh_cingulate),na.rm = T)) %>% 
      mutate(Limbic_right_mean = mean(c_across(cols = right_limbic),na.rm = T)) %>% 
      mutate(Limbic_left_mean = mean(c_across(cols = left_limbic),na.rm = T)) %>% 
      mutate(Basal_Ganglia_right_mean = mean(c_across(cols = right_bg),na.rm = T)) %>% 
      mutate(Basal_Ganglia_left_mean = mean(c_across(cols = left_bg),na.rm = T)) %>% 
      mutate(Corpus_Callosum_mean = mean(c_across(cols = cc),na.rm = T)) %>%
      ungroup() %>% 
      relocate(ScanAge,.after = age) %>% 
      relocate(agegroup,.after = ScanAge) %>% 
      pivot_longer(cols = rh_bankssts_volume:last_col(),names_to = "Region",values_to = "Volume") %>% 
      group_by(sex,agegroup,Region) %>% 
      summarize(avg = mean(Volume,na.rm = T),sd = sd(Volume,na.rm = T),N = n()) 

    # Merge norm data with the client's data; calculate Z-scores for client data
    ClientData_final <- ClientData_lobes %>% 
    relocate(age) %>% 
    relocate(sex) %>% 
    mutate(agegroup = case_when(age < 99 & age > 30 ~ "over 30",TRUE ~ "Not over 30")) %>% # may need to change if you want to compare to a       different reference group
    relocate(agegroup,.after = age) %>% 
    pivot_longer(
    cols = lh_bankssts_volume:Corpus_Callosum_mean, 
    names_to = "Region", 
    values_to = "Volume"
    ) %>%
    left_join(Norm_Data_Final, by = c("sex","agegroup","Region")) %>%
    mutate(Volume_z = (Volume - avg)/sd) %>% 
    filter(!(Region %in% c("Left.WM.hypointensities","Right.WM.hypointensities","Left.non.WM.hypointensities","Right.non.WM.hypointensities","Right.vessel","Left.vessel","lhSurfaceHoles","rhSurfaceHoles","CortexVol","CerebralWhiteMatterVol"))) %>% # remove unwanted regions 
    mutate(Hemisphere = case_when(str_detect(Region,pattern = "^rh")|str_detect(Region,pattern = "^Right")|str_detect(Region,pattern = "_right_") ~ "Right",TRUE ~ "Left/Global")) %>% # add column for hemisphere
      mutate(Region = str_replace_all(Region,pattern = "^rh_|^lh_|^Right-|^Right.|^Left-|^Left.|^rh|^lh|_mean$|_right|_left",replacement = ""))  
      #Remove hemisphere information in region since we now have a separate column for hemisphere designation



    abbv_map <- data.frame(
    RoiOrder = c("CortexVol","CerebralWhiteMatterVol","EstimatedTotalIntraCranialVol",
               "Frontal","Temporal","Parietal","Occipital","Limbic","Basal_Ganglia",
               "Cingulate","Corpus_Callosum","frontalpole_volume","superiorfrontal_volume",
               "rostralmiddlefrontal_volume","caudalmiddlefrontal_volume",
               "lateralorbitofrontal_volume","medialorbitofrontal_volume",
               "paracentral_volume","parsopercularis_volume","parsorbitalis_volume",
               "parstriangularis_volume","precentral_volume","temporalpole_volume",
               "superiortemporal_volume","middletemporal_volume","inferiortemporal_volume",
               "bankssts_volume","entorhinal_volume","fusiform_volume",
               "transversetemporal_volume","superiorparietal_volume",
               "inferiorparietal_volume","precuneus_volume","supramarginal_volume",
               "postcentral_volume","cuneus_volume","lateraloccipital_volume",
               "lingual_volume","pericalcarine_volume","Amygdala","Hippocampus",
               "parahippocampal_volume","insula_volume","Accumbens.area","Caudate",
               "Thalamus.Proper","Putamen","Pallidum","caudalanteriorcingulate_volume",
               "rostralanteriorcingulate_volume","posteriorcingulate_volume",
               "isthmuscingulate_volume","CC_Anterior","CC_Mid_Anterior","CC_Central",
               "CC_Mid_Posterior","CC_Posterior","CSF","Lateral.Ventricle","Inf.Lat.Vent",
               "VentralDC","choroid.plexus","3rd.Ventricle","4th.Ventricle",
               "5th.Ventricle","WM.hypointensities","non.WM.hypointensities",
               "Optic.Chiasm","Cerebellum.White.Matter","Cerebellum.Cortex","Brain.Stem",
               "BrainSegVol","BrainSegVolNotVent","BrainSegVolNotVentSurf",
               "SubCortGrayVol","TotalGrayVol","SupraTentorialVol",
               "SupraTentorialVolNotVent","SupraTentorialVolNotVentVox","MaskVol",
               "BrainSegVol.to.eTIV","MaskVol.to.eTIV","SurfaceHoles"),
  
    abbs2 = c("Ctx","CbWm","TICv","FL","TL","PL","OL","LB","BG","CG","CC","FRP","SFG","RMF",
            "CmF","OrlFG","OrmFG","PrC","PrOp","PrOb","PrSt","PrG","TMP","STG","MTG","IT",
            "BKS","Ent","FuG","TTG","SPL","IP","Pcu","SMG","PoG","Cun","LO","LiG","PrCc",
            "AM","HP","PHG","INS","Acc","CD","TH","PT","Pd","ACgGc","ACgGr","PCgG","IsMC",
            "CC-1","CC-1m","CC-c","CC-2m","CC-2","CSF","Lt.Vt","I.Lt.Vt","VDC","ChPl","3V",
            "4V","5V","Wm.hyp","Nwm.hyp","OC","Crb-wm","Crb","BS","BSv","BSnv","Bsnv.s",
            "SCG","TtG","SpTt","SpTtnv","SpTtnvv","Msk","BSv.eTIV","Msk.eTIV","SH"),
  
      stringsAsFactors = FALSE
       )


    ClientData_final2 <- ClientData_final %>%
     left_join(abbv_map, by = c("Region" = "RoiOrder"))




     ClientData_final2_missing<-ClientData_final2 %>%
        filter(is.na(abbs2)) %>%
        distinct(Region)




     #abbv_map <- data.frame(Region = RoiOrder,Region_short = abbs2)

     # Use command "View(abbv_map)" to ensure that all regions have the correct abbreviations

     # Add abbreviated labels to data frame 
     ClientData_final2 <- ClientData_final %>% 
       left_join(abbv_map, by = c("Region" = "RoiOrder")) %>% 
       rename(Region_short = abbs2) %>%  # Rename the abbreviation column
       mutate(Region_short = factor(Region_short, levels = abbv_map$abbs2)) 


     # Create descriptive names for each abbreviation
       descriptions <- c(
       "Cortex Volume","Cerebral White Matter Volume","Estimated Total IntraCranial Volume",
       "Frontal Lobe","Temporal Lobe","Parietal Lobe","Occipital Lobe","Limbic Area",
       "Basal Ganglia","Cingulate","Corpus Callosum","Frontal Pole","Superiorfrontal",
       "Rostralmiddlefrontal","Caudalmiddlefrontal","Lateralorbitofrontal","Medialorbitofrontal",
       "Paracentral","Parsopercularis","Parsorbitalis","Parstriangularis","Precentral",
       "Temporal Pole","Superiortemporal","Middletemporal","Inferiortemporal","Bankssts",
       "Entorhinal","Fusiform","Transversetemporal","Superiorparietal","Inferiorparietal",
       "Precuneus","Supramarginal","Postcentral","Cuneus","Lateraloccipital","Lingual",
       "Pericalcarine","Amygdala","Hippocampus","Parahippocampal","Insula","Accumbens Area",
       "Caudate","Thalamus","Putamen","Pallidum","Caudalanteriorcingulate","Rostralanteriorcingulate",
       "Posteriorcingulate","Isthmuscingulate","Corpus Callosum Anterior","Corpus Callosum Mid Anterior",
       "Corpus Callosum Central","Corpus Callosum Mid Posterior","Corpus Callosum Posterior",
       "Cerebral Spinal Fluid","Lateral Ventricle","Inferior Lateral Ventricle","VentralDC",
       "Choroid Plexus","3rd Ventricle","4th Ventricle","5th Ventricle","White Matter Hypointensities",
       "Non White Matter Hypointensities","Optic-Chiasm","Cerebellum White Matter","Cerebellum Cortex",
       "Brain Stem","BrainSegVol","BrainSegVolNotVent","BrainSegVolNotVentSurf","SubCortGrayVol",
       "TotalGrayVol","SupraTentorialVol","SupraTentorialVolNotVent","SupraTentorialVolNotVentVox",
       "MaskVol","BrainSegVol.to.eTIV","MaskVol.to.eTIV","SurfaceHoles"
        )

     # Combine abbreviations and descriptions into one string
     caption_string <- paste(paste0(abbv_map$abbs2, " = ", descriptions), collapse = ", ")

     # View the caption
     cat(caption_string)

     caption_string <- paste(paste0(abbv_map$abbs2, " = ", descriptions), collapse = ", ")

     # Combine with your introductory text
     cap <- paste(
       "Results are expressed as Z-scores relative to a comparison group of healthy males ages 30 years or older.", 
      caption_string
     )








     cap_wrapped <- str_wrap(cap, width = 200)
     # Make plot
     ClientData_final2 %>% 
     ggplot(aes(x = Region_short,y = Volume_z,color = Hemisphere)) + geom_point() + geom_line(aes(group = Hemisphere)) +          labs(x="Region",y="ZScore",color = "Hemisphere") +
     geom_rect(aes(xmin=0, xmax=Inf, ymin=-1, ymax=1), color= "light grey", alpha=.002) +
     geom_vline(xintercept = 3.5, color = "dark blue") +
     geom_vline(xintercept = 11.5, color = "dark blue") +
     geom_vline(xintercept = 22.5, color = "dark blue") +
     geom_vline(xintercept = 30.5, color = "dark blue") +
     geom_vline(xintercept = 35.5, color = "dark blue") +
     geom_vline(xintercept = 39.5, color = "dark blue") +
     geom_vline(xintercept = 44.5, color = "dark blue") +
     geom_vline(xintercept = 48.5, color = "dark blue") +
     geom_vline(xintercept = 52.5, color = "dark blue") +
     geom_vline(xintercept = 57.5, color = "dark blue") +
     geom_vline(xintercept = 67.5, color = "dark blue") +
     geom_vline(xintercept = 71.5, color = "dark blue") +
     theme_minimal() +
     theme(axis.text.x = element_text(angle = 60, hjust = 1)) +
     labs(title = NULL, subtitle = "MRI Volumetric Values", caption = cap_wrapped) + 
     theme(plot.margin=unit(c(1,2,1.5,1.2),"cm"), plot.caption = element_text(hjust = 0)) +
     scale_y_continuous(breaks=seq(-3,8,1))


    # Save the plot
    ggsave("volumetric_analysis_plot.png", width = 14, height = 8, dpi = 300)
    ```

4.  **IMPORTANT - Update these variables before running:**

    -   Line 9: Update `dir` path to where normative data files are located
    -   Lines 13-15: Update file paths and subject names for your CSV files
    -   Line 32: Update `sex` (1=male, 2=female)
    -   Line 33: Update `age` with subject's actual age
    -   Line 37-38: Adjust age group criteria if needed

5.  **Run the script:**

    -   Select all code and click "Run" or press `Ctrl+Enter` (Windows) or `Cmd+Enter` (Mac)

6.  **Review the output:**

    -   A plot will be generated showing Z-scores for each brain region
    -   The grey band (-1 to +1) represents normal range
    -   Values outside this range indicate atrophy (negative) or enlargement (positive)
    -   The plot will be saved as "volumetric_analysis_plot.png" in your working directory

**What this script does:** - Loads normative data from reference databases -

Calculates lobar averages (frontal, temporal, parietal, etc.) -

Computes Z-scores comparing subject to age/sex-matched controls -

Generates a comprehensive visualization of all brain regions -

Saves the plot for inclusion in reports

**Report:** - Add the plot to a word document and pass it on to Ruben for analysis.

------------------------------------------------------------------------

### Procedure Complete!

------------------------------------------------------------------------

## Glossary

-   **fMRI:** Functional Magnetic Resonance Imaging - a technique that measures brain activity by detecting blood flow changes
-   **PET:** Positron Emission Tomography - an imaging technique that shows metabolic processes in the body
-   **Volumetric Analysis:** Measuring the volume/size of specific brain structures or regions
