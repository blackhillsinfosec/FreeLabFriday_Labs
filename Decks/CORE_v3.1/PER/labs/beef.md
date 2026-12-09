## In this lab we will
- Start the BeEF framework
- Hook a victim browser using a JavaScript hook
- Explore what information BeEF collects automatically
- Execute basic browser-side commands from the attacker panel
- Understand what defenders should look for

---

## Step 1 - Review the BeEF configuration

Open a terminal on your Ubuntu machine and navigate to the BeEF directory.

<img width="48" height="52" alt="image" src="https://github.com/user-attachments/assets/fe596f48-cf89-47ef-b529-4d4f155cd0d5" />

```bash
cd ~/BnB/beef
```

Before starting BeEF for the first time, set your own password in the config file. The default credentials (`beef/beef`) are intentionally blocked on startup.

For this lab, we have already configured the credentials and built the Docker image for you.

Open the configuration file:

```bash
nano config.yaml
```

Locate the `credentials` section near the top of the file.

```yaml
credentials:
  user:   "beef"
  passwd: "BeefLab123!"
```

Identify the preconfigured username and password. You will need these credentials later to log in to the BeEF web interface.

<img width="331" height="76" alt="image" src="https://github.com/user-attachments/assets/9c33ba52-4b10-41d9-993e-6a4a6546c4c0" />

Exit the configuration file by pressing `Ctrl+X`.

> **NOTE**
>
> No changes to the configuration file are required. The Docker image has already been built with the preconfigured credentials.

---

## Step 2 - Start BeEF

```bash
sudo docker run -d --rm --name beef \
  -p 127.0.0.1:3000:3000 \
  beef
```

You will see output similar to:

<img width="556" height="81" alt="img1" src="https://github.com/user-attachments/assets/5ea66a06-4fcd-448f-82fd-7f395aa7ad04" />

---

## Step 3 - Log in to the attacker panel

Open a browser on Ubuntu (Firefox or Chromium) and go to:

```
http://127.0.0.1:3000/ui/panel
```

Log in with the credentials you set in Step 2

<img width="600" height="434" alt="image" src="https://github.com/user-attachments/assets/0bff9b8a-6f98-49e5-907f-756243f3a787" />


You will land on the BeEF dashboard. It has three main panels:
- **Left** - Hooked Browsers (none yet)
- **Center** - Commands and modules and Tabs + Module Results

---

## Step 4 - Hook a victim browser

BeEF ships with a built-in demo page that already has `hook.js` loaded.

Open a **new browser tab** (this simulates the victim's browser) and go to:

```
http://127.0.0.1:3000/demos/basic.html
```

You do not need to click anything. The moment the page loads, the browser is hooked.

Switch back to the BeEF panel tab

<img width="1274" height="471" alt="img2" src="https://github.com/user-attachments/assets/0043d577-f2cc-4756-9ffa-14c706e88086" />

Under **Hooked Browsers -> Online Browsers** you will now see an entry appear. Click on it

<img width="173" height="83" alt="img3" src="https://github.com/user-attachments/assets/adafa392-310a-4d87-8cc4-b50a2e9cf119" />

---

## Step 5 - Explore what BeEF collects automatically

Click on the hooked browser entry in the left panel. Look at the **Details** tab

<img width="1276" height="598" alt="img4" src="https://github.com/user-attachments/assets/0e046f2d-5ede-4f11-8bbe-6ea11d1d9fe3" />

BeEF automatically harvests:
- Browser name, version, and engine
- Operating system
- Screen resolution
- Installed plugins
- Whether cookies are enabled
- Whether Java is installed
- The page the hook was injected on

This happens with zero interaction from the victim. Simply loading the page is enough.

---

## Step 6 - Run your first command - Alert dialog

Click on the **Commands** tab in the center panel

<img width="655" height="337" alt="img5" src="https://github.com/user-attachments/assets/cecfde67-ddcb-4bb5-a477-4fe6c70fee9a" />

Expand **Browsers -> Hooked Domain -> Create Alert Dialog**

<img width="258" height="532" alt="2026-06-17_23-33" src="https://github.com/user-attachments/assets/be7980b7-26a5-4470-94c1-362765747806" />

In the module panel on the right, you will see a text field labelled **Alert Text**. Type:

```
You have been hooked by BeEF!
```

Click **Execute**.

Now switch to the victim browser, open another tab (the `http://127.0.0.1:3000/demos/basic.html` tab). You will see a JavaScript alert popup appear with your message

<img width="1400" height="579" alt="image" src="https://github.com/user-attachments/assets/30b511c1-945d-491b-89e5-f9f5ca50e410" />

This is how an attacker can execute arbitrary JavaScript in the victim browser

---

## Step 7 - Get browser geolocation

Expand **Host -> Get Geolocation(API)**

<img width="259" height="509" alt="2026-06-17_23-38" src="https://github.com/user-attachments/assets/2e316a1c-32d3-4066-8553-9e0561e4c3fb" />

Click **Execute**

Switch to the victim tab. The browser will show a permission prompt asking whether to share location. Click **Allow**

<img width="699" height="247" alt="2026-06-17_23-38" src="https://github.com/user-attachments/assets/f7a36e9a-cc28-44ea-b422-37c609b2599c" />

Back in BeEF under Command History, after a few seconds you will see the result with latitude and longitude coordinates

<img width="1171" height="398" alt="2026-06-17_23-41" src="https://github.com/user-attachments/assets/83cbf6ad-5862-47b6-8ec6-cf172e4ae322" />

> [!NOTE]
> In VM environments and remote desktop sessions (such as Guacamole), geolocation will return TIMEOUT because there is no physical GPS or location service available. This is expected. In a real attack scenario against a physical device, this would return actual coordinates

---

## Step 8 - Redirect the victim browser

Expand **Browsers -> Hooked Domain -> Redirect Browser (Standard)**

<img width="173" height="449" alt="img6" src="https://github.com/user-attachments/assets/81648c5b-22f5-47f2-983a-0e07dc164683" />

In the **Redirect URL** field enter:

```
https://beefproject.com
```

Click **Execute**.

Watch the victim tab. It will navigate to the BeEF project website automatically. The victim has no control over this - the attacker redirected them silently

<img width="1917" height="891" alt="image" src="https://github.com/user-attachments/assets/b1442a6c-2595-447b-bb3c-30490056aa94" />

---

## Step 9 - Run a port scan against the victim's local network

This module uses the victim's browser as a proxy to scan their internal network.

Expand **Network -> Port Scanner**.

Set the **Scan IP or Hostname** to `127.0.0.1` with a port range of common ports. Leave the defaults and click **Execute**

<img width="1280" height="563" alt="img7" src="https://github.com/user-attachments/assets/6555c416-bba9-43e0-8b15-2234065d7cd2" />

After a minute or two, the results will appear in Command History showing which ports responded on the victim's local machine (from the victim's own network perspective)

<img width="953" height="100" alt="img8" src="https://github.com/user-attachments/assets/72f926e4-e397-4016-8eb4-3b2975006a9d" />

This is significant because the victim's browser can reach internal addresses that the attacker cannot reach directly from the internet.

## Step 10 - Cleanup

Now that you have completed the lab, close the browser and shut down the Ubuntu VM.

```bash
sudo docker stop beef
```

---

[Back to Card's Main Page](/Decks/CORE_v3.1/PER/Malicious_Browser_Plugins.md)

---

> Created by Turcu-Stiolica Alexandru
