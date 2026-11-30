# Island Adventure field kit

Open the [field guide](../workshop/field-guide.md) for setup. The [challenge cards](../workshop/challenges.md) identify the playbook, inputs and result for each exercise.

## Managed hosts

Start in the root of your clone. Show the groups and hosts provided by your own lab with `ansible-inventory -i ~/lab_inventory/hosts --graph`. For a managed playbook, put the inventory directly after `ansible-playbook`. For example, `ansible-playbook -i ~/lab_inventory/hosts fieldkit/playbooks/muster.yml` creates the manifest on the database host. Local Podman exercises run as the VS Code user. Controller uses the managed inventory and Machine credential from your seat.

## Radio receiver

For the Morse and bottle reports, open a second VS Code terminal and leave this command running.

```bash
cd ~/ansible-island-adventure
python3 fieldkit/receiver.py
```

The receiver prints its loopback address and saves it in your clone. The signal playbook fetches the chart from the first web host and sends your result to the local receiver. HTTP 422 means the translation or coordinate order needs another look. Stop the receiver with Ctrl+C when both reports are acknowledged.

## Offline collection

The kit includes the unmodified Galaxy release of `containers.podman` 1.16.3, licensed under GPL-3.0-or-later. Its COPYING file and source are inside the archive. SHA-256 is `2f48a06782619fa7eb9b76b2bfadd90fca7bad254dc2ee7ccf3ac8e870ae29d7`. [Upstream release](https://galaxy.ansible.com/ui/repo/published/containers/podman/)
