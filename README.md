# Introduction to Harvey

High-performance computing (HPC) is essential for research requiring
large datasets, complex models, or simulations. Harvey, the PawarLab’s
computing cluster, allows us to run resource-intensive tasks in
parallel, improving efficiency and reducing processing time.

## Cluster specifications

See [Harvey status and GPU jobs](files/harvey-status.md) for the dated
hardware inventory, read-only status checks, and a minimal Slurm GPU job.

## HPC Basics

Please familiarise yourself with the High-Performance Computing training
material on
[TheMulQuaBio](https://mhasoba.github.io/TheMulQuaBio/intro.html) to
understand the basics of using HPC! **(Coming soon…! Contact George for
these)**

## Accessing and Logging into Harvey

You must be given permission to use Harvey. If you would like access
please contact George Kalogiannis (<g.kalogiannis23@imperial.ac.uk>) or
Prof. Samraat Pawar (<s.pawar@imperial.ac.uk>).

Your account's permissions depend on your role. See
[checking your own access](files/harvey-status.md#check-your-own-access).

To access Harvey, you must be logged in on an Imperial College internet
connection, or make use of their [unified access
services](https://www.imperial.ac.uk/admin-services/ict/self-service/connect-communicate/remote-access/unified-access/).
In your local terminal, replace `imperial_username` with your Imperial
short username and run the following. Complete any authentication in
your terminal or through Imperial's sign-in prompt.

``` bash
ssh imperial_username@harvey.dept.imperial.ac.uk
```

Similarly, you can transfer files to and from your computer to Harvey
using either `sftp` or `scp`. See below for `sftp`:

``` bash
cd /directory with-or-without files/ # change to the directory you want to files to/from
sftp <username>@harvey.dept.imperial.ac.uk # log in
get /directory/files # get files from harvey into a local directory
put /directory/files # put files from local into a harvey directory
```

If SSH shows a first-time host-key prompt, verify the displayed key type
and fingerprint with George or Imperial ICT through a trusted channel
before accepting it. If SSH warns that a saved key has changed, stop
and ask them to confirm the change and advise how to update your saved key.

If SSH times out off campus, check that Unified Access (Zscaler) is
connected. [A previous Harvey access issue](https://github.com/EcoEngLab/harvey_public_documentation/issues/13)
was traced to a second VPN running alongside Zscaler. If the issue
persists, use [Imperial's remote access guidance](https://www.imperial.ac.uk/admin-services/ict/self-service/connect-communicate/remote-access/remotely-access-my-college-computer/)
or ask ICT to check your access.

## Anaconda and Software

The user directories in Harvey are set up as below:

``` bash
home/
|-- software/
|-- user-1/
|-- user-2/
```

There is a software directory, where large-in-size software with complex
installation methods (e.g. RepeatMasker) are installed, to avoid
multiple installations taking up storage unnecessarily. Users should
make use of this directory when installing software packages that may be
useful to future/current members in the lab. User-specific changes,
e.g. Nextflow configuration files, should be copied from the software
directory to the user’s directory and modified there - **please do not
modify the files in the software directory unless it is necessary for
them to run on Harvey.**

All users have access to anaconda3. They do not need to install this
independently - only activate from their user home directory as such:

``` bash
source ../software/anaconda3/bin/activate
```

## Scheduling Jobs

Harvey uses Slurm to schedule jobs. The examples below use
`large_336`, the partition observed on 15 December 2026. Check
`sinfo` for current partitions and limits before submitting. See the
[GPU job example](files/harvey-status.md#request-gpus-with-slurm).

``` bash
#!/bin/bash
#SBATCH --time=0-00:30:00     # Maximum time limit (30 minutes)
#SBATCH --ntasks=1            # Number of tasks
#SBATCH --cpus-per-task=1     # Number of CPU cores per task
#SBATCH --mem=1G              # Memory per node
#SBATCH --partition=large_336 # Check the live partition name first

# Add the command that runs your workload here.
```

For array jobs, use an option such as `--array=1-10`. Check live
partition limits and ask the lab administrator about any account or
array limits. Request the CPU, memory and time that your job needs.

By default, a batch job starts in the directory from which you submit
it. Use paths that are valid from that directory and submit the script
with `sbatch`:

``` bash
sbatch myjob.sh
```

Please refer to the [SLURM
Documentation](https://slurm.schedmd.com/pdfs/summary.pdf) if you would
like to include additional job configurations or for alternative methods
of scheduling batch jobs, such as directly from the terminal :

``` bash
sbatch --job-name=example --ntasks=1 --cpus-per-task=1 --mem=1G --time=00:30:00 \
       --partition=large_336 --wrap="python myscript.py"
```

## Jupyter Notebooks

Jupyter Notebooks can utilise multiple cores if the SLURM job requests
it, but this depends on how the workload within the notebook is
structured. SLURM will allocate the requested resources (e.g., multiple
CPU cores), but the actual utilisation of those cores within the Jupyter
Notebook depends on the code being executed.

First, make a job script in your directory that starts a notebook at a
selected unique port number. A port number is needed to allow your local
machine to connect to the Jupyter Notebook server running on the remote
machine through SSH tunneling, enabling secure communication between the
two.

An example script can be seen below, using port `8888`, 4 threads, and
jupyter access to our user home directory. There are no necessary
changes to be made to the `jupyer-notebook` code here, unless the port
is unavailable:

``` bash
#!/bin/bash
#SBATCH --job-name=jupyter-notebook # Job name
#SBATCH --output=jupyter_%j.log     # Log file
#SBATCH --time=0-02:00:00           # Maximum run time
#SBATCH --ntasks=1                  # Number of tasks
#SBATCH --cpus-per-task=4           # Number of threads
#SBATCH --mem=4G                    # RAM size
#SBATCH --partition=large_336       # Check the live partition name first

# Load any necessary modules or activate your Python environment
conda activate myenv    # Activate your personal conda environment if necessary

# Set up a port for Jupyter
PORT="8888"

# Run Jupyter Notebook
jupyter-notebook --no-browser --ip=0.0.0.0 --port=$PORT --notebook-dir=${HOME}
```

To access the notebook, run the following on your local machine:

``` bash
ssh -N -L <port number>:localhost:<port number> <username>@harvey.dept.imperial.ac.uk
```

Then navigate to `http://localhost:<port number>` in your web browser,
if this does not automatically open.

## Harvey Maintenance

Harvey runs at a stable CPU temperature of 35-40<sup>∘</sup>C and
average temperature under sustained load of 60-65<sup>∘</sup>C - these
are normal operating temperatures. In our case, anything approaching
85-90<sup>∘</sup>C indicates significant air constraints and sustained
heavy load. Although not necessarily concerning, this is something that
Samraat or George should be notified about to further investigate.

CPU temperatures can be checked by running the `watch sensors` command
(may require `sudo`), which will display the first 12 cores of each CPU.
Temperatures will be similar across all cores. You can check the work
load that may be causing thermal issues using either `htop` or `squeue`.

**If temperatures surpass 85-90<sup>∘</sup>C, all processes should be
stopped immediately and George and Samraat should be notified.**

Please keep in mind that Harvey’s hardware is incredibly efficient and
redundant by design. Should anything that could possibly damage the
system occur, it will likely shut down by itself. **Better be safe than
sorry** and notify someone if you suspect there are faults with the
system.

Harvey is generally very loud under normal load and becomes even louder
under high load, to sustain the system long term and to prevent hardware
malfunction. If we notice or get told it is excessively loud, please
check the temperatures as above and notify someone if you notice
anything concerning.

## Adding new users (Admins)

User authentication on Harvey is handled through Imperial College accounts, so local Linux users do not need to be created manually. Access is instead controlled through Linux groups. 

The process for adding users is simple, but correct user profile configuration requires the adding of the user to user groups. User groups can be seen by running ```groups <existing user>```. All users should have access to their own ```user``` group (this is made automatically with their profile creation) and the ```software``` group. Adept and trusted users can also be given sudo permissions with the ```sudo``` group. This is all done as follows:

```bash 
sudo usermod -aG sshd <imperial_username>

sudo usermod -aG software <imperial_username>  # Add the user to the software group to allow access to shared software environments:

#sudo usermod -aG sudo <imperial_username>  # Add the user to the sudo group - use cautiously
```
To remove a user, use: 

```bash
sudo gpasswd -d <imperial_username> sshd #THEN do
sudo rm -r /home/<imperial_username>

# sudo gpasswd -d <imperial_username> sudo # If the user was granted sudo privilages
```
For read-only checks of your own login and sudo policy, see
[checking your own access](files/harvey-status.md#check-your-own-access).

## Assistance

If you would like assistance with using Harvey, whether this is for
computing or storage purposes, please contact George Kalogiannis. Try to
stick to good file organisation practices to help me help you - though
success is not guaranteed, regardless!
