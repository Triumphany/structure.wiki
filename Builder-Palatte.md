# Builder palette

## Table of Content

[Table for buttons have the following uses](#Table-for-buttons-have-the-following-uses)

[Element Fragment](#Element-Fragment)

[Ring Fragment](#Ring-Fragment)

[R-Group Fragment](#R-Group-Fragment)

[Biological Fragment](#Biological-Fragment)


The Builder palette includes the buttons for viewing and modifying the structural parameters of molecules. To open the builder palette click on **Builder** from the toolbar or **View=>Builder**

![](https://github.com/Triumphany/structure/blob/main/Picture1.png)

## Table for buttons have the following uses:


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

