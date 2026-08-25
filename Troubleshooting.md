Welcome to the murligase-peptide-docking wiki!
Specific failures encountered while building this workflow, with causes and fixes. Most cost at least an afternoon to diagnose.

## Structure preparation

**Selenomethionine breaks Meeko.** Structures solved by SeMet phasing contain MSE instead of MET. Meeko has no covalent radius for selenium and aborts:

    RuntimeError: Element Se doesn't have an implemented covalent radius

Rename MSE to MET, rename the SE atom to SD, and set its element to sulfur. 1P3D has 14 of them.

**Carbamylated lysine needs its extra atoms deleted, not just renaming.** KCX renamed to LYS still fails template matching, because the carbamyl atoms remain attached. Delete CX, OQ1, OQ2, OX1, OX2, C1, O1, O2 after renaming.

**Alternate conformations must be removed.** Meeko refuses with a list of affected residues. Strip them at the gemmi stage rather than passing `--default_altloc`, so downstream tools see a clean file.

**`--allow_bad_res` drops residues silently.** It discards anything Meeko cannot template-match — usually incomplete side chains — and reports them in one easily-missed log line. In 4CVM it dropped 14 residues, one of which (Arg48) lines the substrate pocket, and is modelled only to CB in both available structures. Pass the pocket list to `prepare_receptor.py` so this is flagged. Disordered *charged* side chains matter most: they are both commonly disordered and likely to carry key contacts.

## Pocket definition

**Selecting a ligand by name can pool unrelated residues.** Some structures model a substrate as several separate residues, one of which may share a name with a standard amino acid. 4CVM stores UDP-MurNAc-Ala-Glu as UDP/MUB/ALA/FGA with the ALA at residue 1454; selecting by name pulled in every alanine in the protein and produced a 72 Å box. Select by residue number in these cases.

**Multi-chain structures hold one ligand per chain.** Pooling both copies of UMA in 1P3D gave a box centred between them, 105 Å across. Restrict ligand atoms to the chain being analysed.

**Always print the ligand extent next to the box size.** Both errors above produced a plausible-looking residue list alongside a meaningless box. The extent makes the problem obvious immediately.

## Ligand preparation

**Meeko rejects some peptide geometries on nitrogen valence.**

    Explicit valence for atom # 106 N, 4, is greater than permitted

Adding pH-based protonation (`obabel -p 7.4`) makes it worse, producing nitrogen with five bonds. Use OpenBabel for the whole conversion instead:

    obabel in.pdb -O out.pdbqt -h --partialcharge gasteiger

**Conversion failures are geometry-dependent, not composition-dependent.** Of six peptides with identical amino acid composition, three converted through Meeko and three did not. Always check that the number of output files matches the number of inputs — the failures are easy to miss when errors are redirected.

**Prepare a whole comparison set with one method.** Meeko and OpenBabel assign charges and count rotatable bonds differently — the same 8-mer came out at 27 torsions through one and 25 through the other. Mixing them within a comparison invalidates it.

## Environment

**PyMOL needs the system Python and conda shadows it.**

    ModuleNotFoundError: No module named 'pymol'

The shell auto-activates `base`, so two deactivations are usually needed. Simpler is to prefix the command:

    PATH=/usr/bin:/bin pymol -cq script.pml

**`pip install vina` provides Python bindings only.** There is no `vina` command-line binary, and the package is not on conda-forge under that name. Drive docking from Python.

**Never name a script after a standard library module.** A file called `inspect.py` in the working directory shadowed the stdlib module and broke numpy's import.

**Vina defaults to one thread per exhaustiveness pass.** At `exhaustiveness=32` that took 32 of 48 cores on a shared machine. Pass `cpu=8` unless you own the hardware.

## Remote work

**`scp` with an IPv6 address needs brackets**, and the remote `~` does not expand:

    scp "user@[2a0c:...:6f0]:/home/user/full/path/file" ~/Desktop/

**Run anything long under tmux.** Connection drops are routine over hours-long jobs, and a detached session survives them.

**Scrollback is not saved.** Pipe output you care about through `tee`, or reconstruct it later from the files the job wrote.