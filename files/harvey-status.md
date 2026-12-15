# Harvey status and GPU jobs

## Hardware and verification

Observed on Harvey at 10:58 UTC on 15 December 2026.

| Component | Observed configuration |
| --- | --- |
| CPU and memory | Two AMD EPYC 9634 processors, 168 physical cores, 336 logical CPUs and 755 GiB of OS-visible RAM. |
| GPUs | The NVIDIA driver (620.70.10) saw two NVIDIA RTX PRO 6000 Blackwell Max-Q Workstation Edition GPUs, each with 97,887 MiB of reported memory. Both showed 0% utilisation at the time. |
| Slurm | The controller and node service were active. The `large_336` partition showed one idle node, 336 CPUs, 760,000 MB of configured memory and `gpu:2` in GRES. The queue showed no jobs at the time. |
| Storage | Linux detected four Micron 7450 NVMe drives, each shown as 7 T by `lsblk`. Two RAID1 arrays each reported both members active. The arrays back the ext4 filesystems for `/` (including home directories) and `/data`. |
| Free space | `/` showed 315 GiB available and 96% usage. `/data` was mounted read-write and showed approximately 3.0 TiB available and 56% usage. Check `df -hT` before starting a large job. |

The December upgrade report said the two planned Samsung 9100 PRO 8 TB
NVMe drives were waiting for mounting screws on 8 December. Neither
drive appeared in the 15 December device inventory. Physical
installation remains unverified.

An SSH login succeeded after independently verifying the host key.
Later on 15 December, short jobs requesting one and two GPUs both
completed on `large_336`. Slurm assigned the requested number of GPUs,
and the job steps reported the matching CUDA visibility settings.
`nvidia-smi` listed one RTX PRO 6000 in the first job and two in the
second, each with 97,887 MiB. These runs verified Slurm allocation
and driver queries inside the job steps. CUDA computation remains
untested.

The [saved Slurm configuration](slurm.conf) is a historical snapshot
from March 2026. Query the running scheduler for current settings.

## Check server status

After logging in, run these read-only commands on Harvey. Queue formats
below omit other users' names and job names.

```bash
hostname
uptime
lscpu
free -h
systemctl is-active slurmctld slurmd
sinfo -N -o '%N %P %t %c %m %G'
squeue -h -o '%P %T' | sort | uniq -c
scontrol show node
scontrol show partition
scontrol show config | awk '/^[[:space:]]*(GresTypes|SelectType|TaskPlugin|AccountingStorageType)[[:space:]]*=/'
command -v sbatch srun nvidia-smi
nvidia-smi --query-gpu=index,name,driver_version,memory.total,memory.used,utilization.gpu --format=csv
df -hT
findmnt --mountpoint /data
lsblk -o NAME,TYPE,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINT
cat /proc/mdstat
```

- `nvidia-smi` reports GPUs visible to the NVIDIA driver on that host.
  In Slurm, compare `Gres`, `CfgTRES`, `AllocTRES` and node state.
  Free configured capacity may still be subject to reservations,
  partition limits or account policy.
- `lsblk` lists OS-visible disks and how they relate to partitions and
  mapped devices. `/proc/mdstat` reports Linux software RAID status.
  Ask the lab administrator if a storage controller hides individual
  drives or the available output leaves array membership unclear.
- `df -hT` reports mounted filesystem capacity. To check whether
  `/data` is a separate mount, use `findmnt --mountpoint /data`.
  An 8 TB drive may appear around 7.3 TiB in binary units.

## Check your own access

```bash
id
id -un
sudo -n -l
```

`id` shows your account and groups. `id -un` shows the effective
username. If you see the `sudo` group in your output, use the sudo
listing to confirm which commands, target users and target groups the
current policy permits. If the listing succeeds, it ran without an
interactive prompt at that moment. A cached credential or a policy
that permits listing can account for that result. If sudo reports
that a password is required, the allowed commands remain unverified.
If you choose to check interactively, run `sudo -l` on Harvey and
enter your password locally. See the [sudo manual](https://man7.org/linux/man-pages/man8/sudo.8.html).

## Request GPUs with Slurm

Review the queue and node resources first. On 15 December 2026,
`large_336` advertised GPUs. Check `sinfo` for the current partition.
Use `--gres=gpu:1` for one GPU or `--gres=gpu:2` when your job needs
both GPUs on one node.
See [Slurm's GPU resource documentation](https://slurm.schedmd.com/gres.html).

Save this example as `gpu-check.sh` in your own working directory.

```bash
#!/bin/bash
#SBATCH --job-name=gpu-check
#SBATCH --partition=large_336
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=512M
#SBATCH --time=00:01:00
#SBATCH --gres=gpu:1
#SBATCH --output=gpu-check-%j.out

printf 'SLURM_JOB_GPUS=%s\n' "${SLURM_JOB_GPUS:-unset}"
srun bash -c '
    printf "CUDA_VISIBLE_DEVICES=%s\n" "${CUDA_VISIBLE_DEVICES:-unset}"
    nvidia-smi --query-gpu=index,name,memory.total --format=csv
'
```

Submit from Harvey with `sbatch gpu-check.sh`. Update the partition in
the script if `sinfo` shows a different GPU-capable partition.
Use the job ID returned by `sbatch` to inspect your allocation with
`scontrol show job JOB_ID` while the job is active or shortly after
completion. Check the allocated GPU count and inspect
`gpu-check-JOB_ID.out`. For a two-GPU check, change the GRES line to
`#SBATCH --gres=gpu:2` and submit when both GPUs can be spared.

`SLURM_JOB_GPUS` reports the GPU IDs assigned to the batch job when
Slurm provides it. `CUDA_VISIBLE_DEVICES` shows the CUDA visibility
setting for the job step. Depending on site configuration, `nvidia-smi`
may still list other GPUs. This check queries the driver and device
information. Verifying CUDA computation requires a separate test
using an available CUDA application.
