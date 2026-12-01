# Island Adventure challenges

Run commands from `~/ansible-island-adventure`. Submit each answer on the workshop board.

## 1 | 10 | Warm-up | - | Write your name in the sand

Open **Settings** on the game board. Choose a display name or nickname, save it and confirm it appears in your profile. You can use the email you registered with. Return to this card and submit `done`.

## 17 | 10 | Warm-up | - | Unlock the island

Your facilitator has the expedition word. Enter it to open the beach. See **Field guide** in the game menu for the seat setup and repository instructions.

## 23 | 10 | Warm-up | - | Read the module manual

In VS Code run `ansible-doc ansible.builtin.uri`. Under **OPTIONS**, find the Boolean option that returns the HTTP response body even when the request succeeds. Press `q` to close the manual. Submit the option name.

## 24 | 10 | Warm-up | - | Equip the container crew

In your VS Code terminal, install the bundled Podman collection in your workshop clone. **Monkey business** and **Persistence pays off** use its modules to manage containers and volumes.

```bash
cd ~/ansible-island-adventure
ansible-galaxy collection install --offline -p fieldkit/playbooks/collections fieldkit/vendor/containers-podman-1.16.3.tar.gz
ansible-galaxy collection list -p fieldkit/playbooks/collections containers.podman
```

In the section of the listing for `fieldkit/playbooks/collections/ansible_collections`, find the `containers.podman` row and submit its version. Ansible finds this collection beside the playbooks, even if Galaxy warns about the default search path. Repeat the install command if you start a new clone or switch Showroom seats.

## 3 | 10 | At the beach | 17 | Check in from the beach

In the VS Code terminal, run `ansible-inventory -i ~/lab_inventory/hosts --graph` to see your managed hosts. Run `ansible -i ~/lab_inventory/hosts all -m ansible.builtin.ping -o`. Look for **SUCCESS** on every host. Submit the value of the `ping` field they returned.

## 4 | 10 | At the beach | 17 | Query the controller from a playbook

1. In your assigned Showroom open **AAP**. Use the AAP username and password in the Showroom lesson **Logging into Automation Controller** (module 2.1).
2. Inside AAP, expand **Automation Execution**, right-click **Jobs** and choose **Copy Link Address**. If you opened AAP in its own browser tab, you can also copy that tab’s address. The base URL is the part starting with `https://` and ending at the hostname, before the next slash. The outer Showroom address points to the lab guide.
3. From your clone in the VS Code terminal run the command below. Paste the copied AAP link at the prompt and press Enter. The playbook accepts the full link, extracts its base URL and requests `/api/controller/v2/ping/`.

```bash
ansible-playbook fieldkit/playbooks/controller-version.yml
```

Under **Show the base URL, controller version and HTTP status**, read the `msg` and submit its three-digit HTTP status. The task **Copy this Host for the EDA launch credential** gives you the URL you will use in **Dispatch the harbor launch**.

## 25 | 10 | At the beach | 3 | Hello, world!

Run your first Controller job. Open **Field guide → Your first Controller project** and follow step 1 to sync the public repository in your own AAP. Then open **Automation Execution → Templates → Create template → Create job template**.

Name it **Island Hello**, choose your seat’s managed inventory and the **Island Adventure** project, and select `fieldkit/playbooks/hello-world.yml`. Save, then click **Launch template** (rocket). When the job succeeds, open its **Output** tab. Find **Read the beach sign** and look at the host result’s `msg`. Submit the last word of its greeting.

## 26 | 20 | At the beach | 25 | Message in a bottle

From your VS Code clone, use the practice password file to open the sealed bottle.

```bash
ansible-vault view --vault-password-file fieldkit/training/bottle-key.txt fieldkit/data/message-in-a-bottle.txt
```

Submit the sentence the command displays. The original file stays encrypted.

## 31 | 10 | At the beach | 25 | Find the lint violation

Use the seat's installed linter. Run `ansible-lint --offline fieldkit/playbooks/test-lint.yml`. Look for the rule concerning a fully qualified collection name. Submit the recommended module name in the `ansible.builtin` namespace.

## 32 | 30 | At the beach | 31 | Clean the ship's log

In VS Code, repair the module name in your own copy of `fieldkit/playbooks/test-lint.yml`. Save it and run both commands from your clone.

```bash
ansible-lint --offline fieldkit/playbooks/test-lint.yml
ansible-navigator run fieldkit/playbooks/test-lint.yml -m stdout --ee false
```

