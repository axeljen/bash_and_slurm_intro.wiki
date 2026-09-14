# Software Modules

Dardel provides many versions of scientific software as preinstalled modules. A *module* is a small configuration package that makes a selected version of a program available in your terminal by updating environment variables, like what software is available in your `PATH`. This lets you use a whole bunch of different software and versions without installing them yourself.

Use `module avail` to list available modules. The list can be long, so use `module spider` to search for a particular program:

```bash
module avail
module spider samtools
```

Or `module keyword <search_term>` to search for a particular program by keyword.

```bash
module keyword bcf
```

Once you've found the module you want to use, load a version shown by the search result. Replace the example version with one available on Dardel:

```bash
module load samtools/1.20
```

Confirm which modules are currently loaded and that the program can be found:

```bash
module list
which samtools
samtools --version
```

`module list` shows your active modules. `which` prints the full path of the program that will run, and `samtools --version` prints the installed version. To remove one module, run `module unload samtools/1.20`; to start again with no manually loaded modules, run `module purge`.

Modules loaded on a login node are not automatically available in a Slurm job, since these run on compute nodes that are separate from the login nodes. Load the software needed by an analysis inside the job script, after `set -euo pipefail` and before the command that uses it:

```bash
set -euo pipefail
module load samtools/1.20
samtools --version
```

Use the same explicit module version in scripts to make an analysis reproducible. Available module names and versions change over time, so always use `module spider` to check Dardel's current software.

---

Previous: [Signing in to Dardel](Signing-in-to-Dardel) · Next: [Submitting Slurm Jobs](Submitting-Slurm-Jobs)
