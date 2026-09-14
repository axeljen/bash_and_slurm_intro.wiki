# Submitting Slurm Jobs

Slurm is the scheduler that gives jobs access to compute nodes. Instead of running a heavy command on the login node, write a job script describing the resources you need, then submit it with `sbatch`.

As an example, let's create a slurmscript `hello_slurm.sh` with this content. Replace `naissYYYY-NN-NNN` with the allocation/project ID you have been given.

```bash
#!/bin/bash
#SBATCH -A naissYYYY-NN-NNN
#SBATCH -J hello_slurm
#SBATCH -t 00:05:00
#SBATCH -n 1
#SBATCH -o logs/%x-%j.out
#SBATCH -e logs/%x-%j.err

set -euo pipefail

echo "Job ID: ${SLURM_JOB_ID}"
echo "Running on: $(hostname)"
echo "Started: $(date)"
```

`${SLURM_JOB_ID}` is the ID Slurm assigns to the job. `hostname` prints the compute node name, and `date` prints the current date and time.

Lines beginning with `#` are normally Bash comments. Lines beginning with `#SBATCH` are special comments: Bash ignores them, but `sbatch` reads them as Slurm job directives before the script begins. They request resources and control how Slurm runs the job:

- `#SBATCH -A naissYYYY-NN-NNN` selects the project allocation charged for the job.
- `#SBATCH -J hello_slurm` gives the job a recognisable name.
- `#SBATCH -t 00:05:00` requests a maximum run time of five minutes. Slurm stops the job if it exceeds this limit. You're cpu-hour usage will only be counted off the actual time the job runs, so if you're uncertain about how long your job will take, it's better to add some time headroom.
- `#SBATCH -c 1` requests one CPU. If running parallel tasks within a single job, increase this number accordingly.
- `#SBATCH -o logs/%x-%j.out` sends standard output to a log file.
- `#SBATCH -e logs/%x-%j.err` sends standard error to a separate log file.

In the log paths, `%x` becomes the job name and `%j` becomes the job ID. The `logs` directory will be created by slurm automatically if it doesn't exist. You could name and place these files whatever you like, this is just an example.

Create the log directory and submit the job:

```bash
sbatch hello_slurm.sh
```

`sbatch` prints a job ID, for example `Submitted batch job 12345678`. The job may wait in the queue before it starts. Check your jobs with:

```bash
squeue -u "$USER"
```

Or this specific job:

```bash
# use the -j flag and the job ID that was returned when submitting the job.
squeue -j 12345678
```

Once it has finished, inspect its output, replacing the example job ID with the one reported by `sbatch`:

```bash
cat logs/hello_slurm-12345678.out
sacct -j 12345678 --format=JobID,JobName,State,Elapsed,ExitCode
```

`cat` prints the job's output file. `sacct` shows Slurm accounting information; `-j` selects a job ID and `--format` selects the columns shown.

If necessary, cancel a queued or running job:

```bash
scancel 12345678
```

For real analyses, request the correct number of tasks, CPUs per task, memory, and time. The appropriate Slurm options and partitions depend on the software and current PDC policy, so check the Dardel documentation before scaling up.

---

Previous: [Software Modules](Software-Modules) · Back to [Home](Home)
