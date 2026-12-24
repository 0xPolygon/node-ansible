# Node Ansible

Ansible playbooks to setup Matic validator node.

### Requirements

Make sure you are using python3.x with Ansible. To check: `ansible --version` 

### Inventory

Ansible manages hosts using `inventory.yml` file.

**Setup inventory**

Add nodes ip's in `inventory.yml` as example

Example:

```yml
   [all]
   1.2.3.4 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
   ```

To check if nodes are reachable, run following commands:

```bash
# to check if nodes are reachable
ansible all -m ping
```

### Networks

There are two networks available:

* `mainnet` (Mainnet v1)
* `amoy` (Amoy testnet)

While running an Ansible playbook, `network` `node_type` `heimdall_version` `bor_version` need to be set. These values can be passed in `--extra-var`.

`bor_version` and `heimdall_version` are release tags passed to the install scripts, for example `v2.13.2` for Bor and `v0.14.4` for Heimdall. Check the [Bor releases](https://github.com/0xPolygon/bor/releases) and [Heimdall releases](https://github.com/0xPolygon/heimdall-v2/releases) for the latest tags, and replace `<bor_release_tag>` and `<heimdall_release_tag>` in the commands below.

### Sentry node setup

To show list of hosts where the playbook will run (notice `--list-hosts` at the end):

```bash
ansible-playbook playbooks/network.yml --extra-var="bor_version=<bor_release_tag> heimdall_version=<heimdall_release_tag> network=mainnet node_type=sentry" --list-hosts
```

To run actual playbook on sentry nodes:

```bash
ansible-playbook playbooks/network.yml --extra-var="bor_version=<bor_release_tag> heimdall_version=<heimdall_release_tag> network=mainnet node_type=sentry"
```

### Validator node setup (with sentry)

To show list of hosts where the playbook will run (notice `--list-hosts` at the end):

```bash
ansible-playbook playbooks/network.yml --extra-var="bor_version=<bor_release_tag> heimdall_version=<heimdall_release_tag> network=mainnet node_type=validator" --list-hosts
```

To run actual playbook on validator node:

```bash
ansible-playbook playbooks/network.yml --extra-var="bor_version=<bor_release_tag> heimdall_version=<heimdall_release_tag> network=mainnet node_type=validator"
```

To setup a validator wallet/keys
```bash
ansible-playbook playbooks/validator-setup.yml
```

> **Security warning — `validator-setup` handles private keys.**
>
> Do **not** run `playbooks/validator-setup.yml` in CI (GitHub Actions, AWX, Jenkins, etc.) or with `log_path` set in `ansible.cfg`. The playbook handles a freshly generated validator private key and keystore passphrase; while sensitive tasks use `no_log: true`, a persistent log destination can still capture debug output, failures, or tracebacks that reveal the key.
>
> After a successful run the wallet address, public key, private key, and keystore password are written to `keystore/<address>.secrets` on the operator's machine with mode `0600`. Move this file into a secrets manager (Vault, 1Password, AWS Secrets Manager, etc.) and delete the local copy as soon as possible.
>
> To print the private key and password to stdout at the end of the run (for example when piping to another tool), pass `-e print_sensitive_output=true`. This is opt-in and should never be used in CI or with a log path configured.


### Archive node setup 

To show list of hosts where the playbook will run (notice `--list-hosts` at the end):

```bash
ansible-playbook playbooks/network.yml --extra-var="bor_version=<bor_release_tag> heimdall_version=<heimdall_release_tag> network=mainnet node_type=archive" --list-hosts
```

To run actual playbook on archive node:

```bash
ansible-playbook playbooks/network.yml --extra-var="bor_version=<bor_release_tag> heimdall_version=<heimdall_release_tag> network=mainnet node_type=archive"
```

### Check sync status

To check the sync status you can run the follwing command on your node

```bash
curl http://localhost:1317/status
```
You can also use the following playbook
```bash
ansible-playbook playbooks/heimdall/get-sync-status.yml
```

The key called `catching_up` will show your sync status, if it's not catching up it means that you are fully synced! Port `1317` is the Heimdall REST server, which returns `catching_up` as a top-level key. The CometBFT RPC on port `26657` also serves `/status`, but there `catching_up` is nested under `result.sync_info`.

Start The Bor service after the above command shows as false that mean heimdall is in sync

Command to Start Bor Service
```bash
sudo service bor start
```
### Management commands

**To clean deployed setup (warning: this will delete all blockchain data)**

```bash
ansible-playbook -l <group-name> playbooks/clean.yml
```

**To show Heimdall account**

```bash
ansible-playbook -l <group-name> playbooks/heimdall/heimdall-show-account.yml
```

**To increase ulimit**

```bash
ansible-playbook -l <group-name> playbooks/ulimit.yml
```

**To setup prometheus exporters**

```bash
ansible-playbook -l <group-name> playbooks/setup-exporters.yml
```

This will install node and process exporter on machines for prometheus monitoring. Both exporters will be available at default ports.

**To reboot machine**

```bash
ansible-playbook -l <group-name> playbooks/reboot.yml
```

### Stand-alone build

**To setup Heimdall**

```bash
ansible-playbook playbooks/heimdall/heimdall.yml --extra-var="heimdall_version=<heimdall_release_tag> network=mainnet node_type=sentry"
```

To show list of hosts where the playbook will run:

```bash
ansible-playbook playbooks/heimdall/heimdall.yml --extra-var="heimdall_version=<heimdall_release_tag> network=mainnet node_type=sentry" --list-hosts
```

**To setup Bor**

```bash
ansible-playbook playbooks/bor/bor.yml --extra-var="bor_version=<bor_release_tag> network=mainnet node_type=sentry"
```

To show list of hosts where the playbook will run:

```bash
ansible-playbook playbooks/bor/bor.yml --extra-var="bor_version=<bor_release_tag> network=mainnet node_type=sentry" --list-hosts
```

### Adhoc queries

**Ping**

Just to see if machines are reachable:

```bash
ansible all -m ping
```

`ping` is a module name. You can any module and arguments here.

**Run shell command**

Following command will fetch and print all disk space stats from all hosts.


```bash
ansible all -m shell -a "df -h"
```

**Snapshots and Backups**

You can run the following playbook to start a snapshot on your host for bor
```bash
ansible-playbook playbooks/bor/snapshot-create.yml -e "chaindata=$path target=$target_save_dir"
ansible-playbook playbooks/heimdall/snapshot-create.yml -e "data=$path target=$target_save_dir"
```

You can run the following command on to take a backup of your validator. This playbook assumes you know path of bor and heimdall config directories
```bash
ansible-playbook playbooks/validator-backup.yml -e "destination=$WHERE_YOU_WANT_TO_SAVE_LOCALLY bor_path=PATH_TO_YOUR_BOR_INSTALL heimdall_path=PATH_TO_YOUR_HEIMDALL_PATH"
```
