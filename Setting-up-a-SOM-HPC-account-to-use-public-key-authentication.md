# Generate SSH Key

If you already use a an SSH key for HARDAC you can skip these steps

* `cd ~/.ssh`
* `ssh-keygen -t ed25519 -C [netid]@duke.edu`
  * Pick any filename you want
  * Skip the passphrase
* `ssh-add [newly created identity file]`

# Install SSH Key onto DASH/SOM-HPC
`ssh-copy-id -i [identity file] [netid]@somhpc.duhs.duke.edu`