Confirm the linter succeeds. Submit the sentence in the `msg` field of **Print the entry**.

## 33 | 20 | At the beach | 25 | Filter the water

From your clone, run `ansible-navigator run fieldkit/playbooks/filter-water.yml -m stdout --ee false`. The first run prints an encoded sample. In the playbook’s **Examine the sample** task, apply Ansible’s Base64 decoding filter to `sample`. Save and repeat the same command. Submit the decoded `msg`, including its punctuation.

## 34 | 30 | At the beach | 26 | Open the shore chest

In the VS Code terminal, start in the directory that contains `fieldkit/`. The Vault password file in your clone unlocks the practice page. Copy this entire command as one line.

```bash
ansible-playbook -i ~/lab_inventory/hosts fieldkit/treasure-site.yml --vault-password-file fieldkit/training/treasure-key.txt
```

The treasure role selects the first member of your inventory’s `web` group, starts Apache and fetches the page over HTTP on that host. Submit the sentence printed by **Display the treasure**.

## 35 | 10 | At the beach | 3 | Inspect the execution image

From your workshop clone in VS Code, run the playbook as your regular workshop user. Ansible reads the images cached by Podman on that workstation.

```bash
ansible-playbook -i ~/lab_inventory/hosts fieldkit/playbooks/image.yml
```

In the last task, **Show the full image reference and its short image name**, find the line beginning `Image name to submit =`. Submit the text after the equals sign. For example, `registry.example.org/training/demo-ee:latest` would give the answer `demo-ee`.

## 36 | 10 | At the beach | 3 | Find the oasis

In VS Code run `ansible-inventory -i ~/lab_inventory/hosts --graph`. The two managed groups are the web stations and the database records group. Find the group with the records host as its only member. Submit that **group name**, omitting the leading `@` and trailing colon. You will use it to read the crew manifest.

## 37 | 20 | At the beach | 25 | Sort the fruit

In VS Code open `fieldkit/playbooks/check-diff.yml`. Change the expression in **List the fruit labels** to show labels present in exactly one of the two baskets, then sort the resulting numbers. Save and run `ansible-playbook fieldkit/playbooks/check-diff.yml`. Submit the numbers from the resulting list in ascending order, separated by commas.

## 28 | 20 | Controller treasure hunt | 4,25 | Light the controller beacon

In **Automation Execution → Templates**, create **Island Beacon** using the inventory and project you used for **Island Hello**. Select `fieldkit/playbooks/treasure.yml`. Save and launch. The job runs inside the execution environment. In **Output**, find **Reveal the initials on the beacon**. Submit the letters after `Beacon initials =`.

## 29 | 20 | Controller treasure hunt | 28 | Read the sealed dispatch

Under **Automation Execution → Infrastructure → Credentials**, create a credential named **Island Vault** with credential type **Vault** in your workshop organization. Enter the practice Vault password `AAP`. Create a job template **Island Dispatch Reader** with your project, managed inventory, `fieldkit/playbooks/secret.yml` and the new Vault credential. Launch it. In **Output → Read the dispatch aloud**, submit the sentence in `msg`.

## 30 | 30 | Controller treasure hunt | 29 | Raise the treasure chest

Create a managed job template **Island Treasure Chest** for `fieldkit/treasure-site.yml`. Select your seat’s managed inventory and attach both its **Machine** credential and **Island Vault**. Enable **Privilege Escalation**. Save and launch. In the job’s **Output**, find the task that reads the installed page on the first web host. Submit the sentence from **Display the treasure**.

## 101 | 10 | Coastal field station | 25 | Open the coastal station

Under **Automation Execution → Templates**, create a managed job template named **Island Station** for `fieldkit/station.yml`. Use your project, seat inventory and Machine credential as described in the field guide. Enable **Privilege Escalation**. Leave **Limit** and **Job Tags** empty, save and launch.

Open the output. Check the role installed Apache, published the chart and fetched the station greeting on **each** web host. You will use this station for the following cards. Submit the text from **Report the greeting**.

## 5 | 15 | Coastal field station | 101 | The French connection

In VS Code open `fieldkit/roles/station/templates/bonjour.txt.j2` and identify the filter that decodes the greeting. In Controller create a managed job template **Island Greetings** for `fieldkit/playbooks/greetings.yml`. Enable **Prompt on launch** for **Limit** and **Variables**.

