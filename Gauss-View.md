# 1. Get started with GaussView 7.0.17: Advances' Guide.
 
GaussView 7.0.17 is graphical user interface GUI1 designed to work with Gaussian —one of the most widely used software packages for computational chemistry. GaussView 7.0.17 simplifies the process of building molecular structures, setting up Gaussian input files, visualizing results, and analyzing molecular properties.

## 1.1 System requirement

Before installing GaussView 7.0.17, ensure your system meets the following:
* Operating System: Widows, Linux, or Mac Operating System
* RAM: 4 GB minimum (8 GB+ recommended for larger systems)
* Processor: Multicore CPU (recommended for Gaussian calculations)
* Software: Requires installation of Gaussian (e.g., Gaussian 16).

## 1.2 User Interface

When you open GaussView 7.0.17, you’ll sed the following components:
* Main Window: For building and viewing molecules in 2D/3D
* Toolbar: Icon for building atoms, bonds, rings, etc.
* Builder Panel: For selecting elements, and bond types
* Gaussian Setup Window: Where you specify calculation type, method, basis set, etc.
* Display Settings: Adjust the visualization (ball and stick, surfaces)

# 2. Builder palette

The Builder palette includes the buttons for viewing and modifying the structural parameters of molecules. It is illustrated below:

How to access the builder palette
The builder palette is automatically display as a dialogue box when you open . If not follow the steps to open:

Open the  application on your system.
Click on the New Molecule icon to start building from scratch. Or open an existing molecular structure from file> OPEN
Look for the Builder Toolbar, typically on the left side of the main  window.
The Fragment Library window will pop up.
Choose the fragment you want to select.

Table for buttons have the following uses:


|Tool|Function|
---|---
|Element Fragment|Open the Element Fragments palette.|
|Ring Fragment|Access a palette of ring structures.|
|R-Group Fragment| Summon a palette of functional group fragments.|
|Biological Fragment| Summon a palette of amino acid and nucleoside fragments.|
|Custom Fragment| Access a custom fragment library.|
|New Molecule Group| Create a new molecule (per submenu selection).|
|Rebond| Reassigns bonds using a distance-based algorithm for visualization;not used in Gaussian’s actual calculations.|
|Current Fragment| Submenu displays a list of fragments of the checked type.|
|Place Fragment at Centroid of Selected Atoms| Places an atom at the centroid position of the currently selected atoms.|
|Modify Bond| Access the Bond SmartSlide dialog after two atoms are selected.|
|Modify Angle| Access Angle SmartSlide dialog after three atoms are selected.|
|Modify Dihedral| Access Dihedral SmartSlide dialog after four atoms are selected.|
|Inquire| Examine structural data for the current molecule.|
|Add Valence| Add an additional hydrogen to the selected atom.|
|Delete Atom| Eliminate atoms and/or open valences (dangling half bonds).|
|Invert Atom| Invert molecular structure about a selected atom.|
|Select Atoms by Clicking| Select atoms by clicking on them.|
|Select Atoms by Rubberband| Select atoms by clicking and dragging a marquee enclosing them.|
|Select Atoms by Brush| Select atoms by clicking and dragging a marquee enclosing them.|
|Deselect All Atoms| Deselect all currently selected atoms.|
|Select All Atoms| Select all atoms.|
|Symmetrize| Apply point group symmetry to the current model.| 

## Element Fragment
To open the element fragment palette **View=>Builder=>Element Fragment**.
The Element Fragments palette allows you to select an element from the periodic table. 
* The various possible coordination patterns for the selected element are shown at the bottom of the window (see below). 
* The default element type is tetrahedral carbon.

