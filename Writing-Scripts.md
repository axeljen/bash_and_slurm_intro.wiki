# Writing Scripts

So far, we've looked at running single commands interactively on the terminal. When you start running more complex tasks, this will quickly become impractical. To handle this, we can collect our commands into a text file, that we can then execute. Such a text file is called a script, and can be written to execute commands in any scripting language. 

Here, we'll primarily focus on writing bash scripts, i.e. text files that contain commands for the bash shell. Let's create a very simple bash script:

```bash
#!/bin/bash
echo "Hello from the script!"
```

The first line, starting with `#!`, is called a *shebang*. It tells the operating system to use bash to run the file.

Create a file called `hello_world.sh`, for example with `nano hello_world.sh`, and paste the example above into it. Save the file and exit nano. Execute it in either of these ways:

```bash
# Ask bash to run the file.
bash hello_world.sh

# Or make it executable, then run the file in the current directory.
chmod +x hello_world.sh
# execute the script by just giving its relative path.
./hello_world.sh
```

The `./` means "the file in the current directory".

`chmod +x` gives the file execute permission. You only need to run it once for a file, but can also simply go with `bash hello_world.sh` which does not require execute permission.

For scripts you write yourself, put `set -euo pipefail` after the shebang. This is one `set` command with three options:

- `-e` stops the script when a command fails, rather than continuing with incomplete or incorrect output.
- `-u` stops the script when it tries to use a variable that has not been set, which helps catch misspellings such as `${sampel}` instead of `${sample}`.
- `-o pipefail` makes a pipeline fail when any command in it fails. Without it, Bash normally reports only the exit status of the final command in a pipeline.


## For-loops

A `for` loop repeats commands for every item in a list. Save this as `for_loop.sh` and run `bash for_loop.sh`:

```bash
#!/bin/bash
set -euo pipefail

for sample in sample_a sample_b sample_c
do
       echo "Processing ${sample}"
done
```

`${sample}` inserts the current item; `do` and `done` mark the commands belonging to the loop.

## While-read loops

Files with one item per line are common in bioinformatics: sample sheets, accession lists, and genome file lists. A `while read` loop processes one line at a time. First create a simple list:

```bash
printf "sample_a\nsample_b\nsample_c\n" > samples.txt
```

`printf` writes precisely the text supplied to it. Here, `\n` means a new line and `>` stores the output in `samples.txt`.

Save this script as `while_read.sh` and run it with `bash while_read.sh`:

```bash
#!/bin/bash
set -euo pipefail

while read sample
do
       echo "Processing ${sample}"
done < samples.txt
```

`done < samples.txt` sends the file into the loop. `IFS=` and `-r` preserve whitespace and backslashes, which is the safe default for text lines.

For a tab-separated sample sheet, you can assign columns to separate variables:

```bash
while read sample read1 read2
do
       echo "Sample: ${sample}"
       echo "Forward reads: ${read1}"
       echo "Reverse reads: ${read2}"
done < sample_sheet.tsv
```

## Piping commands

A pipe, written `|`, sends the output of one command directly to the next command:

```bash
# Count files and directories in the current directory.
ls -1 | wc -l

# Sort a list and count duplicate entries.
sort samples.txt | uniq -c

# Save the pipeline result in a file.
sort samples.txt | uniq -c > sample_counts.txt
```

Pipelines run left to right. `wc -l` counts lines, so the first example counts the entries printed by `ls -1`. In the second example, `sort` groups identical lines together and `uniq -c` counts each group.

---

Previous: [Bash Basics](Bash-Basics) · Next: [Signing in to Dardel](Signing-in-to-Dardel)
