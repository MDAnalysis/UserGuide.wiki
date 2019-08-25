# FAQ

These notes are gathered from every post in [mdnalysis-discussion](https://groups.google.com/forum/#!forum/mdnalysis-discussion) from October 1st 2018 to August 21st 2019 (UTC). Release 0.19.0 came out on October 10th, 2018.

Out of 133 posts, these were the broad topics:
- [Analysis (42)](#Analysis)
- [Universe I/O (18)](#Universe)
- Irrelevant, i.e. not about MDAnalysis (14)
- Google Summer of Code (11)
- Topology (9)
- AtomGroup (9)
- Selection (9)
- Package stuff (5)
- Installation (4)
- Trajectory (3)
- PMDA/large data (2)
- Questions due to updates (2)
- Development (2)
- Getting started (1)
- Units (1)
- Universe dimensions (1)

## Analysis
Understandably, questions about analysis were the largest proportion. These loosely fell into several subcategories:
- Analysis (running) (13)
- Custom analysis (general) (11)
- Analysis (method) (7)
- Analysis (general) (5)
- Custom analysis (method) (7)
- Analysis (output) (2)

| Category | # | Notes | Solution | Links &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; |
| -------- | - | ----- | -------- | ------------------------------------------------------ |
|Analysis (running)| 13 | These questions revolved details of how to actually use analyses that exist. It includes questions where certain topology attributes are required for the analysis that are not always in every file format. | Indexed list of modular notebooks | <ul><li>[Regarding MSD](https://groups.google.com/forum/#!topic/mdnalysis-discussion/fjpA1JTYX88)</li><li>[RMSD without alignment step](https://groups.google.com/forum/#!topic/mdnalysis-discussion/F38Abs8sSvw)</li><li>[Calculating electron density profiles of a lipid bilayer using linear density](https://groups.google.com/forum/#!topic/mdnalysis-discussion/JdSOIjVsX8I)</li><li>[Encore clustering & RMSD matrix](https://groups.google.com/forum/#!topic/mdnalysis-discussion/Ywn--bmpQ1s)</li><li>[Replicate minimized RMSD using alignment](https://groups.google.com/forum/#!topic/mdnalysis-discussion/x551rob4qh4)</li><li>[Error with PMDA](https://groups.google.com/forum/#!topic/mdnalysis-discussion/-FObGN5kVPs)</li><li>[Very high values of RMSF analysis](https://groups.google.com/forum/#!topic/mdnalysis-discussion/fv60Ar3660c)</li><li>[Help with hydrogen bond analysis](https://groups.google.com/forum/#!topic/mdnalysis-discussion/-gwmJANsSXM)</li><li>[Unable to get the donors and hydrogen's in Hydrogen bond auto-correlation function](https://groups.google.com/forum/#!topic/mdnalysis-discussion/31Okx7FB-8E)</li><li>[defining contacts (not based on cutoff)](https://groups.google.com/forum/#!topic/mdnalysis-discussion/_bQHmyq1xiI)</li><li>[Resolving the matching of Donor and Hydrogen goup in Hydrogen bond auto-correlation function](https://groups.google.com/forum/#!topic/mdnalysis-discussion/G9P5SCPGoPE)</li><li>[Hydrogen Bond Lifetimes issue?](https://groups.google.com/forum/#!topic/mdnalysis-discussion/LcsF4U5R_Zg)</li><li>[LinearDensity with an updating selection](https://groups.google.com/forum/#!topic/mdnalysis-discussion/hTcPz8jaE_A)</li></ul> |
| Custom analysis (general) | 11 | Most of these questions were asking whether certain analysis methods existed, or how to implement them. | Above indexed list, also tutorial for custom analyses | <ul><li>[Calculation of tetrahedral order parameter](https://groups.google.com/forum/#!topic/mdnalysis-discussion/zX4RmNaL_M8)</li><li>[nan](https://groups.google.com/forum/#!topic/mdnalysis-discussion/27VqDW2Rg58)</li><li>[Cylindrical Average, cylindrical RDF](https://groups.google.com/forum/#!topic/mdnalysis-discussion/r_2212i-NF0)</li><li>[How to calculate the volume of part of a pocket?](https://groups.google.com/forum/#!topic/mdnalysis-discussion/PnOELgosbNI)</li><li>[Density profile in cylinder coordinate](https://groups.google.com/forum/#!topic/mdnalysis-discussion/yHeddBIuDFQ)</li><li>[[mdanalysis-discussion] Contact Angle](https://groups.google.com/forum/#!topic/mdnalysis-discussion/gFMbAlu_yGA)</li><li>[Angle of Rotation](https://groups.google.com/forum/#!topic/mdnalysis-discussion/zCoSWgRjl2M)</li><li>[Fwd: MDAnalysis](https://groups.google.com/forum/#!topic/mdnalysis-discussion/8zFsTIq-ccE)</li><li>[detecting surface residues](https://groups.google.com/forum/#!topic/mdnalysis-discussion/JWqbDcqw2V8)</li><li>[script distance atom -slab](https://groups.google.com/forum/#!topic/mdnalysis-discussion/4HFr7sAnzQw)</li><li>[problem the PBC box](https://groups.google.com/forum/#!topic/mdnalysis-discussion/D4AonGvDhvA)</li></ul> |
| Analysis (method) | 7 | These questions were based off not understanding what is happening under the hood of an analysis | User guide pages with description of method as well as how to use it | <ul><li>[Issue with atom selection](https://groups.google.com/forum/#!topic/mdnalysis-discussion/JeI6VIPMBbw)</li><li>[radial distribution function, average over trajectory?](https://groups.google.com/forum/#!topic/mdnalysis-discussion/6mdM2iPyR6g)</li><li>[Calculating distance moved per frame for specific molecules and saving the dataframe](https://groups.google.com/forum/#!topic/mdnalysis-discussion/3AAfyhukFIk)</li><li>[calculate volume of given group of atoms](https://groups.google.com/forum/#!topic/mdnalysis-discussion/v5vLvle8KRo)</li><li>[Helix Analysis interpretation](https://groups.google.com/forum/#!topic/mdnalysis-discussion/7YORirpHnIY)</li><li>[MeanSquareDisplacement calculate diffusion of a single particle.](https://groups.google.com/forum/#!topic/mdnalysis-discussion/doWtjAK0nUk)</li><li>[RMSD difference between VMD and MDAnalysis](https://groups.google.com/forum/#!topic/mdnalysis-discussion/-tb1H6MLrHk)</li></ul> |
| Analysis (general) | 5 | These questions asked how to do analysis that does exist. | Digestible, understandable notebooks | <ul><li>[choosing the correct routines/analysis modules for diffusion coefficient.](https://groups.google.com/forum/#!topic/mdnalysis-discussion/s-fpVYJvNBA)</li><li>[Regarding number of hydrogen bond](https://groups.google.com/forum/#!topic/mdnalysis-discussion/cmb37xMNaL4)</li><li>[Transform residues in PC1, PC2, and so on...](https://groups.google.com/forum/#!topic/mdnalysis-discussion/FqJnwQ3WWF4)</li><li>[problem center of mass and distance for center of carbon nanotube](https://groups.google.com/forum/#!topic/mdnalysis-discussion/pDwOL7kaVv8)</li><li>[How to calculate minimum distance between two residues over a trajectory?](https://groups.google.com/forum/#!topic/mdnalysis-discussion/lhFYMJBFHhI)</li></ul> |
| Custom analysis (method) | 7 | These were methodology questions in implementing custom functions. | User page explaining base analysis class. Some questions were more about understanding Python/MD, which can't be helped. | <ul><li>[(Bond) Vectors with pbc](https://groups.google.com/forum/#!topic/mdnalysis-discussion/M1W-Z-JESJs)</li><li>[Possibility of getting an h-bond density](https://groups.google.com/forum/#!topic/mdnalysis-discussion/EaQ0giKIb2Y)</li><li>[Ramachandran plot with dynamic selection group (updating)](https://groups.google.com/forum/#!topic/mdnalysis-discussion/fwamb-AllJc)</li><li>[Calculation of RDF from a NAMD DCD file](https://groups.google.com/forum/#!topic/mdnalysis-discussion/CgMT-3JuiRk)</li></ul> |
|  Analysis (output) | 2 | Confusion about what output the analysis actually produces. | Notebooks | <ul><li>[Questions on the output (local_bend.xvg) of HELANAL calculations](https://groups.google.com/forum/#!topic/mdnalysis-discussion/n29JxlkmPFo)</li><li>[How to calculate the centre of mass of atoms between two different residue groups](https://groups.google.com/forum/#!topic/mdnalysis-discussion/zyOneFtHISY)</li></ul> |

## Universe

| Category | # | Notes | Solution | Links |
| -------- | - | ----- | -------- | ----- |