Welcome to the GluCEST wiki!

7T TERRA GLUCEST DATA ANALYSIS STEPS

$GluCEST= /import/monstrum/SYRP/7T_Terra/GluCEST
Structural Processing Script: $GluCEST/Structura/UNI_MNI_AnatomicalParcellation.sh
CEST Processing Script: $GluCEST/CEST/GluCEST_postprocessing.sh
Data Processing Spreadsheet: $GluCEST/GluCEST_DataProcessing_QC_Spreadsheet.ods
CEST Output Measures: $GluCEST/CEST/GluCEST-*-.csv

1. Ask Andrew Crow for an updated “7T Scan Checklist” for cases with GluCEST data, and download from RedCap. Put updated scan list in $GluCEST with date 

2. Identify cases on the scan checklist that do not yet have dicoms in $GluCEST/Dicoms. The dicoms for these (unprocessed) cases should be in either /import/monstrum/SYRP/7T_Terra/subjects (GluCEST in Psychosis, URF, SYRP) or in /import/monstrum/sattertt/7T/subjects (satterttPiloting). Sort the dicoms for your new case (dicom_MFsort.sh). Create a directory for your new case in GluCEST/Dicoms, and copy relevant sorted dicom folders into the new directory, including 3D INV2 and UNI dicoms, all 2D mp2rage dicoms, and all CEST dicoms (prep_moco_*). (Note: These should eventually be zipped or potentially deleted to save space). Note: only cases with appropriate dicoms in this folder will be recognized and processed by the structural and CEST processing scripts

3. Navigate to $GluCEST/Structural and run UNI_MNI_AnatomicalParcellation.sh. The output of this script (masked UNI, fast segmentation, atlas registration) will be in $GluCEST/Structural/$case 

