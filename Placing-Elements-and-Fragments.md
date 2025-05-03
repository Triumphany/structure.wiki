Placing Elements and Fragments
The GaussView molecule building tools always operate on the active View window. In general, GaussView begins and remains in its insert/replace mode, unless one of the options described below explicitly calls for it to act in a different manner. Clicking in an open area of the View window adds the current atom or fragment to the window as a distinct fragment. Clicking on an existing atom adds the current item to the existing structure at the indicated point, usually replacing it (other options are discussed later).
The desired atom or fragment is chosen using one of the Element, Functional Groups, Rings and Biological Fragments buttons and then selecting one of the choices from the resulting palette. The current item always appears in the Current Fragment area of the GaussView control window and/or the Active Fragment area of the standalone Builder palette. Clicking on either the Active Fragment area on the standalone Builder palette or on the fragment name above the main window’s Current Fragment area opens the palette corresponding to the selected fragment type.
Note that the standalone Builder palette is opened with the View=>Builder menu item and can be made to always stay on top of all other open windows by checking the Builder Dialog Stays on Top checkbox in the Window Behavior Preferences (accessed with the File=>Preferences menu path).
The Element Fragments Palette
The Element Fragments palette allows you to select an element from the periodic table. The various possible coordination patterns for the selected element are shown at the bottom of the window below. The default element type is tetrahedral carbon.

The Element Fragments Palette
The available hybridization (connectivity) variations for the selected element appear along the bottom of the palette. In this case, the current atom type is pentavalent sulfur.
The R-Group Fragments Palette
The R-Group Fragments window allows you to select from a series of AM1-optimized functional group fragments. The default group is carbonyl (formaldehyde).

The R-Group Fragments Palette
Use this palette to select the desired functional group.
Note that several of the fragments use non-traditional bonding. These fragments include a five-member ring with an open bond perpendicular to the plane of the ring: a n5-cyclopentadienyl ligand for use in constructing organometallic systems.
The Rings Palette
The Ring Fragments window allows you to select from a series of AM1-optimized ring structures. The default ring is benzene.

The Ring Fragments Palette
Use this palette to select the desired ring system.
The Biological Fragments Palette
The Biological Fragments palette presents a set of AM1-preoptimized fragments useful to biological researchers: the amino acids and various DNA bases. The default biological fragment is Alanine Central Residue.

Selecting Biological Fragments
Use the various fields in this window to select amino acids and DNA bases.
The Type field allows you to select either Amino Acid or Nucleoside. When Amino Acid is selected, the left popup menu below the Type field can be used to select the desired amino acid, and the right popup menu in that line allows you to specify the structural form as Central Fragment, Amino-Terminal Fragment or Carboxyl-Terminal Fragment (the last two are the N-terminated and C-terminated forms, respectively).
When the Type field is set to Nucleoside, the left popup menu below the Type field can be used to select the desired DNA base (nucleic acid fragment), and the right popup menu in that line allows you to specify the structural form as Central Fragment, C3’-Terminal Fragment, C5’-Terminal Fragment or Free Nucleoside.
Making Palettes Sticky
The various palettes in GaussView can be used in a modal (dialog box behavior) or amodal (floating palette behavior) manner. The thumbtack icon in the upper left corner of the window shows whether the palette will close when another one is selected (or a non-building context is entered). The green pushed-in tack indicates that the palette is “tacked” to the desktop (i.e., “sticky”):  ; the red upward pointing tack similarly indicates modal operation:  .
Modifying Bonds and Angles
Read more about Modifying Bonds and Modifying Angles.
Undo and Redo
The Edit=>Undo and Edit=>Redo menu paths may be used to reverse or reinstate a previous molecule modification or other action. The Undo button and the Redo button may be used for the same purposes.
Viewing and Adjusting Structure Parameters
The Builder toolbar/window includes the following buttons for viewing and modifying the structural parameters of molecules: Bond, Angle, Dihedral, Inquire, Add Valence, Delete Atom, and Invert About Atom. In addition, other buttons and their corresponding menu items also affect molecular structure—including Clean, Rebond, and Symmetrize—and display.
Inquire Mode
The Inquire button allows you to request geometric information directly from the View window when you click on the atoms of interest. Note that the selected atoms do not need to be bonded. The structural information appears in the View window’s status bar, as in Figure 14. The number of atoms that you select affects the resulting display on the View window:
Hover over atom: atom type and number: .
1 atom: Atom type and number: .
2 atoms: Bond length (distance): .
3 atoms: Interatomic angle: .
4 atoms: The 4-3-2-1 dihedral angle: .

