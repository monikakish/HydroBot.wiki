## **HydroBot - User Manual**

## **Software for interactive hydrogen/ deuterium-exchange mass spectrometry data analysis**<img width="124" height="156" alt="image" src="https://github.com/user-attachments/assets/90500333-d3ad-4d8f-97be-f6f0a6c701fd" />


**Authors: Monika Kish**
## 🔽 **Download HydroBot**
You can download the latest HydroBot executable here:  
👉 [HydroBot v1.0.0 (Windows .exe)] 
(https://github.com/monikakish/HydroBot/releases/tag/v1.0.0)
________________________________________
**1. Introduction**

HydroBot is an interactive desktop application for comprehensive HDX-MS data analysis and visualization. It provides:

* Uptake analysis at peptide level.
* Statistical validation of differences between protein states (Welch’s t-test, global thresholds).
* Visualization tools: uptake plots, Woods plots, volcano plots, error distributions, and heatmaps.
* Clustering (k-means, hierarchical) and peptide trajectory analysis.
* Direct export to PyMOL for structural mapping.

HydroBot streamlines HDX-MS workflows from raw .csv datasets to publication-ready figures and 3D structural insights.


________________________________________
**2. Installation**


HydroBot is distributed as a stand-alone application. No Python installation is required.
Simply download the latest version for your operating system from the HydroBot GitHub releases page.

**Windows**
1. Download the latest HydroBot.exe from the [GitHub releases page].
1. Place it in a folder of your choice or desktop.
1. Double-click HydroBot.exe to launch the program.

_⚠️ **Note:** On first launch, Windows Defender or macOS Gatekeeper may warn that the file is from an unknown developer. Select Run anyway to proceed._
 
<img width="940" height="244" alt="image" src="https://github.com/user-attachments/assets/e10da23b-8cfe-4ba0-a558-a075edf4bd70" />

________________________________________

**3. Input Data**

* Supported: CSV output files from DynamX or converted files from other HDX software.
* **State names:** state names must not contain spaces, special symbols etc. 

* If your data is not from DynamX, use the File Conversion tab to map required columns. Refer to the File conversion section of this document!

* Required fields typically include:
> * Peptide sequence
> * Start / end residues
> * Charge
> * Uptake values per time point (with replicates)
> * Protein state / cluster information
________________________________________

******4. Using HydroBot******


HydroBot has four main tabs:

**4.1 HDX and Difference Analysis**


* Import dataset.
* Generate uptake plots (normalized to max uptake = 100%).
* Perform Welch’s t-test with a global significance threshold.

**Visualization options:**
> * Bar plots - per peptide difference.
> * Woods plots - uptake differences across sequence coverage.
> * Heatmaps - per-residue differences.
> * Volcano plots - ΔD vs. significance.
> * Error distribution plots - replicate variability.

_👉 **Tip:** Use volcano plots with error distributions to evaluate both magnitude and confidence of changes._


**To generate Uptake plots:**

<img width="753" height="616" alt="image" src="https://github.com/user-attachments/assets/4c9f3cfa-6431-46b5-8959-b20c7531028f" />

 

* Upload your files → Add Cluster + State data, a FASTA file, and choose an output folder.
* Choose time units → Select from the dropdown.
* Pick your states → Click on the states you want to plot.
* Set colors → Assign a color to each selected state.
* View plots → Click a peptide to see its plot (max 3 at once). Hold Ctrl + click to select multiple peptides.
* Saved results → Plots are saved automatically in two subfolders inside your chosen output folder: Matplotlib and Plotly.



**To perform difference analysis:**

<img width="1029" height="494" alt="image" src="https://github.com/user-attachments/assets/2c284fb2-4112-4cb4-8e1c-e5390d1a476c" />

 
* Select alpha level → Choose your significance level.
* Pick states → Select at least two states. Order matters: the first clicked = State 1, the second clicked = State 2 → results are State 1 – State 2.
* Input GST → If you already have a value, enter it and press Global Significance Threshold.
* Or calculate GST → Let the app calculate GST for each state combination.
* Remove peptides → Example: 9-38; 111-114; 50-60.

_💡 **Tip:** First run the volcano plot, explore interactively, hover over peptides, and then remove sequences if needed._

* Choose analysis type → Select per peptide or per amino acid, then pick the corresponding Bar, Woods, or Heatmap plot.
⚠️ _Only one mode (per peptide OR per amino acid) should be selected at a time._

* View state combinations → Choose which state comparison you want to display by clicking on it.
* Drag the slider to view the differences per time point!
* Saved results → Plots are stored in your chosen output folder inside two subfolders: per peptide and per amino acid! Plots are also saved as plotly and matplotlib. Also a csv file with the difference data is saved!




**To export difference on a pdb structure:**
<img width="959" height="535" alt="image" src="https://github.com/user-attachments/assets/1aa7fffd-8092-4eea-b755-be2114431db1" />


* Select state combination → Pick one from the per amino acid list.
* Choose color palette → Usually blue–white–red.
* Import PDB file → Load your PDB.

_⚠️ Coloring is applied per amino acid across the whole structure. If your PDB has multiple chains, all chains will be colored._

* Export difference → Click Export Difference on PDB.
* Open in PyMOL → The export creates a .pml file. In PyMOL, type run, then drag & drop the file.
* View results → Differences are plotted per time point for the selected state combination, normalized to the maximum of the whole dataset.
* Saved results → The .pml file is saved in the Difference per amino acid folder inside your chosen output folder.


________________________________________
**4.2 Clustering Analysis**

* Compare three states at a time (subtract the other two from the reference).
* Supported clustering methods:
> * k-means (choose number of clusters, elbow/Silhouette analysis included).
> * Hierarchical clustering (Ward’s linkage, Euclidean distance, dendrogram view).


**To generate elbow and Silhouette plots:**
 
<img width="940" height="498" alt="image" src="https://github.com/user-attachments/assets/b38a5c59-767b-409b-aeaa-381e7d61167b" />


* Select states → Typically in this specific order: apo, eq, non-eq.
* x-axis: non-eq – apo
* y-axis: non-eq – eq
* Remove peptides → Select any peptides you want to exclude from the analysis.
* Choose analysis type → Pick per peptide or per amino acid.
* Perform analysis → Generate Elbow plot and Silhouette plot to determine the optimal number of clusters.


**To perform clustering analysis:**

<img width="1532" height="523" alt="image" src="https://github.com/user-attachments/assets/568e659b-f4ec-4b75-b908-6499c75cf5d6" />



* Input number of clusters → Enter how many clusters you want to generate.
* Select cluster colors → Pick a color for each cluster.

_⚠️ To change colors later, rerun the same data and use the cluster numbering to assign colors accordingly._

* Cluster data → Click Cluster Data to perform the clustering.
* View clusters → Choose per peptide or per amino acid to display the plots.
* Navigate time points → Use the slider to move through the different time points.
* Saved results → Plots are stored in your chosen output folder inside two subfolders: Clusters per peptide and per amino acid.


**To export clusters on pdb:**
 
<img width="1138" height="516" alt="image" src="https://github.com/user-attachments/assets/44869d13-d809-4252-b341-1e21877cc541" />



* Select state → Choose the state you want to export.
* Import PDB file → Load the PDB from your drive.
* Select time points → Pick the time points to export.
* Export clusters → Click Export. A separate .pml file will be created for each selected time point.
* Cluster colors → The colors you selected for clustering will be applied to the PDB structures.
* Saved results → The .pml files are saved in the Clusters per peptide or per amino acid folder inside your chosen output folder.

________________________________________


**4.3 Peptide Trajectory**


* Visualize temporal changes in peptide dynamics across labeling times.
* Tracks cluster membership over time.
* Overlay multiple peptide trajectories to detect:
> * Transient unfolding
> * Allosteric transitions
> * Switching cluster dynamics
 
<img width="940" height="488" alt="image" src="https://github.com/user-attachments/assets/bf7942ba-0374-4d1e-bf57-b76fcdbf3fed" />



* Input peptides → Enter peptide ranges separated by commas, e.g., 253-264, 38-52, 266-274.
* Load trajectory → Import the trajectory file to visualize.
* View interactively → Explore the selected peptides interactively in the viewer.


________________________________________


**4.4 File Conversion**

The File Conversion tab is designed to work with output from any HDX-MS processing software. To ensure compatibility, the input CSV file must have column names defined in the first row.

Within the tab, users are required to map each column of their dataset to the corresponding DynamX cluster CSV format by selecting the appropriate column from the dropdown menus. If certain columns (e.g., Max Uptake or MHP) are not present in the input file, HydroBot can automatically calculate these values from the sequence, which is also available for selection in the dropdown.

 
<img width="940" height="767" alt="image" src="https://github.com/user-attachments/assets/1e5b1fe6-4977-4f95-a111-5cd51bc1f647" />

***


________________________________________

5. Citation
If you use HydroBot in your work, please cite:
[placeholder]