Launch the template. For **Limit**, enter the name of one web host from your own inventory. For **Variables**, enter `message_name: bonjour`. Open the job output and confirm only your selected host served the decoded page. In **Report the HTTP response and greeting**, submit the text after `Greeting =`.

## 6 | 30 | Coastal field station | 101 | Morse coding

Start the supplied radio receiver in a second terminal with `cd ~/ansible-island-adventure && python3 fieldkit/receiver.py`. Wait for it to print its loopback address and leave it running while you send a signal. In `fieldkit/playbooks/signals.yml`, edit **Assemble the Morse message**. Split the recorded signal into codes, look up each code in the supplied `letters` dictionary, and join the results. Run `ansible-playbook -i ~/lab_inventory/hosts fieldkit/playbooks/signals.yml --tags morse -e signal=morse`. The play fetches the live station report and POSTs your translation. Submit the word from **Print the acknowledged message**. Ansible’s `extract` filter can look up a list of keys. Stop the receiver with Ctrl+C once both signal exercises are complete.

For the exact YAML edit, select **Show the completed Morse task** on the board. Confirming the unlock deducts **20 points** once. Solving this challenge earns 30 points.

## 7 | 30 | Coastal field station | 101 | Bottles on the grid

Use two VS Code terminals in your own Showroom. If the radio receiver from **Morse coding** is already running, keep using it. Otherwise start it in the second terminal with `cd ~/ansible-island-adventure && python3 fieldkit/receiver.py`. Wait for it to print its address.

In your first terminal, edit **Read the bottles in chart order** in `fieldkit/playbooks/signals.yml`. Order the bottles by increasing `coordinates.y` and then increasing `coordinates.x` within each row. Join their characters. Jinja sorts are stable, so apply the secondary sort first. Run `ansible-playbook -i ~/lab_inventory/hosts fieldkit/playbooks/signals.yml --tags bottles -e signal=bottles`. Submit the island name from **Print the acknowledged message**. Stop the receiver with Ctrl+C once both signal exercises are complete.

For the exact YAML edit, select **Show the completed bottle-sorting task** on the board. Confirming the unlock deducts **20 points** once. Solving this challenge earns 30 points.

## 8 | 10 | Coastal field station | 101 | Publish the runtime label

1. Complete **Open the coastal station**. In VS Code open `fieldkit/data/shore.json`. Find the `Template` named `native-java` and locate the `runtime` key in its `annotations`.
2. In **Automation Execution → Templates**, create or edit **Island Shore Assets**. Select your **Island Adventure** project, your seat’s managed inventory and its Machine credential. Choose the playbook **`fieldkit/playbooks/publish-shore-asset.yml`**. If that exact path is missing, follow **Field guide → Check which playbook revision ran** before continuing.
3. Set **Job Type** to **Run**, enable **Privilege Escalation**, and select **Prompt on launch** for **Job Tags** and **Variables**. Leave **Limit** empty and save. Launch the template. In **Job tags** type `runtime` and press Enter so it appears as a selected tag. Use the following YAML in **Variables**.

```yaml
asset_name: native-java
annotation_key: runtime
```

4. Click **Next**, confirm the tag and both variables on **Review**, then click **Finish**. When the job shows **Success**, open **Details → Artifacts**. Submit the value of `island_asset_value`. In **Output**, **Scroll last** takes you to **Read the published label**, where the same value follows `runtime.txt =`.

To read the published file independently from VS Code, run the following command and inspect the HTTP `content` on each web host.

```bash
ansible -i ~/lab_inventory/hosts web -m ansible.builtin.uri -a 'url=http://127.0.0.1/island-adventure/runtime.txt return_content=true'
```

## 10 | 20 | Coastal field station | 24,35 | Monkey business

Use the same VS Code clone where you installed the Podman collection in **Equip the container crew**. If you switched clones, repeat that card's offline install command here.

Run `ansible-playbook fieldkit/playbooks/replicas.yml --tags drill` once. It creates three rootless HTTP beacons and stops one for you to diagnose. In the same playbook, set `beacon_state` to the state that starts a stopped container. Run `ansible-playbook fieldkit/playbooks/replicas.yml --tags repair`. Identify the down replica from the inspection **before** repair in **Report the down replica names**. Check all three HTTP probes and repeat the repair to confirm `changed=0`. Submit the name of the replica you recovered.

## 11 | 20 | Coastal field station | 5 | Aloha!