Inquire Mode Display
This display shows the value of the selected bond angle in the window’s lower left corner.
Adding and Deleting Valences
The Add Valence button attaches additional valences (shown as hydrogen atoms) to the center clicked with the mouse. The new valences will be placed as far as possible from the other atoms attached to the center.
Similarly, the Delete Atom button removes atoms and open valences. When used, the function will eliminate the selected atom and all single valences (hydrogens) attached to it. It may also be used to remove a dangling bond by clicking on the bond stick.

Deleting a Dangling Bond (Open Valence)
The Delete Atom button may be used to remove atoms and dangling bonds. An example of the latter is shown at the top of the molecule. Clicking on it will remove the open valence.
Invert About Atom (Mirror Invert)
The Invert About Atom button allows you to reverse the symmetry of a molecule with respect to a selected atom.

Inverting a Structure About an Atom
Clicking on the nitrogen atom with the Invert About Atom tool will result in the structure on the right.
Cleaning Structures
The Clean button and Edit=>Clean menu items both adjust the geometry of the molecule, based on a defined set of rules, to more closely match chemical intuition. The results are only approximations and are not intended to be perfect. Geometries may require adjustment for non-classical cases such as transition states.
The GaussView clean function may be customized via the Clean Controls Preferences panel.

Customizing the Clean Function
You can use this preference panel to modify and customize how the GaussView clean function operates.
The default clean settings attempt to achieve a balance that produces expected “normal” results. Altering the settings in Clean Controls Preferences can cause unexpected and undesirable results, so please read the following sections carefully before making any changes.
The following controls are available in the dialog. The fields in the Rel. Weights column are:
Bond: The targeted bond lengths are assigned based on the van der Waals radii of the two atoms forming the bond, with slight adjustment for bond type. They are not intended to be chemically accurate, but they should give reasonable input geometries for Gaussian.
NonBond: Repulsive term between all atoms that are not directly bonded. The purpose of this component is to keep atom centers apart so one atom is never masking another atom. However, it will not adjust biphenyl.
Hard Angle: Hard angles are calculated for atom centers that contain 2-4 bonds. They are weighted more heavily since the targeted angles are known. These terms are vital for maintaining atom center integrity.
Soft Angle: Soft angles are calculated for atom centers that contain 5 or more bonds. The targeted angles are not well known, but desired results can be achieved with practice. To produce a trigonal bipyramidal structure, adjust the axial bond angle to 180 degrees. Make sure the linear angle bias option is on. Most of the time, the clean procedure will produce the desired structure. Practice with coordinate patterns to get a feel for cleaning more complex coordinations.
1-Ctr Dihed: Calculated from the Newman projections down each bond and limited to atom centers with less than 5 bonds. This term helps maintain atom center integrity when the 2-center dihedrals are causing distortions.
2-Ctr Dihed: This is the only term that affects tertiary structure. The targeted dihedrals will be eclipsed or staggered based on the bond types. If each atom center contains multiple bonds, the targeted dihedral will be eclipsed.
The checkboxes at the bottom of the window have the following effects:
Double the weight for linear angles: This term assists cleaning with soft angles where the angles at an atom center are not well known.
Use one 2-center dihedral per bond: Normally, this option should remain unchecked. It is available to provide better performance on slower systems.
The fields in the Opt. Controls column are:
Tolerance: Lower values give more accurate structures, but can take significantly longer to clean. The range should be between 1.0E-5 and 1.0E-12.
View Updates: Controls how often the views of the molecule being cleaned are updated. A value of 1 gives a refresh with every clean cycle. A value of 10 gives a refresh every 10 clean cycles. A value of 0 disables view updates until clean is complete. Depending on your system, this parameter can have a significant effect on cleaning time.
Max Cycles: Maximum number of steps during a clean optimization. A good value is 150. Larger structures may require a larger value.
Max Time: Maximum time (seconds) allowed for a clean operation to complete.
It is important to remember that the various components of the clean force field are relative. Changing one weight will affect the behavior of the other weights. For example, an excessive non-bond weight will produce longer bonds. Similarly, an excessive hard angle weight could affect the 2-center dihedrals.
You can disable any set of terms by assigning a weight of 0.0. For example, disabling the 1-center dihedral term can result in faster cleaning, but the resulting tertiary structure may not be as nice. Do not disable the bond weight or hard angle terms. The former should be kept high relative to the other terms.
Clean Performance Tips
If the clean function is too slow on your system, try these settings:
NonBond: 0
1-Ctr Dihed: 0
Use one 2-center dihedral per bond: checked
View Updates: 0
Poor performance of the clean function can also be a symptom of a memory shortage on the system.
Rebonding Structures
The Rebond button and Edit=>Rebond menu path both initiate a rebonding process in which GaussView reidentifies bonded atoms, based on a distance algorithm. Note that Gaussian usually does not use the bond information on the screen for calculations. This information is presented primarily to make it convenient for you to visualize the chemistry of the molecule.
