# Ansible Island Adventure field guide

Open the **workshop board** link from your facilitator. Select **Register**, enter the participant code and choose a username and password. Submit your answers on this board. For the exercises, open **your own Showroom**. Its **VS Code** tab is your workstation. Its **AAP** tab opens your Ansible Automation Platform. Use the AAP login from your Showroom lesson **Logging into Automation Controller** (module 2.1).

## Get your workshop files

1. In your Showroom select **VS Code**, then **Terminal → New Terminal**.
2. Copy and run the three lines below. They download the public workshop files into your home directory and take you into the folder where you’ll run the exercises.

```bash
cd ~
git clone https://github.com/agilleyrh/ansible-island-adventure.git
cd ansible-island-adventure
```

3. Run `ls fieldkit` to see your playbooks and practice data. Go back to the board and start the warm-ups. When you open a new terminal later, run `cd ~/ansible-island-adventure` to return to this folder.

## Find your managed hosts

Run `ansible-inventory -i ~/lab_inventory/hosts --graph` in VS Code. The `web` group contains the hosts that serve the island station. The `db` group contains the records host where the fleet manifest and dispatch receipt are written. To work with a remote file, target its group with Ansible. A terminal command such as `ls /var/tmp` by itself shows files on your VS Code workstation.

## Your first Controller project

1. **When you reach “Hello, world!”**, open your Showroom’s **AAP** tab. Under **Automation Execution → Projects**, choose **Create project**. Name it **Island Adventure**, select your workshop organization and choose **Git** as the source control type. Enter `https://github.com/agilleyrh/ansible-island-adventure.git` as the URL and `main` as the branch. Leave **Source Control Credential** empty. Under **Options** enable **Update revision on job launch** and use a cache timeout of `0`. Save and wait for a successful sync. This gives Controller its own copy of the playbooks.
2. **Create job templates as you reach the challenges.** Each Controller card tells you when to create a template, what to name it and which playbook to select. When a later card says **reuse** or **relaunch**, open the template you already created. Your first one will be **Island Hello**.

For a new job template, go to **Automation Execution → Templates → Create template → Create job template**. Choose the **Island Adventure** project and the inventory that lists your seat’s `web` and `db` groups (usually **Workshop Inventory**). For a **managed** job, also select the Machine credential for those hosts (usually **Workshop Credential**). You can confirm their names under **Infrastructure → Inventories** and **Infrastructure → Credentials**. Use the organization that owns that inventory. Enable **Privilege Escalation** on cards that ask for it.

**Prompt on launch** lets you change a field for one run. Save the template, click **Launch template**, enter the inputs from the card and launch. Open **Automation Execution → Jobs**, select your run and read its **Output**. VS Code edits stay in your clone. Controller reads the playbooks from Git, and the cards give you the tags, variables and surveys to control those jobs.

## Check which playbook revision ran

Use this check if a playbook is missing from the template picker, a job prints a different message than the card describes, or you are returning to a project you created earlier.

1. In your Showroom’s VS Code terminal, run `git ls-remote https://github.com/agilleyrh/ansible-island-adventure.git refs/heads/main`. The first column is the commit currently published for participants.
2. Open the playbook run under **Automation Execution → Jobs → Details**. Read **Playbook**, **Project** and **Revision**. Click that **Project** and check its **Source control URL**, **Source control branch** and **Source control revision**. Compare both revisions with the commit from step 1. A successful sync checks the source configured on that project.
3. If the project differs, edit it to use the public URL above and branch `main`. Save, click **Sync project** and wait for **Success**. Confirm **Source control revision** now matches. In **Templates**, select that project and the exact playbook named on the card. If a **Source control branch** override is shown on the template or launch form, leave it empty to inherit the project branch. Save and launch a **new** job. Its **Details → Revision** records what actually ran.

For the shore asset cards, the playbook picker must offer `fieldkit/playbooks/publish-shore-asset.yml`. In a successful run, **Details → Artifacts** shows the published filename and value. For a task result, open **Output**, use **Scroll last** and read the host’s `msg` under the task named on the card.

## Find your Controller base URL

Sign in inside your Showroom’s **AAP** tab. Expand **Automation Execution**, right-click the **Jobs** navigation link and choose **Copy Link Address**. The base URL starts with `https://` and ends at the hostname, before the next slash. If AAP is open in a separate browser tab, you can also copy its address. The “Query the controller from a playbook” prompt accepts the entire AAP link and prints the base URL it used.

## Event-Driven Ansible

1. When you reach **Catch the crossing window**, open **Automation Decisions → Projects**. Create **Island Adventure EDA** in your workshop organization. Use the same public Git URL and `main` branch as the Controller project. Leave the Git credential empty, keep TLS verification enabled and wait for a successful import.
2. Under **Automation Decisions → Rulebook Activations**, create **Island Adventure Tides** with your EDA project, `tide-watch.yml`, your workshop organization, the default decision environment and restart policy **Never**. Leave the optional AAP credential empty. Enter the following **Variables** and save with the activation enabled.