Reuse **Island Greetings**. Launch with an empty **Limit** and set **Variables** to `message_name: aloha`. In **Output**, compare the two HTTP responses. Each includes the actual host’s inventory name before an equals sign. The play checks both responses against the station data. In **Report the HTTP response and greeting**, submit the shared text after `Greeting =`.

## 12 | 15 | Coastal field station | 8 | Treasure map

Return to the **Island Shore Assets** template you used for **Publish the runtime label**. In VS Code find the ConfigMap that contains an encoded `data.map` in `fieldkit/data/shore.json`. Launch a new job from **Templates**. Set **Job tags** to `map` only and press Enter. In **Variables**, set `asset_name` to the ConfigMap’s `metadata.name`. Click **Next**, review the inputs and click **Finish**.

After success, open **Details → Artifacts** and check `island_asset_file` is `map.txt`. Submit `island_asset_value`. You can also read the decoded text in **Output → Read the published label** after `map.txt =`.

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

## 18 | 25 | Coastal field station | 24,35 | Persistence pays off

Use the same VS Code clone where you installed the Podman collection in **Equip the container crew**. If you switched clones, repeat that card's offline install command here.

Edit `reader_mount` in `fieldkit/playbooks/locker.yml`. Mount the same named volume used by the writer at the reader’s `/locker` path and keep its SELinux `:Z` suffix. Run `ansible-playbook fieldkit/playbooks/locker.yml`. The writer is removed before the reader starts. Submit the key the reader recovers. The play cleans up the volume and both containers.

## 19 | 20 | Navigation and rollout | 101 | Mapster peers

Create a managed Controller job template **Island Peers** for `fieldkit/playbooks/peers.yml`. Save it, then open the template’s **Survey** tab and add a required **Multiple Choice (single select)** question called **Which peers?**. Use `peer_state` as the answer variable. Enter `connected` and `disconnected` as choices on separate lines, save and enable the survey.

Launch the template and choose **connected**. The play reads the live station chart and counts only matching records. In **Output → Report matching peers**, submit the integer after `connected peers =`.

## 20 | 15 | Navigation and rollout | 19 | Scrambled islands

Take a puzzle break. Open `fieldkit/data/chart.json`, find the four single-letter `tiles`, and rearrange them to name a vessel. Submit the word.

## 21 | 20 | Navigation and rollout | 11 | Roll out the green beacon

Create a managed Controller job template **Island Rolling Release** for `fieldkit/playbooks/rollout.yml`. Enable **Privilege Escalation** and **Prompt on launch** for **Variables**. The play uses `batch_size` as Ansible’s `serial` value. Choose the size that updates one web host at a time and enter it as a YAML integer under that variable.

Click **Next**, review the variable and click **Finish**. In **Output → Report the deployed release**, read the color and batch size. Confirm that each host's HTTP health check completes before the next host begins. Launch with the same value again and check the recap shows `changed=0` for both hosts. Submit the release color and batch size separated by a slash, for example `blue/2`.

## 22 | 40 | Navigation and rollout | 21 | Recover the rejected release

Create a managed Controller job template **Island Recovery** for `fieldkit/playbooks/recover.yml`. Enable **Privilege Escalation** and launch. The candidate intentionally fails its HTTP content assertion on a practice page on the last web host. Expand that task and the **rescue** tasks to see how Ansible restores the known-good bytes.

Confirm the job succeeds, the recap reports `rescued=1` and the final HTTP check passes. Submit the complete `restored/…` result printed by **Report the recovered marker**.

## 100 | 10 | Crew muster | 15 | Check the RHEL fleet

Relaunch **Island Muster** with **Job Tags** set to `facts` and the **Limit** empty. Compare this job to the full muster in **Automation Execution → Jobs**. This tagged job only reports the live platforms. In **Report the live platform**, compare the OS family on every managed host. Submit the common **OS family** printed in parentheses.

## 38 | 35 | Rescue operations | 37 | Reconcile the relief manifest

The quartermaster needs a backorder list. Read the orders and delivery records in `fieldkit/data/relief.yml`. A delivery counts only after inspection releases it. Several shipments can contain the same cargo.

Edit `fieldkit/playbooks/relief.yml`. For each order, total the released crates of that cargo, subtract them from the order and suppress fully filled orders. Keep the remaining cargo names in alphabetical order. Save your changes and run `ansible-playbook fieldkit/playbooks/relief.yml` from your clone. Read the `msg` values from **Report remaining orders**. Submit the resulting `cargo=count` pairs, separated by commas. A pair looks like `lamps=2`.

