Welcome to the **HydroBot wiki**!
**HydroBot **- User Manual 

**Software for interactive hydrogen/ deuterium-exchange mass spectrometry data analysis**

Authors: Monika Kish¹, Jonathan J. Phillips¹˒²
¹Living Systems Institute, Department of Biosciences, University of Exeter, UK
²Alan Turing Institute, London, UK


________________________________________
**1. Introduction**
HydroBot is an interactive desktop application for comprehensive HDX-MS data analysis and visualization. It provides:

•	Uptake analysis at peptide level.

•	Statistical validation of differences between protein states (Welch’s t-test, global thresholds).

•	Visualization tools: uptake plots, Woods plots, volcano plots, error distributions, and heatmaps.

•	Clustering (k-means, hierarchical) and peptide trajectory analysis.

•	Direct export to PyMOL for structural mapping.

**HydroBot **streamlines HDX-MS workflows from raw .csv datasets to publication-ready figures and 3D structural insights.

________________________________________
**2. Installation**

**HydroBot **is distributed as a stand-alone application. No Python installation is required.

Simply download the latest version for your operating system from the [HydroBot GitHub releases page].

**Windows**

1.	Download the latest HydroBot.exe from the [GitHub releases page].

2.	Place it in a folder of your choice.

3.	Double-click HydroBot.exe to launch the program.

⚠️ Note: On first launch, Windows Defender or macOS Gatekeeper may warn that the file is from an unknown developer. Select Run anyway to proceed.

________________________________________
**3. Input Data**

•	Supported: CSV output files from DynamX or converted files from other HDX software.

•	If your data is not from DynamX, use the File Conversion tab to map required columns.

•	Required fields typically include:

o	Peptide sequence

o	Start / end residues

o	Charge

o	Uptake values per time point (with replicates)

o	Protein state / cluster information

________________________________________
**4. Using HydroBot**

HydroBot has four main tabs:

**4.1 HDX and Difference Analysis**

•	Import dataset and select states for comparison.

•	Generate uptake plots (normalized to max uptake = 100%).

•	Perform Welch’s t-test with a global significance threshold.

•	Visualization options:

o	Bar plots - per peptide difference.

o	Woods plots - uptake differences across sequence coverage.

o	Heatmaps - per-residue differences.

o	Volcano plots - ΔD vs. significance.

o	Error distribution plots - replicate variability.

👉 Tip: Use volcano plots with error distributions to evaluate both magnitude and confidence of changes.

________________________________________
**4.2 Clustering Analysis**

•	Compare three states at a time (subtract the other two from the reference).

•	Supported clustering methods:

o	k-means (choose number of clusters, elbow/Silhouette analysis included).

o	Hierarchical clustering (Ward’s linkage, Euclidean distance, dendrogram view).

•	Results:

o	Clustered scatter plots (2D peptide uptake vectors).

o	Residue-level cluster heatmaps.

o	Export cluster assignments to PyMOL for 3D mapping.
________________________________________

**4.3 Peptide Trajectory**

•	Visualize temporal changes in peptide dynamics across labeling times.

•	Tracks cluster membership over time.

•	Overlay multiple peptide trajectories to detect:

o	Transient unfolding

o	Allosteric transitions

o	Switching cluster dynamics

________________________________________
**4.4 File Conversion**

•	Convert HDX-MS output files from non-DynamX formats.

•	Map input columns → HydroBot-compatible columns.

•	Save converted CSV for downstream analysis.

________________________________________
**5. Structural Mapping in PyMOL**

1.	Load a PDB file into HydroBot.

2.	Choose what to map.

3.	Select a color gradient.

4.	Export PyMOL .pml file for 3D visualization of uptake differences.

5.	Open PyMOL type run and drag the .pml file then press enter

________________________________________
**6. Example Workflow**

1.	Import a DynamX CSVs into HDX and Difference Analysis.

2.	Generate uptake plots to check replicate consistency.

3.	Run Global Significance threshold and Welch’s t-test → view volcano and error plots.

4.	Explore uptake differences with Woods plots, bars and heatmaps.

5.	Move to Clustering tab to group peptides with similar dynamics.

6.	Use Peptide Trajectory to track temporal behavior.

7.	Export results → PyMOL for 3D structural interpretation.

________________________________________
**7. Troubleshooting**

•	Mismatched PDB mapping? Ensure sequence numbering matches dataset.

•	Empty volcano/error plot? Confirm replicates exist for both compared states.

________________________________________
**8. Resources**

•	GitHub: [insert link]

•	Example datasets: /examples/ folder in repository.

•	Contact:  Dr. Monika Kish - mkish@exeter.ac.uk
________________________________________
**9. Citation**

If you use HydroBot in your work, please cite:

Monika Kish & Jonathan J. Phillips, HydroBot: Interactive HDX-MS Data Analysis Software, University of Exeter & Alan Turing Institute (2025).

