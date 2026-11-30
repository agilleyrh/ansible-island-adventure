# Island Adventure challenges

Run commands from `~/ansible-island-adventure`. Submit each answer on the workshop board.

## 1 | 10 | Warm-up | - | Write your name in the sand

The rescue crew needs to recognize you on the scoreboard. Open **Settings** from the game menu. Choose a display name or nickname, save it and confirm that it appears in your profile. You may keep your assigned workshop email. Submit `done`.

## 17 | 10 | Warm-up | - | Unlock the island

Your facilitator has the expedition word. Enter it to open the beach. See **Field guide** in the game menu for the seat setup and repository instructions.

## 23 | 10 | Warm-up | - | Read the module manual

Open the installed module help with `ansible-doc ansible.builtin.uri`. Find the Boolean option that makes the HTTP response body available to later tasks even for a successful request. Submit the option name.

## 24 | 10 | Warm-up | - | Equip the container crew

From `~/ansible-island-adventure`, install the bundled collection alongside the playbooks. Run `ansible-galaxy collection install --offline -p fieldkit/playbooks/collections fieldkit/vendor/containers-podman-1.16.3.tar.gz`, then `ansible-galaxy collection list -p fieldkit/playbooks/collections containers.podman`. Submit the installed version number. The warning about the default search path is expected because these playbooks use their adjacent `collections` directory.

## 3 | 10 | At the beach | 17 | Check in from the beach

In the VS Code terminal, run `ansible-inventory -i ~/lab_inventory/hosts --graph` to see your managed hosts. Run `ansible -i ~/lab_inventory/hosts all -m ansible.builtin.ping -o`. Look for **SUCCESS** on every host. Submit the value of the `ping` field they returned.

## 4 | 10 | At the beach | 17 | Query the controller from a playbook

1. In your assigned Showroom open **AAP**. Use the AAP username and password in the Showroom lesson **Logging into Automation Controller** (module 2.1).
2. Inside AAP, expand **Automation Execution**, right-click **Jobs** and choose **Copy Link Address**. If you opened AAP in its own browser tab, you can also copy that tab’s address. The base URL is the part starting with `https://` and ending at the hostname, before the next slash. The outer Showroom address points to the lab guide.
3. From your clone in the VS Code terminal run the command below. Paste the copied AAP link at the prompt and press Enter. The playbook accepts the full link, extracts its base URL and requests `/api/controller/v2/ping/`.

```bash
ansible-playbook fieldkit/playbooks/controller-version.yml
```

The last task prints the base URL, live controller version and HTTP status. Submit the three-digit HTTP status.

## 25 | 10 | At the beach | 3 | Hello, world!

Run your first Controller job. Open **Field guide → Your first Controller project** and follow step 1 to sync the public repository in your own AAP. Then open **Automation Execution → Templates → Create template → Create job template**.

Name it **Island Hello**, choose your seat’s managed inventory and the **Island Adventure** project, and select `fieldkit/playbooks/hello-world.yml`. Save, then click **Launch template** (rocket). When the job succeeds, open **Output** and find **Read the beach sign**. Submit the last word of its greeting.

## 26 | 20 | At the beach | 25 | Message in a bottle

You found a sealed bottle. Use `ansible-vault view` to read `fieldkit/data/message-in-a-bottle.txt` with the training password in `fieldkit/training/bottle-key.txt`. Keep the original file encrypted. Submit the sentence inside.

## 31 | 10 | At the beach | 25 | Find the lint violation

Use the seat's installed linter. Run `ansible-lint --offline fieldkit/playbooks/test-lint.yml`. Look for the rule concerning a fully qualified collection name. Submit the recommended module name in the `ansible.builtin` namespace.

## 32 | 30 | At the beach | 31 | Clean the ship's log

In VS Code, repair the module name in your own copy of `fieldkit/playbooks/test-lint.yml`. Run the same lint command again and confirm that it exits successfully. Run the corrected playbook with Navigator in stdout mode and with `--ee false`. Submit the sentence printed by the corrected task.

