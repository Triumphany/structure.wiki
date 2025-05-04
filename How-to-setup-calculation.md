# How to Optimize molecule in Gaussview
## Table of content
[1. Structure in the gauss view](#1-Structure-in-the-gauss-view)

[2. Calculation setup](#2-Calculation-setup)

[2-1 Job type](#2-1-Job-type)

[2-2 Method](#2-2-Mthod)

[2-3 Title](#2-3-Title)

[2-4 Link0](#2-4-Link0)

[2-5 General](#2-5-General)

[2-6 Pop.](#2-6-Pop.)

[2-7 PCB](#2-7-PCB)

[2-8 Solvation](#2-8-Solvation)

[2-9 Additional Input Panel](#2-9-Additional-Input-Panel)

[2-10 Preview](#2-10-Preview)

[2-11 Submit](#2-11-Submit)

[3. Opening the Optimized structure](#3-Opening-the-Optimized-structure)


Write about the view points of the structure and the software

## 1. Structure in the gauss view
You can create the structure in the gaussian using the tools or you can import it. The supported file that you can import are.....
## 2. Calculation setup
Once the desired molecule is completed, you can use the Calculate=>Gaussian Calculation Setup menu path to open the Gaussian Calculation Setup dialog.

This dialog allows you to set up virtually all types of Gaussian calculations and to submit them from GaussView. The route section that GaussView is generating appears at the top of the dialog, and it is constantly updated as you make selections in the dialog’s various panels.

### 2-1 Job Type
The specified type of job appears in the top popup menu. The default is a single point energy calculation. The remaining fields in the panel represent common options for the selected job type.

### 2-2 Method
 This panel specifies the quantum mechanical method to be used in a calculation. The factory default method is a ground state, closed shell Hartree-Fock calculation using the 3-21G basis set, but you can modify this with the Gaussian Setup Preferences
|Method| Basis Set | 
---|---
### 2-3 Title
This panel holds a field used for the Gaussian title section (designed to contain a brief description of the job). Type your description into the text box.
### 2-4 Link0
This panel is used for entering Link 0 commands for the job.


|         | Operation |
---|---
| Memory Limit |        |
| Shared Processor |   |
| Chkpoint file |     |
| Oldchk file |       |
| Read-write file |    |
| Linda Worker|        |

### 2-5 General
 This panel allows you to select commonly used general calculation options.
### 2-6 Guess
This panel contains settings related to the initial guess. Consult the discussion of the Guesskeyword in the Gaussian User’s Reference for full details on these options.
### 2-7 NBO
This panel is used to select NBO analysis at the conclusion of the Gaussian job.
### 2-8 Solvation
This panel allows you to specify that the calculation is to be performed in solution rather than in the gas phase.
List of solvation models included in this package
* Default
* IEFPCM
* SMD
* I-PCM Model
* SCI-PCM Model
* CPCM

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

Other
### 2-9 PCB
This panel is used to specify options to the Gaussian PBC keyword.

### 2-10 Additional Input Panel
The final panel in the Gaussian Calculation Setup dialog is labeled Add. Inp. It may be used to enter any additional input section(s) required by the calculation you plan to run.
The Additional Keywords field below the panel area is used to enter any desired Gaussian keyword and/or option. Note that you must include the keyword for every option in this field even if it already appears in the route section as a result of panel item selection.


### 2-11 Preview
In the review window check the input file. This review file includes all the details of the numbers of atoms and their coordination. All the details of the calculation methods, basis sets, spins, etc. must be in shown in the preview.
### 2-12 Submit
The buttons at the bottom of the dialog have the following effects:
* Submit: Starts a Gaussian calculation using the current input file. You will be prompted to save the input file if you have not already done so.
* Quick Launch: Launches a Gaussian job without further ado (more information here).
* Cancel: Closes the dialog box and returns all selections to their default values.
* Edit: Allows direct access to the input file with an external text editor. The input file is not available for editing until it has been saved with GaussView.
* Retain: Closes the dialog box. Current selections are retained, but the input file is not created/updated, and no Gaussian job is submitted.
* Defaults: Returns all items to their default values. 



## 3. Opening the Optimized structure
Locate the output (.chk file) from the system that you have set in the link O. Click on File=> Open and then open the .chk file. 