_Note:_
_1. The available [hybridization](https://en.wikipedia.org/wiki/Orbital_hybridisation) (connectivity) variations for the selected element appear along the bottom of the palette._
_2. The question mark button, when clicked, provides information about the next field you click._


## Ring Fragment

Access a palette of ring structures.
The Ring Fragments window allows you to select from a series of optimized ring structures.

[Aromatic Rings](https://en.wikipedia.org/wiki/Aromatic_compound) | [Aliphatic Rings](https://en.wikipedia.org/wiki/Aliphatic_compound) | [Heterocycles](https://en.wikipedia.org/wiki/Heterocyclic_compound) | [Polycyclic Systems](https://en.wikipedia.org/wiki/Polycyclic_compound)
-- | -- | -- | --
Benzene | Cyclopropane | Pyridine | Naphthalene
Toluene | Cyclobutane | Pyrimidine | Anthracene
Naphthalene | Cyclopentane | Pyrazine | Phenanthrene
Anthracene | Cyclohexane (chair) | Triazine | Triphenylene
Phenanthrene | Cyclooctane | Oxirane (epoxide) | Coronene
Triphenylene | Cyclononane | Oxetane | cis-Decalin
Coronene | Adamantane | Thiophene | trans-Decalin
Pyridine | Cubane | Tetrahydrofuran (THF) | Indole
Pyrimidine | Bicyclo[2.2.1]heptane | Cyclopentene | Tetralin
Pyrazine | Norbornene |   | C₆₀ Fullerene
Triazine |   |   | Fused polyaromatics


## R-Group Fragment 
Summon a palette of functional group fragments. **View=>Builder=>R-Group Fragment**.
The R-Group Fragments window allows you to select from a series of AM1-optimized functional group fragments. 
* The default group is carbonyl ([Formaldehyde](https://en.wikipedia.org/wiki/Formaldehyde)). 
* Use this palette to select the desired functional group.
_Note:_
_Several of the fragments use non-traditional bonding. These fragments include a five-member ring with an open bond perpendicular to the plane of the ring: an n5-cyclopentadienyl ligand for use in constructing organometallic systems (circled above)._


## Biological Fragment 
Summon a palette of [amino acid](https://en.wikipedia.org/wiki/Amino_acid) and nucleoside fragments.**View=>Builder=>Bio Fragment**
The Biological Fragments palette presents a set of AM1-preoptimized fragments useful to biological researchers: the [amino acid](https://en.wikipedia.org/wiki/Amino_acid) and various [DNA bases](https://en.wikipedia.org/wiki/Nucleotide_base). 
* The default biological fragment is [Alanine](https://en.wikipedia.org/wiki/Alanine) Central Residue.
* Use the various fields in this window to select [amino acid](https://en.wikipedia.org/wiki/Amino_acid) and [DNA bases](https://en.wikipedia.org/wiki/Nucleotide_base).
The Type field allows you to select either [amino acid](https://en.wikipedia.org/wiki/Amino_acid) or Nucleoside. 
* For [amino acid](https://en.wikipedia.org/wiki/Amino_acid), 
     1. Left popup menu below the Type field can be used to select the desired [amino acid](https://en.wikipedia.org/wiki/Amino_acid), 
     2. Right popup menu in that line allows you to specify the structural form as **Central Fragment**, **Amino-Terminal** Fragment, or **Carboxyl-Terminal** Fragment (the last two are the N-terminated and C-terminated forms, respectively).
* For Nucleoside, 
     1. Left popup menu below the Type field can be used to select the desired [DNA bases](https://en.wikipedia.org/wiki/Nucleotide_base) (nucleic acid fragment), 
     2. Right popup menu in that line allows you to specify the structural form as Central Fragment, C3’-Terminal Fragment, C5’-Terminal Fragment, or Free Nucleoside. 


## 2. Calculation setup

* Once the desired molecule is completed, you can use the **Calculate=>Gaussian Calculation Setup** menu path to open the Gaussian Calculation Setup dialog.

* This dialog allows you to set up virtually all types of Gaussian calculations and to submit them from GaussView. 

* The route section that GaussView is generating appears at the top of the dialog, and it is constantly updated as you make selections in the dialog’s various panels.

### 2-1 Job Type

* The specified type of job appears in the top popup menu. 

* The default is a single point energy calculation. The remaining fields in the panel represent common options for the selected job type.

### 2-2 Method

* This panel specifies the quantum mechanical method to be used in a calculation. 

* The factory default method is a ground state, closed shell **Hartree-Fock** calculation using the **3-21G basis set**, but you can modify this with the Gaussian Setup Preferences

The fields in the Method line specify the following items: 

* Whether the calculation is for a ground state (the default) or an excited state. 

* If the latter, then the desired excited state method should be selected. 

* If the method field is set to **DFT**, and the fourth field selects the **B3LYP functional**. 

* The wavefunction type (closed shell vs. open shell). The default is an unspecified type.

|Function | Description | 
---|---
|Method|Quantum mechanical method to be used in a calculation|
|Basis Set|Selection of the basis set to be used in the calculation|
|Spin|The Restricted, Unrestricted, and Restricted-Open selections prepend R, U, and RO to the method keyword (respectively).|
|(*,**)|Add functions of angular momentum type 1 greater than occupied in bonding atoms. |
|Charge|The Charge fields specify the molecule’s charge.|
|Spin|The Spin fields specify the molecule’s spin multiplicity.|
 

_Note:_

_1. Select the Custom item at the bottom of the basis set menu to select a basis set other than those that can be constructed via the controls in this area._

_2. You may enter any basis set keyword in the name field._


### 2-3 Title
This panel holds a field used for the Gaussian title section (designed to contain a brief description of the job). 

* Type your description into the text box.

### 2-4 Link0
This panel is used for entering Link 0 commands for the job.


|      **Information**   | **Description** |
---|---
| Memory Limit |Use default memory (MW) by omitting %Mem, or set explicitly|
| Shared Processor |Do not include **%NProcShared** in the input file. Use the value specified in the text field that appears with the option. |
| Chkpoint file |Include **%Chk** with a name derived from the input filename. Use the name specified in the input field. Use the ...button to navigate to a file.|
| Oldchk file |Do not include **%OldChk** in the input file. Include **%OldChk** with a name derived from the input filename. Use the name specified in the input field.|
| Read-write file |Do not include **%RW** in the input file. Include **%RW** with a name derived from the input filename. Use the name specified in the input field.|
| Linda Worker|Do not include **%LindaWorkers** in the input file.Use the value specified in the text field.|

_Note:_

_1. If you remove the specification for the name and location of the checkpoint file, you will not be able to visualize output automatically from this job._

_2. The Full Path checkboxes control whether an absolute path (checked) or relative path (unchecked) is placed into the **%Chk** or **%OldChk** Link 0 command._ 

_3. However, the full path will not appear in the Edit subpanel even when the box is checked. The ... buttons allow you to select a specific file by navigating it._

### 2-5 General
 This panel allows you to select commonly used general calculation options.
### 2-6 Guess
This panel contains settings related to the initial guess. 

* Consult the discussion of the Guesskeyword in the Gaussian User’s Reference for full details on these options.

### 2-7 NBO
This panel is used to select NBO analysis at the conclusion of the Gaussian job.
### 2-8 Solvation
This panel allows you to specify that the calculation is to be performed in solution rather than in the gas phase.
List of solvation models included in this package
* **Default**
* **IEFPCM**
* **SMD**
* **I-PCM Model**
* **SCI-PCM Model**
* **CPCM**

Choose the solvents from the list
* Water
* DMSO (Dimethyl sulfoxide)
* Nitro-methane
* Acetonitrile
* Methanol
* Ethanol
* Acetone
* Dichloro-methane (DCM)
* Dichloro-ethane
* THF (Tetrahydrofuran)
* Aniline
* Chlorobenzene
* Chloroform
* Diethyl ether
* Toluene
* Benzene
* CCl4 (Carbon tetrachloride)
* Cyclohexane
* Heptane


### 2-9 PCB
This panel is used to specify options to the Gaussian PBC keyword.

### 2-10 Additional Input Panel
The final panel in the Gaussian Calculation Setup dialog is labeled Add. Inp. 

* It may be used to enter any additional input section(s) required by the calculation you plan to run.

* The Additional Keywords field below the panel area is used to enter any desired Gaussian keyword and/or option. 

_Note_

_1. You must include the keyword for every option in this field even if it already appears in the route section as a result of panel item selection._


### 2-11 Preview
In the review window check the input file. 

* This review file includes all the details of the numbers of atoms and their coordination. 

* All the details of the calculation methods, basis sets, spins, etc. must be shown in the preview.

### 2-12 Submit
The buttons at the bottom of the dialog have the following effects:
* **Submit**: Starts a Gaussian calculation using the current input file. You will be prompted to save the input file if you have not already done so.
* **Quick Launch**: Launches a Gaussian job without further ado (more information here).
* **Cancel**: Closes the dialog box and returns all selections to their default values.
* **Edit**: Allows direct access to the input file with an external text editor. The input file is not available for editing until it has been saved with Gauss View.
* **Retain**: Closes the dialog box. Current selections are retained, but the input file is not created/updated, and no Gaussian job is submitted.
* **Defaults**: Returns all items to their default values. 



## 3. Opening the Optimized structure
Locate the output **(.chk file)** from the system that you have set in the link O. Click on **File=> Open**, then select the **.chk file** and open the file. 