4. Copy CEST dicoms from monstrum onto David’s computer in order to analyze data with the Matlab GUI. To do this, log into Roalf Student and copy cest and 2d mprage dicoms from monstrum into 7TTERRA_CEST_DICOMS. [ scp –pr student1@youknowwho:/import/monstrum/SYRP/7T_Terra/GluCEST/Dicoms/$case/*prep_moco* 
/Users/Roalf_Student/Desktop/7TTERRA_CEST_DICOMS/$case && scp –pr student1@youknowwho:/import/monstrum/SYRP/7T_Terra/GluCEST/Dicoms/$case/*mp2rage_2D_* 
/Users/Roalf_Student/Desktop/7TTERRA_CEST_DICOMS/$case ]

5. Analyze data with the Matlab GUI (see attached instructions)

6. Copy the dicom folders and mat file created by the Matlab GUI back onto monstrum—put in GluCEST/Dicoms/$case. [ scp –pr /Users/Roalf_Student/Desktop/7TTERRA_CEST_DICOMS/$case/S099* student1@youknowwho:/import/monstrum/SYRP/7T_Terra/GluCEST/Dicoms/$case && scp –pr /Users/Roalf_Student/Desktop/7TTERRA_CEST_DICOMS/$case/*.mat student1@youknowwho:/import/monstrum/SYRP/7T_Terra/GluCEST/Dicoms/$case

7. Navigate to $GluCEST/CEST and run GluCEST_postprocessing.sh. The output of this script (final thresholded GluCEST map, anatomical atlases/fast in CEST space, SVS ROI in CEST space, stats, etc.) will be in $GluCEST/CEST/$case. Data for new subjects is automatically added to group csv files in $GluCEST/CEST (e.g. GluCEST-HarvardOxford-Cortical-Measures.csv, GluCEST-JHU-WM-Measures.csv, GluCEST-SVS-Measures.csv)

8. When structural and CEST processing is complete, quality check the following: 3D UNI scan, 3D Fast segmentation and anatomical parcellation, Matlab GUI output (B0, B1, and B0B1 corrected CEST), final thresholded GluCEST map, and anatomical registration to GluCEST space. For the CEST data, QA HTML files are generated to facilitate this process. Load relevant html files into firefox:
- GUI QC: $GluCEST/CEST/Quality_Control/QC_GUI/QC_GUI_CEST.html
- Final GluCEST QC: $GluCEST/CEST/Quality_Control/QC_Postprocessing/QC_GluCEST.html
- HO Atlas QC: $GluCEST/CEST/Quality_Control/QC_Postprocessing/QC_Atlases_Cortical.html
- JHU Atlas QC: $GluCEST/CEST/Quality_Control/QC_Postprocessing/QC_Atlases_WM.html

9. Record that the new case has been processed along with all QC notes in $GluCEST/GluCEST_DataProcessing_QC_Spreadsheet.ods
7T TERRA GLUCEST MATLAB GUI INSTRUCTIONS

-	Open Matlab on David’s computer as Roalf_Student. Add path with subfolders. (Set PathAdd with Subfolders: Roalf_Student/Desktop/GluCEST_Program)
-	Type cest2d_TERRA_SYRP [enter] into Matlab command line to open the cest2d_TERRA GUI

-	GUI Processing stream: 
•	0. Choose Datatype: SIEMENS, Filter maps? NOFILTER, Normalization: NEG
•	1. Click 1. ReadREFCESTMT. This step loads in raw b=0, cest, and structural dicoms. (Note: the software will not successfully read in any dicom directories that contain anything but dicoms, e.g. nifti or txt files).
♣	A window will pop up that reads: Choose ref dicom images directory for dicom headers. Navigate to your subject’s dicom directory (/Users/Roalf_Student/Desktop/7TTERRA_CEST_DICOMS/$case) and highlight (click on) S00$$_prep_moco_none_220V_fft5. Click Open.
•	This loads in b=0 dicoms 
•	Refimage and Biasscale images will appear for viewing. Click to close out of this box.
♣	A second window will pop up that reads: No of interleaved CEST data files. Click 1. 
♣	A third window will pop up that reads: Choose CEST files directory for set 1. Highlight (click on) S00$$_prep_moco_cest_220V_fft5. Click Open.
•	This loads in CEST dicoms
♣	A fourth window will pop up that reads: SEGDATATYPE. Click NSELIR.
♣	A fifth window will pop up that reads: Choose directory with MP2RAGE T1 image. Highlight S00$$_mp2rage_2D_0.8X0.8X5mm_10nex_nsIR_sag_250V_T1_Images. Click Open. 
•	This loads in sagittal 2D mp2rage dicoms, which are used for gray matter/white matter/CSF segmentation.
•	2. Click 2. ChooseProcessingROIs. (Keep nROIProc as 1). This step is performed to create a 2D brain mask. 
♣	A window will pop up that reads: Choose ROI selection mode. Click poly.
♣	Use the mouse to outline a brain mask. Be sure to include the entire brain (do not miss any brain voxels). Aim to draw a brain mask right at the brain-CSF boundary, however, when in doubt, be overinclusive as masks will be eroded during post-processing. When finished drawing the brain mask, double click inside of the mask. A window will pop up that says: REDO. Click Done.
•	3. ChooseResultsDisplayROIs. SKIP this step.
•	4. ReadB0GRE. SKIP this step.
•	5. Click 5. ReadB0WASSR. This step loads in WASSR (water suppressed) dicoms. 
♣	A window will pop up that reads: No of interleaved WASSR data sets. Click 1.
♣	A second window will pop up that reads: Choose WASSR dicom images directory for set 1. Highlight S00$$_prep_moco_wassr_220V_ftt5. Click Open.
•	6. Click 6. CalcB0. This step calculates the derived ppm value for each voxel and outputs a ppm map.
♣	An image window will pop up with a map of ppm values calculated from the b=0 data. The vast majority of the map should appear green (0 ppm shift). Voxels at the edge of the brain (brain/CSF border) may appear red or blue, indicating these are non-brain voxels; these voxels will not be included in final analysis. If there are large abnormalities in the b=0 map, make a note. This case may be excluded from analysis. 
♣	In the Matlab window, a line will appear that states “Please input abs (maxB0) threshold in ppm =”. Type 1.3 [enter]. A second line will appear that states “Thresholding done?”. Type 1 [enter].
♣	A newly scaled b-0 ppm map (scaled from -1.3 to 1.3) will be shown. Close out of this window. 
•	7. Click 7. ReadB1GRE. This steps loads in b=1 dicoms.
♣	A window will pop up that reads: Number of directories to read. Click 1. 
♣	A second window will pop up that reads: Chose Flipcrush dicom files dir. Highlight S00$$_prep_moco_b1map_220V_fft5. Click Open. 
•	8. Click 8. CalcB1. 
♣	If there are large abnormalities in the b=1 map, make a note. This case may be excluded from analysis.
•	9. Click Calcrawcest. This step calculates raw (uncorrected) CEST values.
•	10. Click Calc_b0correctedcest. 
♣	Note: This step takes approximately 10 seconds. Make sure it is complete before moving on.
•	11. Change “nsegs” to 3. Hit enter. Click 11. GrayWhiteCSF segment from MTRmap
♣	When this step is complete, click Display segmentation map and QC output segmentation. 
•	12. Change B1mode to CALIB. Make sure MetabTissueType= 7T-Terra_pmoco_210Hz0.8s_SYRP. Click 12. Calc_b0b1correctedcest. This step calculates the final CEST values (% contrast) based on B1 and gray matter/white matter/CSF segmentation.
♣	In the image window that pops up, change CMAP Max to ~12 to view CEST map with relevant scale. 

-	When you complete all above steps, hit SAVE ALL to MAT File, and choose location (/Users/Roalf_Student/Desktop/7TTERRA_CEST_DICOMS/$case/). Save AS: save mat file as $case-GluCEST_GUI.mat. This .mat file allows you to load in all data in the future.
-	The GUI processing stream will output three new directories in your subject’s dicom directory: S0991_WASSR_B0MAP2D, S0992_B1MAP2D, and S0994_B0B1CESTMAP2D. These include the indicated dicoms. These dicoms will be used as input for the GluCEST post-processing pipeline.
-	Close out of cest2d_TERRA window when finished. Re-open cest2d_TERRA_SYRP to analyze new subject.
