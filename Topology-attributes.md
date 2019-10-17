Ongoing table of notes on Topology attributes:

| Atom         | AtomGroup     | Description                          | Supported formats                                                                 |
|--------------|---------------|--------------------------------------|-----------------------------------------------------------------------------------|
| altLoc       | altLocs       | Alternate location                   | PDB, PDBQT, PDBx, MMTF                                                            |
| atomiccharge | atomiccharges | Atomic number                        | GAMESS/GAMESS-UK/Firefly output                                                   |
| atomnum      | atomnums      | ?                                    | Desmond DESRES                                                                    |
| bfactor      | bfactors      | alias of tempfactor                  | MMTF                                                                              |
| chainID      | chainIDs      |                                      | Desmond DESRES                                                                    |
| charge       | charges       |                                      | Desmond DESRES, HOOMD GSD, HOOMD XML, LAMMPS, MMTF, MOL2, PDBQT, PSF, prmtop, tpr |
| element      | elements      |                                      | prmtop                                                                            |
| icode        | icodes        |                                      | mmtf, pdb, pqr                                                                    |
| id           | ids           | atom serial (from 1, except PSF/DMS) | all                                                                               |
| index        | indices       | atom index (from 0)                  | all                                                                               |
| mass         | masses        |                                      | all                                                                               |
| model        | models        |                                      | MMTF                                                                              |
| molnum       | molnums       | [ molecules ] number                 | TPR                                                                               |
| moltype      | moltypes      | [ moleculetype ] name?               | TPR                                                                               |
| name         | names         |                                      | all but LAMMPS, HOOMD                                                             |
| occupancy    | occupancies   |                                      | MMTF, PDBx, PDB, PDBQT                                                            |
| radius       | radii         |                                      | GSD, PQR, HOOMD XML                                                               |
| record_type  | record_types  | ATOM / HETATM                        | PDB, PDBQT, PQR, PDBx                                                             |
| resid        | resids        | res serial (from 1, except TPR)      | all                                                                               |
| resindex     | resindices    | res index (from 0)                   | all                                                                               |
| resname      | resnames      | string, int for GSD?                 | all but LAMMPS, HOOMD, XYZ, TXYZ, DLP, GAMESS                                     |
| resnum       | resnums       | alias of resid?                      | all                                                                               |
| segid        | segids        | names of segments                    | all                                                                               |
| segindex     | segindices    | segment index (from 0)               | all                                                                               |
| tempfactor   | tempfactors   |                                      | PDB, PDBx, PDBQT, CRD                                                             |
| type         | types         | atom type/element                    | all?                                                                              |
| type_index   | type_indices  | amber atom type number               | TOP                                                                               |