## 33 | 20 | At the beach | 25 | Filter the water

Run `fieldkit/playbooks/filter-water.yml` with Navigator in stdout mode and with `--ee false`. In the debug task, apply Ansible's Base64 decoding filter to the sample, then run the playbook again. Submit the decoded message, including its punctuation.

## 34 | 30 | At the beach | 26 | Open the shore chest

In the VS Code terminal, start in the directory that contains `fieldkit/`. The Vault password file in your clone unlocks the practice page. Copy this entire command as one line.

```bash
ansible-playbook -i ~/lab_inventory/hosts fieldkit/treasure-site.yml --vault-password-file fieldkit/training/treasure-key.txt
```

The treasure role selects the first member of your inventory’s `web` group, starts Apache and fetches the page over HTTP on that host. Submit the sentence printed by **Display the treasure**.

## 35 | 10 | At the beach | 3,24 | Inspect the execution image

In the VS Code terminal run `ansible-playbook fieldkit/playbooks/image.yml`. In the last task, **Show the full image reference and its short image name**, find the line beginning `Image name to submit =`. Submit only the text after the equals sign. For example, a full image reference of `registry.example.org/training/demo-ee:latest` has the short image name `demo-ee`.

## 36 | 10 | At the beach | 3 | Find the oasis

In VS Code run `ansible-inventory -i ~/lab_inventory/hosts --graph`. Find the group that contains the database records host. The graph prefixes each group with `@` and indents its member hosts below it. Submit the **group name**, omitting the `@` and colon. You will target this group when you muster the crew.

## 37 | 20 | At the beach | 25 | Sort the fruit

Open `fieldkit/playbooks/check-diff.yml`. Change the debug expression to show labels present in exactly one of the two baskets. Sort the result numerically and run the playbook. Submit the numbers in ascending order, separated by commas.

## 28 | 20 | Controller treasure hunt | 4,25 | Light the controller beacon

In **Automation Execution → Templates**, create **Island Beacon** using the inventory and project you used for **Island Hello**. Select `fieldkit/playbooks/treasure.yml`. Save and launch. The job runs inside the execution environment. Submit the initials printed in its output.

## 29 | 20 | Controller treasure hunt | 28 | Read the sealed dispatch

Under **Automation Execution → Infrastructure → Credentials**, create a credential named **Island Vault** with credential type **Vault** in your workshop organization. Enter the practice Vault password `AAP`. Create a job template **Island Dispatch Reader** with your project, managed inventory, `fieldkit/playbooks/secret.yml` and the new Vault credential. Launch it and submit the sentence in the job output.

## 30 | 30 | Controller treasure hunt | 29 | Raise the treasure chest

Create a managed job template **Island Treasure Chest** for `fieldkit/treasure-site.yml`. Select your seat’s managed inventory and attach both its **Machine** credential and **Island Vault**. Enable **Privilege Escalation**. Save and launch. In the job’s **Output**, find the task that reads the installed page on the first web host. Submit the sentence from **Display the treasure**.

## 101 | 10 | Coastal field station | 25 | Open the coastal station

Under **Automation Execution → Templates**, create a managed job template named **Island Station** for `fieldkit/station.yml`. Use your project, seat inventory and Machine credential as described in the field guide. Enable **Privilege Escalation**. Leave **Limit** and **Job Tags** empty, save and launch.

Open the output. Check the role installed Apache, published the chart and fetched the station greeting on **each** web host. You will use this station for the following cards. Submit the text from **Report the greeting**.

## 5 | 15 | Coastal field station | 101 | The French connection

In VS Code open `fieldkit/roles/station/templates/bonjour.txt.j2` and identify the filter that decodes the greeting. In Controller create a managed job template **Island Greetings** for `fieldkit/playbooks/greetings.yml`. Enable **Prompt on launch** for **Limit** and **Variables**.

Launch the template. For **Limit**, enter the name of one web host from your own inventory. For **Variables**, enter `message_name: bonjour`. Open the job output and confirm only your selected host served the decoded page. Submit the text after `Greeting =`.

