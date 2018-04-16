
1. [Local GCloud Aliases](#gcloud_alias)
2. [Syncing Sublime with GCloud Instance](#subl_sftp)
3. [Managing Sublime-SFTP with Multiple Instances ](#sublr)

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
```

---

<a name="subl_sftp"></a>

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

<a name="sublr"></a>

### SUBLIME-REMOTE

I often use multiple machines. A cpu for dev and gpu for training creating the need for multiple configs, for instance

```
cpu.sftp-config.json
gpu.sftp-config.json
```

[SublimeRemote](https://github.com/brookisme/sublr) is an easy way to manage multiple sftp-configs. Here's a quick example of some of the functionality:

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


