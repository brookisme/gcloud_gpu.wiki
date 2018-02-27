

1. [Run Setup](#script)
2. [IP Config](#ip)
3. [Jupyter Notebook](#jupyter)
4. [TMUX](#tmux)
5. [Pretty Prompt](#prompt)
6. [Other](#other)
7. [Persistent Disk](#pdisk)

---

<a name="script">

### SETUP SCRIPT


##### COPY SCRIPT TO INSTANCE

```bash
gcloud compute scp instance-setup.sh <INSTANCE_NAME>:~/
```


##### RUN SCRIPT

**NOTE:** The Anaconda install is interactive. The default for add anaconda to PATH is no -- **type yes!!!**

You can choose to install with TensorFlow or, if you are going to [install from sources](https://github.com/brookisme/gcloud_gpu/wiki/TensorFlow:-Install-from-Sources-Notes), skip the tensorflow installs

```bash
# GPU (with TF)
. instance-setup.sh

# GPU (without TF)
. instance-setup.sh gpu skip-tf

# CPU (with TF)
. instance-setup.sh cpu

# CPU (without TF)
. instance-setup.sh cpu skip-tf

# GPU (without TF or GEO-tools)
. instance-setup.sh gpu skip-tf skip-geo

# GPU (with TF but without GEO-tools)
. instance-setup.sh gpu tf skip-geo
```


---

<a name="ip">

### IP CONFIG

Reserving a static-ip will ensure the IP-Address for your instance will not change.  The firewall rule must be added if you would like to run jupyter notebooks from your instance.

- reserve a static ip [GCloud-Console > Networking > External IP](https://console.cloud.google.com/networking/addresses/list
)
- add a firewall rule [GCloud-Console > Networking > Firewall Rules](https://console.cloud.google.com/networking/firewalls/list
): 
    - (source ip-ranges) 0.0.0.0/0
    - (protocols and ports) tcp:8800-8900
  - add target ~ "jupyter" 
- add target to compute engine instance [GCloud-Console > Compute Engine](https://console.cloud.google.com/compute/instances) > edit

---

<a name="jupyter">

### JUPYTER

##### NOTEBOOK PASSWORD

```python
# set password  *** copy sha output ***
from notebook.auth import passwd
passwd()
```

```
jupyter notebook --generate-config

vi ~/.jupyter/jupyter_notebook_config.py 
# uncomment/update line
# c.NotebookApp.password = 'sha1...'
```


##### LAUNCHING NOTEBOOKS

```
# full cmd
jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser &

# --OR-- using alias in bashrc from instance-setup.sh
jnb
```


---

<a name="tmux">

### [TMUX-SETUP](https://github.com/brookisme/tmux-setup)

This setup:

- changes the control key from `C-b` to `C-a`
- uses `|` and `-` to split screens
- installs a print package for logging
- a couple other things

```
pushd ~/
rm -rf .tmux*
git clone https://github.com/brookisme/tmux-setup.git
mv tmux-setup/tmux.conf .tmux.conf
rm -rf tmux-setup/
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
popd
```

Consider adding a [layout](https://github.com/brookisme/tmux-setup#layouts) too!

---

<a name="prompt">

### PRETTY PROMPT

Add the following to your bashrc in order to:

- colorizes prompt
- adds branch name if git repo
- colorizes branch name
    + green if clean branch
    + red if edits exist


```bash
# based on http://vvv.tobiassjosten.net/bash/dynamic-prompt-with-git-and-ansi-colors/
# - conda env added
# - colors changed

# Configure colors, if available.
if [ -x /usr/bin/tput ] && tput setaf 1 >&/dev/null; then
  c_reset='\[\e[0m\]'
  c_user='\[\e[1;36m\]'
  c_path='\[\e[0;33m\]'
  c_git_clean='\[\e[1;32m\]'
  c_git_dirty='\[\e[0;31m\]'
else
  c_reset=
  c_user=
  c_git_cleancleann_path=
  c_git_clean=
  c_git_dirty=
fi

# Function to assemble the Git parsingart of our prompt.
git_prompt ()
{ 
  if ! git rev-parse --git-dir > /dev/null 2>&1; then
    return 0
  fi
  
  git_branch=$(git branch 2>/dev/null | sed -n '/^\*/s/^\* //p')
  
  if git diff --quiet 2>/dev/null >&2; then
    git_color="$c_git_clean"
  else
    git_color="$c_git_dirty"
  fi
  
  echo "[$git_color$git_branch${c_reset}]"
}


# Function to get conda env.
conda_env ()
{ 
    regex='$\(([^)]+)\)'
    [[ $PS1 =~ $regex ]]
    echo "$BASH_REMATCH"
}

# Thy holy prompt.
PROMPT_COMMAND='PS1="$(conda_env)${c_user}\u${c_reset}@${c_user}\h${c_reset}:${c_path}\w${c_reset}$(git_prompt)\$ "'
```

 
---

<a name="other">

### Other stuff

###### GIT (password only every 12 hours)

```
git config --global credential.helper 'cache --timeout=43200'
```


###### DESCARTES LABS
```
# descarteslabs (i had to use sudo -- note this is bad practice)
pip install descarteslabs
# - or latest dev version
pip install -U git+https://github.com/descarteslabs/descarteslabs-python.git
# authorize
descarteslabs auth login
```

---

<a name='pdisk'></a>

You may want to consider having a smaller disk size and attaching a large [persistent disk](https://cloud.google.com/compute/docs/disks/add-persistent-disk)

```bash
# create/attach disk
gcloud compute disks create <DISK_NAME> --size 200 --type pd-standard
gcloud compute instances attach-disk <INSTANCE_NAME> --disk <DISK_NAME>

#
# format/mount disk (ssh to instance)
#

# get DISK_ID (~sdb)
sudo lsblk 

# format disk
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/<DISK_ID>

# mount disk at "/data"
sudo mkdir /data
sudo mount -o discard,defaults /dev/<DISK_ID> /data
```
