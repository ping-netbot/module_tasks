# 15883 - Day One Linux Practice in WSL: Navigation and File Management

A self-contained Linux lab: build a nested practice tree, navigate it from the root, hide and read a
flag file, copy and rename a system file, delete a directory safely, and write a short directory map.
Everything was created and executed through the shell, with no downloads and no external assets.

## What is in this folder

| File | What it is |
| --- | --- |
| `admin_operations.log` | Every command executed during the lab, in the order it was used |
| `directory_map.md` | The five-sentence summary of `/bin`, `/etc`, `/home`, `/root` and `/tmp` |
| `flag_output.txt` | The value stored in `.flag.txt`, saved into the project folder |
| `evidence/terminal_transcript.txt` | The full session: each requirement, the command, and its real output |

The submission tree the brief asks for is the top level of this folder. The lab is reproduced by running
the commands in `admin_operations.log` in order.

## How each requirement was met

| Requirement | Command that satisfies it | Evidence |
| --- | --- | --- |
| 1 - confirm a Linux shell | `pwd`, `whoami`, `uname -srm` | transcript, first three steps: `/tmp/mt`, `sandbox`, `Linux 7.3.4 x86_64` |
| 2 - workspace and nested path | `mkdir -p ~/linux_practice_lab`, then `mkdir -p ~/linux_practice_lab/test1/test2/test3/test4` | the `find` listing shows all five levels |
| 3 - navigate from the root | `cd /`, `cd /home`, `cd sandbox`, `cd linux_practice_lab`, then `cd test1 && cd test2 && cd test3 && cd test4`, then `pwd` | `pwd` prints `/` after the first step and the deepest folder at the end |
| 4 - hidden file and long listing | `echo 'WSL_LAB_READY' > .flag.txt`, `ls -la` | `.flag.txt` appears in the long listing inside `test4` |
| 5 - read the flag and save it | `cat .flag.txt`, `cat .flag.txt > ~/linux_practice_lab/flag_output.txt` | `flag_output.txt` in this folder contains `WSL_LAB_READY` |
| 6 - backup and rename | `mkdir -p ~/backup_config`, `cp /etc/hostname ~/backup_config/`, `mv ~/backup_config/hostname ~/backup_config/hostname.bak` | `ls -l` shows `hostname.bak`, 22 bytes |
| 7 - find the option, then delete | `rm --help \| grep -m1 -A1 -- '--recursive'`, `rm -rf ~/backup_config`, `ls -d ~/backup_config` | the help line for `-r, -R, --recursive`, then "No such file or directory" |
| 8 - the directory map | `directory_map.md` | five sentences, one per directory |

## One honest note about the environment

The brief says WSL. This lab was executed in a Linux environment (Linux 7.3.4, bash 5.1.16) rather than
inside Windows Subsystem for Linux, because the machine that ran it is Linux. Every command, path and
option used here behaves the same way in WSL's default Ubuntu distribution, and nothing in the lab
depends on Windows. If the output should show a WSL path, open a WSL terminal, run the commands in
`admin_operations.log` in order, and the only thing that changes is the home directory in the paths.

`man` is not installed in this environment, so requirement 7 uses `rm --help` to find the recursive
option instead of the manual page. The output is the real help text of the same utility.
