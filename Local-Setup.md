
1. [Local GCloud Aliases](#gcloud_alias)
2. [Syncing Sublime with GCloud Instance](#subl_sftp)

---

<a name="gcloud_alias"></a>

### LOCAL GCLOUD ALAISES

Adding the following aliases to your .bash(rc)(\_profile). can save you a few keystrokes:

```bash
#
# GCLOUD
#
alias gconfig='gcloud config configurations activate'
alias gssh='gcloud compute ssh'
alias gstart='gcloud compute instances start'
alias gstop='gcloud compute instances stop'
gccp(){ 
  TMP_CMD_PRE="gcloud compute scp --recurse "$1":"$(pwd)
  if [[ "$3" ]]
  then
    TMP_CMD_PRE=$TMP_CMD_PRE"/"$3
  fi
  TMP_CMD=$TMP_CMD_PRE" "$2 ;
  echo "GCLOUD CMD: "$TMP_CMD ; 
  ${TMP_CMD} ; 
}
```

`gccp` is particularly nice and is also installed on the instance. it allows you to copy files from the same directory in another instance.
Suppose you have an instance `cpu-a` with directory `~/path/to/dir`. and you want those files in a local dir of the same path.
```
~/path/to$ gccp cpu-a . dir
GCLOUD CMD: gcloud compute scp --recurse cpu-a:/home/brook/path/to/dir .
Did you mean zone [us-central1-c] for instance: [cpu8-a] (Y/n)?  

file1 100% 9050     8.8KB/s   00:00    
file2 100% 6349     6.2KB/s   00:00    
file3 100% 27KB     26.6KB/s  00:00
...
#
# or if the directory already exists and you want a safe copy
#
~/path/to/dir$ mkdir cpu
~/path/to/dir$ gccp cpu-a . cpu/*
```  

---

<a name="subl_sftp"></a>

### SUBLIME-SFTP & SUBLIME-REMOTE

The [SUBLIME-SFTP](https://wbond.net/sublime_packages/sftp) plugin makes it easy to sync your local Sublime with a remote instance by simply adding a config file (`sftp-config.json`).

Often I use multiple machines, a CPU for dev and GPU for training, creating the need for multiple config files. [SublimeRemote](https://github.com/brookisme/sublr) is an easy way to manage multiple sftp-configs. 

Here's a quick example of some of the functionality:

```bash
# create configurations for a cpu and gpu
sublr create cpu 12.345.678.910 path/to/code/base
sublr create gpu 10.987.654.321 path/to/code/base
# turn on syncing with the cpu
sublr init cpu
# turn off syncing
sublr off
# remove config for the gpu
sublr remove gpu
# open a port for the current remote in web-browser
sublr open
```

---


