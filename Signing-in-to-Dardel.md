# Signing in to Dardel

There a couple of steps required to get access to dardel. 
- Register an account with [NAISS/Supr](https://supr.naiss.se/person/register/). 
- Become a member of an active project on dardel, either by:
       - Being added to a project by an existing project PI.
       - Searching for a project and requesting membership (still needs approval from the project PI)
       - If you're a PhD student or higher academic level at a Swedish research institute, you can apply for a project yourself
- When you have an account at supr and have been added to a project on Dardel, you can apply for a login account on dardel (or a different cluster) under [https://supr.naiss.se/account/](https://supr.naiss.se/account/)
- Generate an ssh-key pair for authentication:
       `ssh-keygen -t ed25519 -f ~/.ssh/id-ed25519-pdc`
       You'll be asked if you want to set a passphrase – you can if you want to but then you'll have to type the password any time you use the key to authenticate to dardel. Since the key itself is stored on your computer, it is generally safe to leave the passphrase empty for your convenience.
- The previous command will generate two files: the private key `~/.ssh/id-ed25519-pdc` and the public key `~/.ssh/id-ed25519-pdc.pub`.  The public key now needs to be uploaded to the pdc login portal: go to [https://loginportal.pdc.kth.se/](https://loginportal.pdc.kth.se/) -> sign into supr using this link -> prove my identity to PDC. Now you should be redirected to the page where you can upload your public key. The first time, you have to go "Add key", then you can either upload the `~/.ssh/id-ed25519-pdc.pub` through the file browser, or directly copy the full content of the file and paste into the field for the "Public ssh key". Give the key a memorable name – for example "Worklaptop", leave the address field as is, and hit save. When switching networks, you're going to have to go through this process again: dardel will tell you when you try to login that you need to add another address to the key. In principle you'll have to do this once for each network you're using, and for this purpose you only need to add a new address to the existing key. 

When you've completed all the steps above, you should be ready to connect to dardel. 

From a terminal on your own computer, connect using your PDC/KTH username:

```bash
ssh username@dardel.pdc.kth.se
```

Replace `username` with your actual username. If you set a password when generating your SSH key, you will be prompted to enter it. The first time you connect, SSH may ask whether you trust the server fingerprint; verify it using PDC's current documentation before answering `yes`.

When logging in to dardel (or other HPC clusters), you'll first connect to a *login node*. A node is essentially a computer, and a login node has limited computational power, so this is not a place for running heavy mapping jobs etc.  The login node is fine for editing files, organising data etc. But as soon as you need to run computationally intensive tasks, you should submit a job to a *compute node* using the cluster's job scheduling system (slurm). We'll see how to do that soon.

First, let's check where we are and inspect our files:

```bash
pwd
```
should give you `/home/<username>`

This is your home directory. No one but you (and system administrators) has access to this folder. It has only a small storage allocation, though, so it's not a good place for storing large datasets etc. 

Check the contents of your home directory:
```bash
ls -la
```    

Since this is the first time you login, there won't be much in your home directory. One important file located here is the `.bashrc` file. This file is executed whenever you start a new terminal session and is commonly used to set environment variables, aliases, and other shell preferences.

The `.bashrc` is a good place to put the commands you want every terminal session to have available. For example, you can add shortcuts, define default programs, or automatically set paths to tools you use often. This is especially useful on clusters, where you may want to load common settings each time you log in.

```bash
# Add a custom alias for a longer command
alias ll='ls -lhA'

# Add a directory to your PATH so custom scripts are easy to run
export PATH="$HOME/bin/:$PATH"

# Set a default text editor
export EDITOR=nano

# Create a small helper function (this example will make a new directory and move into it, if typing `mkcd <directory_name>` in the terminal)
mkcd() {
    mkdir -p "$1"
    cd "$1"
}
```

After editing `.bashrc`, reload it with (this will not be needed for new terminal sessions):

```bash
source ~/.bashrc
```

This makes the new aliases and variables available in your current terminal without logging out and back in.

Now, we've established that the home folder/home partition is a small, personal storage area primarily meant for configuration files, scripts, and other lightweight data. For actual datasets and analysis output, you should use the project storage associated with your active project allocations.

To check your active project allocations, use the `projinfo` command:

```bash
projinfo
```

`projinfo` is a very useful command on Dardel. It shows which project allocations you are connected to, how much storage is available, and any current access information. This is a quick way to check what active account(s) you are a member of, and under which path your project directories are located.

Projinfo will output different information about your active compute and storage projects. They're connected under the same project ID, but since they have different allocations (one for compute, one for storage) they are listed as separate projects under the projinfo output.

When you've located your active storage project, you can navigate to its directory – this is where you have a proper storage allocation and where you'll typically store large datasets and analysis output. Since you will probably be sharing the project with other users (unless it's your private project where only you is a member), it's typically a good idea to make a dedicated directory inside the project storage, for example named by your name, and then do all your work inside this directory.

---

Previous: [Writing Scripts](Writing-Scripts) · Next: [Software Modules](Software-Modules)