```yaml
lower_tide: 3
upper_tide: 6
```

The source finishes after nine events. Find your activation’s matching events in **Rule Audit**.

## Send an authenticated storm report

1. In **Automation Execution → Templates**, create a managed job template named **Island Adventure Dispatch** for `fieldkit/playbooks/storm-dispatch.yml`. Enable **Privilege Escalation** and **Prompt on launch** for **Variables**. Save it and note the exact name of the organization that owns its project.
2. In your VS Code clone, run `ansible-playbook fieldkit/playbooks/controller-version.yml`. In your Showroom’s **AAP** tab, right-click **Automation Execution → Jobs**, choose **Copy Link Address** and paste it at the playbook prompt. Under **Copy this Host for the EDA launch credential**, copy the entire URL inside the `msg` quotes. It starts with `https://`, contains your seat’s public AAP hostname and ends in `/api/controller/`. If your checkout only prints the base URL and HTTP status, copy that HTTPS base URL and append `/api/controller/`.
3. In **Automation Decisions → Infrastructure → Credentials**, create **Island Adventure Launch**. Choose **Red Hat Ansible Automation Platform** as its type and paste that URL into the **Host** field under **Type Details**. Enter your Showroom AAP username and password, keep TLS verification enabled and save.
4. In VS Code run `openssl rand -hex 24` once and save the value privately. In **Automation Decisions → Infrastructure → Credentials**, create **Island Adventure Token** of type **Token Event Stream**. Keep the authentication type at `token`, set **HTTP Header Key** to `X-Island-Token`, and paste the generated value into **Token**. You will use this same value when sending reports.
5. Under **Automation Decisions → Event Streams**, create **Island Adventure Reports** using that token credential. Leave test mode off and copy the generated **Event stream URL**. If it shows an internal hostname, replace that hostname with your seat’s public AAP hostname. Use `https://` and keep the entire generated stream path, including its trailing slash. Enter this URL at the sender prompt in step 7.
6. Create **Island Adventure Storm** with your EDA project, `storm-relay.yml`, your organization, the default decision environment, restart **Never** and the **Island Adventure Launch** credential. Map the source `station_reports` to **Island Adventure Reports**. In **Variables**, set `dispatch_template` to the exact Controller template name and `dispatch_organization` to the organization from step 1. Save, enable and wait for **Running**.
7. From your VS Code clone run `ansible-playbook -i localhost, fieldkit/playbooks/send-reports.yml`. The comma tells Ansible to run the sender on your VS Code workstation. Paste the public event stream URL from step 5. At the private token prompt, paste the same value you saved in step 4 and press Enter. The terminal hides what you type. Look for an HTTP success status beside each of the three reports and **All three reports were accepted.** Then open **Rule Audit** and **Automation Execution → Jobs** to find the harbor dispatch. Follow the card to read its receipt on the database host. Disable your storm activation when finished.

If the sender reports **HTTP 401 or 403**, open your event stream’s **Details** to see which credential it uses. Check the **HTTP Header Key** and use that credential’s **Token** value in the sender. If you have lost the original token, generate a replacement once, save it in the same credential, and use the replacement for your next run. For **HTTP 404 or 405**, recopy the event stream URL from step 5, including the final slash.

For repeat runs, you can save the URL and token once in your own VS Code seat. If you already have `~/.config/ansible-island-adventure/reports.json`, go straight to the sender command below. To create a private file, run these commands in your VS Code terminal.

```bash
install -d -m 700 ~/.config/ansible-island-adventure
touch ~/.config/ansible-island-adventure/reports.json
chmod 600 ~/.config/ansible-island-adventure/reports.json
```

In VS Code choose **File → Open File** and open that file. Replace the two example values below with the public event stream URL from step 5 and the **same token** you saved in step 4. Save the file.

```json
{
  "stream_url": "paste your full event stream URL here",
  "stream_token": "paste your existing token here"
}
```

Run the sender from your clone. It reads both values from the private file.

```bash
ansible-playbook -i localhost, fieldkit/playbooks/send-reports.yml -e @"$HOME/.config/ansible-island-adventure/reports.json"
```

If the activation log says **Invalid controller url.**, open the activation’s **Details** to find its attached AAP credential. Edit that credential, replace **Host** with the full URL from step 2 and save. Return to **Rulebook Activations**, restart the storm activation and wait for **Running** before sending reports. The `wss://` address in the container log is EDA’s worker connection.

The [optional bonus puzzles](https://github.com/agilleyrh/ansible-island-adventure/blob/main/workshop/bonuses.md) are available throughout the expedition.