## 6 | 30 | Coastal field station | 101 | Morse coding

Start the supplied radio receiver in a second terminal with `cd ~/ansible-island-adventure && python3 fieldkit/receiver.py`. Leave it running for both signal exercises. In `fieldkit/playbooks/signals.yml`, edit **Assemble the Morse message**. Split the recorded signal into codes, look up each code in the supplied `letters` dictionary, and join the results. Run `ansible-playbook -i ~/lab_inventory/hosts fieldkit/playbooks/signals.yml --tags morse -e signal=morse`. The play fetches the live station report and POSTs your translation. Submit the acknowledged word. Hint: Ansible’s `extract` filter can look up a list of keys.

## 7 | 30 | Coastal field station | 101 | Bottles on the grid

In `fieldkit/playbooks/signals.yml`, edit **Read the bottles in chart order**. Sort rows by increasing `coordinates.y` and columns by increasing `coordinates.x`, then join their characters. With your radio receiver running, execute `ansible-playbook -i ~/lab_inventory/hosts fieldkit/playbooks/signals.yml --tags bottles -e signal=bottles`. Submit the island name acknowledged by the receiver. Hint: Jinja sorts are stable, so sort the secondary key first. Stop the receiver when both signals are acknowledged.

## 8 | 10 | Coastal field station | 101 | Publish the runtime label

1. In VS Code open `fieldkit/data/shore.json`. Under `items`, find the record whose `kind` is `Template` and whose `metadata.name` is `native-java`. Its `annotations` object contains a key called `runtime`.
2. In Controller create a managed job template **Island Shore Assets** for `fieldkit/playbooks/shore-assets.yml`. Enable **Privilege Escalation** and **Prompt on launch** for **Job Tags** and **Variables**. Save it.
3. Launch it. Enter `runtime` in **Job Tags** and press Enter to select the tag. In **Variables** paste the following YAML, then launch the job.

```yaml
asset_name: native-java
annotation_key: runtime
```

In **Output**, follow the selected annotation through the file copy and HTTP request. Find **Read the published label**. Submit the value to the right of `runtime.txt =`.

## 10 | 20 | Coastal field station | 35 | Monkey business

Three rootless HTTP beacons should be running in VS Code. Run `ansible-playbook fieldkit/playbooks/replicas.yml --tags drill` once to create the rehearsal fault. In the same playbook, set `beacon_state` to the state that starts a stopped container. Run `ansible-playbook fieldkit/playbooks/replicas.yml --tags repair`. Identify the down replica from the inspection **before** repair. Check all three HTTP probes and repeat the repair to confirm `changed=0`. Submit the name of the replica you recovered.

## 11 | 20 | Coastal field station | 5 | Aloha!

Reuse **Island Greetings**. Launch with an empty **Limit** and set **Variables** to `message_name: aloha`. In **Output**, compare the two HTTP responses. Each includes the actual host’s inventory name before an equals sign. The play checks both responses against the station data. Submit the shared text after `Greeting =`.

## 12 | 15 | Coastal field station | 8 | Treasure map

Open `fieldkit/data/shore.json` and find the ConfigMap whose data contains the encoded map. Relaunch **Island Shore Assets** with **Job Tags** set to `map`. For **Variables**, set `asset_name` to that ConfigMap’s `metadata.name`. Launch and inspect **Decode the map from the selected ConfigMap**, followed by the HTTP read-back. Submit the text after `map.txt =`.

## 15 | 30 | Crew muster | 36,25 | Muster the crew

Create a managed Controller job template **Island Muster** for `fieldkit/playbooks/muster.yml`. Select your seat’s inventory and Machine credential, enable **Privilege Escalation** and **Prompt on launch** for **Job Tags**. Launch it with **Job Tags** and **Limit** both empty. This full run gathers facts for the `web` and `db` groups, creates the records directory and writes the manifest.

