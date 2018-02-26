
1. [Local GCloud Aliases](#gcloud_alias)
2. [SUBLIME-SFTP: Syncing Sublime with GCloud Instance](#subl_sftp)
3. [SUBLIME-REMOTE: Managing Sublime-SFTP with Multiple Instances ](#sublr)

<a name="gcloud_alias">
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
```

---

<a name="subl_sftp">
### SUBLIME-SFTP

The [SUBLIME-SFTP](https://wbond.net/sublime_packages/sftp) makes it easy to sync your local Sublime with a remote instance. The following is a template to use when setting up your `sftp-config.json` file to work with your GCloud instance.

*NOTE: If you don't reserve a static-ip you are going to have to update the ip-address each time.  With new ip's first log in through gcloud cli to accept private key.*

```json
// example sftp-config.json
// pro-tip: 
//    if you are using on multiple instances put the name 
//    of the instance in a comment and use the sublremote cmd
{
    "type": "sftp",
    "sync_down_on_open": false,
    "upload_on_save":true,
    "host": "<INSTANCE-IP-ADDRESS>",
    "remote_path": "<PATH-TO-SYNCED-REMOTE-DIR>",
    "user": "brook",
    "port":22,
    "ignore_regexes":[
        "/data/",
        "/.kaggle-cli/",
        "\\.sublime-(project|workspace)", 
        "sftp-config(-alt\\d?)?\\.json", 
        "sftp-settings\\.json", "/venv/", 
        "\\.svn", 
        "\\.hg", 
        "\\.git/", 
        "\\.bzr", 
        "_darcs", 
        "CVS", 
        "\\.DS_Store", 
        "Thumbs\\.db", 
        "desktop\\.ini"],
    "connect_timeout": 30,
    "ssh_key_file": "~/.ssh/google_compute_engine"
}
```


---

<a name="sublr">
### SUBLIME-REMOTE

I often use multiple machines. A cpu for dev and gpu for training creating the need for multiple configs, for instance

```
cpu.sftp-config.json
gpu.sftp-config.json
```

Adding the following to function to your .bash(rc)(\_profile) makes switching between setups easy. 

```bash
# SUBLIME-REMOTE FUNCTION
function sublremote {
    if [[ "$1" = "off"  ]]
    then
        echo "SUBL-REMOTE: OFF"
        if [[ -f sftp-config.json  ]]
        then
           mv sftp-config.json sftp-config.json.bak
        fi
    elif [[ "$1" = "open" ]]; then
        ip=$( cat sftp-config.json | grep host | xargs sh -c 'echo ${1%,}' )
        url="http://"$ip":8888"
        echo "SUBL-REMOTE: OPENING URL ( "$url" )"
        python -m webbrowser -t $url
    elif [[  -f $1.sftp-config.json ]]
    then
        if [[ -f sftp-config.json  ]]
        then
           mv sftp-config.json sftp-config.json.bak
        fi      
        echo "SUBL-REMOTE: CONNECT < $1 >"
        cp $1.sftp-config.json sftp-config.json
    else
        echo "SUBL-REMOTE: ERROR < config <$1.sftp-config.json> does not exist >"
    fi
}

# SUBLIME-REMOTE ALIAS
function sublr {
    sublremote $1
}
```

Now you can switch syncing and turn off syncing like so...

```bash
# sync with "cpu"-remote
$ sublr cpu
# sync with "gpu"-remote
$ sublr gpu
# disable syncing
$ sublr off
# open port 8888 for the ip-address of the current remote
$ sublr open
```

---


