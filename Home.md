# RE_DOCK6 Usage:

```
re_dock6.pl  -r  <receptor.mol2>  -b  <receptor_box.pdb>  -l  <ligand(s).mol2(.gz)>  [other options]
```
 

### REQUIRED PARAMETERS:

`-rec / -r  <FILE>`  
Ready-to-dock receptor structure in mol2 format. You can prepare this in UCSF Chimera using the 'dock prep' tool.

`-box / -b  <FILE>`  
Box file in UCSF Dock's pdb format. The easiest way to generate this is using the included lig2box.pl script.

`-lig / -l  <FILE>`  
Molecule(s) to dock in either mol2 or gzipped mol2 (.mol2.gz) format. For flexible ligands you will need to generate multi-conformers (for instance using obabel with --confab or --conformers) and the multi-conformers will need to have the same name in the .mol2 file. The docking accuracy will be dependant on the diversity of conformers that are generated, the speed will be dependant on the number of conformers generated. For screening you'll want to find a nice balance between the two.

### OPTIONAL PARAMETERS:

`-proc / -p  <INT>`  
Number of processors/threads to use, default = 1. RE_DOCK6 will use 1 thread per ligand/ligand multi-conformers.

`-dir / -d  <DIR>`  
ABSOLUTE PATH to the directory for output, default is to use the current working directory.

`-outfile / -o <FILE>`  
Specify a file name for the scored conformations, default = scored.mol2.

`-tmpdir / -t <DIR>`  
ABSOLUTE PATH to the location for the temporary directory. i.e. if you specify `-t /dev/shm` the temp directory will be `/dev/shm/tmp_re_dock6_XXXXXX`. Default = create temp folder in the current working directory.

`-force / -f`  
Force overwrite of the output file (if it exists). Default = off = re_dock6.pl will resume docking and skip already docked ligands.

`-version / -v`  
Print the version and exit.

`-help / -h`  
Print the help message and exit.

### PRESET EFFORT SETTINGS:
`-e_sparse / -e_s`  
Sparse generation of ligand poses. Use this for large, open binding sites.

`-e_quick / -e_q`  
Quick docking. A bit less dense and less energy minimisation than default.

`-e_thorough / -e_t`  
Very dense generation of ligand poses, if the default setting is not quite enough (e.g. very tight binding pocket). Use with caution.

### ADVANCED USAGE: DOCK-RELATED PARAMETERS:
`-n_emin / -n_e  <INT>`  
Number of steps of energy minimization. default = 50, sensible range = 25-200.

`-n_confs / -n_c  <INT>`  
Number of conformers for Dock to output for EACH ligand. Default = 1.

### ADVANCED USAGE: CONFORMER GENERATION PARAMETERS:
`-c_rots / -c_r  <INT>`  
Number of x,y,z rotations per step to perform. Larger number = more conformations, default = 3, total rotations per step = (number of rotations)^3.

`-c_step / -c_s  <FLOAT>`  
Step distance across grid box. Smaller number = more conformations, default = 1.0, sensible range = 0.5-2.5.

`-c_tether / -c_t <FLOAT>`  
Tether conformation generation to within a specified radius of the box center. Default = 3.0, sensible range = 2.0-5.0 for normal docking, or some arbitrary large number to carpet-bomb everything in the box.

### EXAMPLES:

To dock a ligand `methotrexate.mol2` into a receptor structure `dhfr.mol2` using default parameters:

```
re_dock6.pl  -r dhfr.mol2  -b dhfr_box.pdb  -l methotrexate.mol2
```

To specify the output file name, output directory, temp directory, and use a preset effort setting:  
```
re_dock6.pl  -r dhfr.mol2  -b dhfr_box.pdb  -l methotrexate.mol2  \
-d /home/user/dockingoutput  -o  dhfr_mtx_01.mol2  -t /dev/shm \
-e_thorough
```

Carpet-bomb the entire box with a probe molecule, output many conformations and see what sticks:

```
re_dock6.pl  -r receptor.mol2  -b receptor_box.pdb  -l probe.mol2 \
-tether 999  -n_confs 10000
```

Perform multi-threaded virtual screening (and if it fails halfway through, just rerun the command to resume):

```
re_dock6.pl  -r drug_target.mol2  -b drug_target_box.pdb  -l library_multi-conformers.mol2.gz \
-e_quick  -proc 32  -o library_scored.mol2
```