In **Show the records host, file and inventory roles**, find the database host’s name and the path `/var/tmp/island-adventure/muster.txt`. The file lives on that managed host. From your VS Code terminal, read the same file over Ansible:

```bash
ansible -i ~/lab_inventory/hosts db -m ansible.builtin.command -a 'cat /var/tmp/island-adventure/muster.txt'
```

Each row contains a host, its inventory role, distribution and major version. Submit the distinct role names in alphabetical order, separated by a comma. To run the same full play from your clone, use `ansible-playbook -i ~/lab_inventory/hosts fieldkit/playbooks/muster.yml`.

## 16 | 20 | Crew muster | 15 | Verify the ship's manifest

After a successful **full** muster, create a managed Controller job template **Island Manifest Check** for `fieldkit/playbooks/verify-muster.yml`. Select the same inventory and Machine credential. Leave **Limit** and **Job Tags** empty and launch.

The job reads `/var/tmp/island-adventure/muster.txt` on the database host, decodes it, checks the crew against your inventory and compares its SHA-256 checksum with the remote file’s checksum. In **Show the fingerprint and verification result**, submit the text after `Verification result =`. Your fingerprint is printed on the preceding line. To repeat the check from VS Code, run `ansible-playbook -i ~/lab_inventory/hosts fieldkit/playbooks/verify-muster.yml`.

## 18 | 25 | Coastal field station | 35 | Persistence pays off

Edit `reader_mount` in `fieldkit/playbooks/locker.yml`. Mount the same named volume used by the writer at the reader’s `/locker` path and keep its SELinux `:Z` suffix. Run `ansible-playbook fieldkit/playbooks/locker.yml`. The writer is removed before the reader starts. Submit the key the reader recovers. The play cleans up the volume and both containers.

## 19 | 20 | Navigation and rollout | 101 | Mapster peers

Create a managed Controller job template **Island Peers** for `fieldkit/playbooks/peers.yml`. Save it, then open the template’s **Survey** tab and add a required **Multiple Choice (single select)** question called **Which peers?**. Use `peer_state` as the answer variable. Enter `connected` and `disconnected` as choices on separate lines, save and enable the survey.

Launch the template and choose **connected**. The play reads the live station chart and counts only matching records. Submit the integer after `connected peers =`.

## 20 | 15 | Navigation and rollout | 19 | Scrambled islands

Take a puzzle break. Open `fieldkit/data/chart.json`, find the four single-letter `tiles`, and rearrange them to name a vessel. Submit the word.

## 21 | 20 | Navigation and rollout | 11 | Roll out the green beacon

Create a managed Controller job template **Island Rolling Release** for `fieldkit/playbooks/rollout.yml`. Enable **Privilege Escalation** and **Prompt on launch** for **Variables**. The play uses `batch_size` as Ansible’s `serial` value. Choose the size that updates one web host at a time and enter it as a YAML integer under that variable.

Launch. In **Output**, confirm that each host's HTTP health check completes before the next host begins. Launch with the same value again and check the recap shows `changed=0` for both hosts. Submit the release color and batch size separated by a slash, for example `blue/2`.

## 22 | 40 | Navigation and rollout | 21 | Recover the rejected release

Create a managed Controller job template **Island Recovery** for `fieldkit/playbooks/recover.yml`. Enable **Privilege Escalation** and launch. The candidate intentionally fails its HTTP content assertion on a practice page on the last web host. Expand that task and the **rescue** tasks to see how Ansible restores the known-good bytes.

Confirm the job succeeds, the recap reports `rescued=1` and the final HTTP check passes. Submit the complete `restored/…` result printed by **Report the recovered marker**.

## 100 | 10 | Crew muster | 15 | Check the RHEL fleet

Relaunch **Island Muster** with **Job Tags** set to `facts` and the **Limit** empty. Compare this job to the full muster in **Automation Execution → Jobs**. This tagged job only reports the live platforms. In **Report the live platform**, compare the OS family on every managed host. Submit the common **OS family** printed in parentheses.