## 39 | 40 | Rescue operations | 34 | Repair the beacon without drift

Create a managed Controller job template **Island Beacon Config** for `fieldkit/playbooks/beacon-config.yml`. Enable **Show Changes** (diff mode), **Privilege Escalation**, and **Prompt on launch** for **Job Type** and **Variables**. In VS Code inspect the supplied beacon template to see how it sorts and deduplicates the channel list.

1. Launch with **Job Type → Check** and **Variables** set to `channels: [7, 3, 7, 5]`. In **Output**, open **Render the radio configuration** and inspect its diff for the sorted channels. If you already installed that configuration, preview an extra channel such as `11` in **Check** to see a diff. Use the original list for both **Run** jobs below.
2. Launch with **Job Type → Run** and the same variables to install the file.
3. Launch **Run** with the same variables once more. Confirm the target host’s recap shows `changed=0`. Submit the 12-character SHA-256 prefix from **Show the installed fingerprint**.

## 40 | 30 | Rescue operations | 36 | Tune the lookout radios

Three radios inherit channel settings from different inventory levels. Inspect `fieldkit/radio/hosts.yml`, `fieldkit/radio/group_vars` and `fieldkit/radio/host_vars`. Predict the channels for **east**, **west** and **launch**, in that order.

Run the playbook twice in your VS Code terminal.

```bash
ansible-playbook -i fieldkit/radio/hosts.yml fieldkit/playbooks/radio.yml
ansible-playbook -i fieldkit/radio/hosts.yml fieldkit/playbooks/radio.yml -e channel=9
```

In the first run, find **Report the channels in submission order** and copy the three numbers after `east, west, launch =`. If your checkout prints only individual host messages, read them in that same order. In the second run, check that all three radios use the same channel.

Submit the first run's three numbers, then a slash and the second run's shared channel once. For example, if the first run showed `2,5,8` and the second showed `9,9,9`, you would submit `2,5,8/9`.

## 41 | 45 | Rescue operations | 28 | Pass the sailing orders

In your controller project, create two job templates that use your seat’s managed inventory. Use `fieldkit/playbooks/dispatch-plan.yml` for the planner and set the template variable `party_size: 5`. Use `fieldkit/playbooks/dispatch-sail.yml` for the launch. The planner publishes its selection with `set_stats`.

Create a **Workflow Job Template** in your workshop organization. In its visualizer, add the planner as the first node. Add the launch template as its successor with **On Success**. Save and run the workflow. Open the workflow’s second job, then **Output → Issue the sailing ticket**. Submit the value after `Sailing ticket =`.

## 42 | 40 | Event-Driven Ansible | 25 | Catch the crossing window

Create the EDA project and tide activation using **Field guide → Event-Driven Ansible**. Choose `tide-watch.yml`, use the default decision environment and set the restart policy to **Never**. In the activation's variables, set the numeric lower bound to **3** and the numeric upper bound to **6** using the variable names in the rulebook.

Start the activation. The source sends nine samples and then finishes. In **Rule Audit**, open your activation's **Record a navigable tide** entries. Inspect the matching event's `i` field or the activation output. Which sample numbers passed the condition? Submit them in ascending order, separated by commas. A completed finite activation is the expected outcome.

## 43 | 50 | Event-Driven Ansible | 42,28 | Dispatch the harbor launch

Follow **Field guide → Send an authenticated storm report** to create your dispatch job, EDA launch credential, token-protected event stream and mapped activation. For the launch credential’s **Host**, use the full HTTPS URL printed by **Copy this Host for the EDA launch credential**. It ends in `/api/controller/`.

Wait for the storm activation to show **Running**. From your VS Code clone run `ansible-playbook -i localhost, fieldkit/playbooks/send-reports.yml` with the public event stream URL and the token saved on its **Token Event Stream** credential. After **All three reports were accepted**, find the matching event in **Rule Audit**. In **Automation Execution → Jobs**, open its dispatch job and inspect the event variables and **Output → Report the dispatch**.

From your VS Code terminal independently read the receipt on the database host:

```bash
ansible -i ~/lab_inventory/hosts db -m ansible.builtin.command -a 'cat /var/tmp/island-adventure/dispatch.txt'
```

Submit the receipt and disable your storm activation.