## 38 | 35 | Rescue operations | 37 | Reconcile the relief manifest

The quartermaster needs a backorder list. Read the orders and delivery records in `fieldkit/data/relief.yml`. A delivery counts only after inspection releases it. Several shipments can contain the same cargo.

Edit `fieldkit/playbooks/relief.yml`. For each order, total the released crates of that cargo, subtract them from the order and suppress fully filled orders. Keep the remaining cargo names in alphabetical order. Run your playbook in the VS Code terminal. Submit the resulting `cargo=count` pairs, separated by commas. A pair looks like `lamps=2`.

## 39 | 40 | Rescue operations | 34 | Repair the beacon without drift

Create a managed Controller job template **Island Beacon Config** for `fieldkit/playbooks/beacon-config.yml`. Enable **Show Changes** (diff mode), **Privilege Escalation**, and **Prompt on launch** for **Job Type** and **Variables**. In VS Code inspect the supplied beacon template to see how it sorts and deduplicates the channel list.

1. Launch with **Job Type → Check** and **Variables** set to `channels: [7, 3, 7, 5]`. In **Output**, open **Render the radio configuration** and inspect its diff for the sorted channels. If you already installed that configuration, preview an extra channel such as `11` in **Check** to see a diff. Use the original list for both **Run** jobs below.
2. Launch with **Job Type → Run** and the same variables to install the file.
3. Launch **Run** with the same variables once more. Confirm the target host’s recap shows `changed=0`. Submit the 12-character SHA-256 prefix from **Show the installed fingerprint**.

## 40 | 30 | Rescue operations | 36 | Tune the lookout radios

Three radios inherit channel settings from different inventory levels. Inspect `fieldkit/radio/group_vars` and `fieldkit/radio/host_vars`. Predict the settings on **east**, **launch** and **west**.

Run `ansible-playbook -i fieldkit/radio/hosts.yml fieldkit/playbooks/radio.yml`. Run it again with `-e channel=9` and confirm the effect of an extra variable. Submit the original three channel numbers in the host order above, followed by a slash and the common override. Use the form `1,2,3/9`.

## 41 | 45 | Rescue operations | 28 | Pass the sailing orders

In your controller project, create two job templates that use your seat’s managed inventory. Use `fieldkit/playbooks/dispatch-plan.yml` for the planner and set the template variable `party_size: 5`. Use `fieldkit/playbooks/dispatch-sail.yml` for the launch. The planner publishes its selection with `set_stats`.

Create a **Workflow Job Template** in your workshop organization. In its visualizer, add the planner as the first node. Add the launch template as its successor with **On Success**. Save and run the workflow. Open the second job's output and submit its sailing ticket.

## 42 | 40 | Event-Driven Ansible | 25 | Catch the crossing window

Create the EDA project and tide activation using **Field guide → Event-Driven Ansible**. Choose `tide-watch.yml`, use the default decision environment and set the restart policy to **Never**. In the activation's variables, set the numeric lower bound to **3** and the numeric upper bound to **6** using the variable names in the rulebook.

Start the activation. The source sends nine samples and then finishes. In **Rule Audit**, open your activation's **Record a navigable tide** entries. Inspect the matching event's `i` field or the activation output. Which sample numbers passed the condition? Submit them in ascending order, separated by commas. A completed finite activation is the expected outcome.

## 43 | 50 | Event-Driven Ansible | 42,28 | Dispatch the harbor launch

Follow **Field guide → Send an authenticated storm report** to create your dispatch job, EDA launch credential, token-protected event stream and mapped activation. Send the three recorded reports with the supplied Ansible playbook. In **Rule Audit** identify the matching event. In **Automation Execution → Jobs**, open its dispatch job and inspect the event variables and successful output.

From your VS Code terminal independently read the receipt on the database host:

```bash
ansible -i ~/lab_inventory/hosts db -m ansible.builtin.command -a 'cat /var/tmp/island-adventure/dispatch.txt'
```

Submit the receipt and disable your storm activation.
