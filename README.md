# Upgraded-P1S-Screen

# Upgraded P1S Screen

Turn an old phone, iPod or tablet into an X1C-style touchscreen for your Bambu Lab P1S.

A small server runs on a computer at home and talks to your printer. Any device with a web browser connects to it and becomes the screen: live temps, controls, AMS, camera, SD card files, print history and stats.

Works with a Mac, Windows PC, Linux machine or Raspberry Pi as the server, and iPhone, iPod, iPad or Android as the screen.

---

## Contents

1. [What you need](#what-you-need)
2. [Set up the server](#set-up-the-server)
   - [Mac](#mac)
   - [Windows](#windows)
   - [Linux / Raspberry Pi](#linux--raspberry-pi)
3. [Log in and connect the printer](#log-in-and-connect-the-printer)
4. [Set up the screen](#set-up-the-screen)
   - [iPhone, iPod or iPad](#iphone-ipod-or-ipad)
   - [Android](#android)
5. [Downgrade the printer firmware](#downgrade-the-printer-firmware)
6. [Updating](#updating)
7. [Troubleshooting](#troubleshooting)

---

## What you need

- A Bambu Lab P1S, bound to your Bambu account
- A computer that stays on at home to run the server
- A device to use as the screen (old phones and iPods are perfect; it was built on an iPod Touch 6 running iOS 12)
- Everything connected to the same Wi-Fi network

---

## Set up the server

Pick your computer below and follow it from top to bottom.

---

### Mac

**1. Install Node.js**

Download the **LTS** installer from [nodejs.org](https://nodejs.org) and run it.

Open **Terminal** (press `Cmd + Space`, type Terminal) and check it worked:

```
node -v
```

You should see a version number, 18 or higher.

**2. Download the project**

Click the green **Code** button on this page, then **Download ZIP**. Unzip it, rename the folder to `upgraded-p1s-screen` and move it into your home folder (`/Users/yourname`).

> Don't leave it in Downloads, Desktop or Documents. macOS blocks background apps from reading those folders, and step 5 will fail with "operation not permitted".

**3. Install and test**

```
cd ~/upgraded-p1s-screen
npm install
npm start
```

You should see `Bambu Dashboard running at http://localhost:3000`. If macOS asks whether to allow incoming connections for `node`, click **Allow**.

Press `Ctrl + C` to stop it.

**4. Find your Mac's IP address**

System Settings → Wi-Fi → **Details** next to your network. Write down the IP address (something like `192.168.1.25`).

**5. Keep it running in the background**

```
sudo npm install -g pm2
cd ~/upgraded-p1s-screen
pm2 start server.js --name dashboard
pm2 save
```

You can close Terminal now and it keeps running.

**6. Start it automatically on boot**

```
pm2 startup
```

It prints a command starting with `sudo env PATH=...`. Copy that whole line, paste it back into Terminal and press Enter. Then:

```
pm2 save
```

**7. Stop the Mac sleeping**

System Settings → Energy (or Battery → Options on a MacBook) → turn on **Prevent automatic sleeping when the display is off**. A MacBook needs to stay plugged in.

**8. Lock the IP address**

System Settings → Wi-Fi → Details → TCP/IP → set **Configure IPv4** to **Using DHCP with manual address** and type in the IP from step 4.

Done. Skip to [Log in and connect the printer](#log-in-and-connect-the-printer).

---

### Windows

**1. Install Node.js**

Download the **LTS** installer from [nodejs.org](https://nodejs.org) and run it with the default options.

Open **Command Prompt** (press the Windows key, type cmd) and check it worked:

```
node -v
```

You should see a version number, 18 or higher.

**2. Download the project**

Click the green **Code** button on this page, then **Download ZIP**. Right-click the zip, **Extract All**, rename the folder to `upgraded-p1s-screen` and move it to `C:\Users\yourname\`.

**3. Install and test**

```
cd %USERPROFILE%\upgraded-p1s-screen
npm install
npm start
```

You should see `Bambu Dashboard running at http://localhost:3000`.

When Windows Firewall pops up asking about Node.js, tick **Private networks** and click **Allow access**. If you miss it, other devices won't be able to connect. You can fix it later under Windows Security → Firewall → Allow an app through firewall → Node.js.

Press `Ctrl + C` to stop it.

**4. Find your PC's IP address**

```
ipconfig
```

Look for **IPv4 Address** under your Wi-Fi or Ethernet adapter (something like `192.168.1.25`).

**5. Keep it running in the background**

```
npm install -g pm2 pm2-windows-startup
cd %USERPROFILE%\upgraded-p1s-screen
pm2 start server.js --name dashboard
pm2 save
```

**6. Start it automatically on boot**

```
pm2-startup install
pm2 save
```

**7. Stop the PC sleeping**

Settings → System → Power → set **Sleep** to **Never** when plugged in.

**8. Lock the IP address**

The easiest way is in your router: find **DHCP reservation** (sometimes called Static lease or Address reservation) and lock your PC to the IP from step 4.

Done. Skip to [Log in and connect the printer](#log-in-and-connect-the-printer).

---

### Linux / Raspberry Pi

A Raspberry Pi is the best option if you want something that's always on and uses almost no power. Any Pi 3 or newer is plenty.

**1. Install Node.js**

On Debian, Ubuntu or Raspberry Pi OS:

```
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs git
node -v
```

You should see a version number, 18 or higher.

**2. Download the project**

```
cd ~
git clone https://github.com/YOUR-USERNAME/upgraded-p1s-screen.git
```

**3. Install and test**

```
cd ~/upgraded-p1s-screen
npm install
npm start
```

You should see `Bambu Dashboard running at http://localhost:3000`. Press `Ctrl + C` to stop it.

If you use a firewall like `ufw`, open the port:

```
sudo ufw allow 3000/tcp
```

**4. Find your IP address**

```
hostname -I
```

The first address is the one you want (something like `192.168.1.25`).

**5. Keep it running in the background**

```
sudo npm install -g pm2
cd ~/upgraded-p1s-screen
pm2 start server.js --name dashboard
pm2 save
```

**6. Start it automatically on boot**

```
pm2 startup
```

Copy the `sudo env PATH=...` line it prints, run it, then:

```
pm2 save
```

**7. Lock the IP address**

Set a DHCP reservation for the device in your router.

Done.

---

### Checking it's running (all systems)

```
pm2 status
```

The **↺** column is the restart count. It should stay at 0. Other useful commands:

```
pm2 logs dashboard        see what it's doing
pm2 restart dashboard     restart after updating
pm2 stop dashboard        turn it off
```

---

## Log in and connect the printer

**1.** On any device on your Wi-Fi, open a browser and go to:

```
http://YOUR-COMPUTER-IP:3000
```

Use `http://`, not `https://`.

**2.** Log in with your Bambu account email and password. If you have two-factor turned on, enter the code Bambu emails you.

**3.** Wait 10 to 20 seconds. Your serial number and access code are pulled from your account, and the printer's local IP is detected automatically. Temperatures should appear on the Home screen.

**4.** Check the camera and SD card are connected. Go to **Settings → LAN Only** and make sure **IP** and **Access Code** are filled in. If either is blank, tap it and enter it. You'll find both on the printer under Settings → Network (WLAN).

Back on Home, the camera tile should now show a picture.

> Want to look around before connecting a printer? Tap **Skip** on the login page.

---

## Set up the screen

### iPhone, iPod or iPad

1. Open **Safari** (it has to be Safari for this to work) and go to `http://YOUR-COMPUTER-IP:3000`
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**
3. Open it from the new **P1S Screen** icon. It runs full screen with no browser bars.
4. Turn the device sideways. It's designed for landscape.
5. Settings → Display & Brightness → **Auto-Lock** → **Never**, and keep it plugged in

Works back to iOS 12, so an iPod Touch 6, iPhone 5s or iPhone 6 is fine.

To stop people leaving the app, turn on **Guided Access** (Settings → Accessibility → Guided Access), open the dashboard and triple-click the home or side button.

### Android

1. Open **Chrome** and go to `http://YOUR-COMPUTER-IP:3000`
2. Tap the **⋮** menu, then **Add to Home screen**, then **Add**
3. Open it from the new icon and turn the device sideways
4. Settings → Display → **Screen timeout** → set it as long as possible, and keep it plugged in. Some phones also have **Stay awake while charging** in Developer options, which keeps the screen on forever.

Because the dashboard runs over plain `http` on your home network, Chrome may open the shortcut with its address bar still showing. Two ways to get true full screen:

- **Fully Kiosk Browser** (free on the Play Store): set the start URL to your dashboard address and turn on fullscreen mode. It also handles keeping the screen awake and relaunching after a reboot. This is the best option for a dedicated screen.
- **Chrome flag:** go to `chrome://flags`, search for **Insecure origins treated as secure**, enter `http://YOUR-COMPUTER-IP:3000`, enable it and restart Chrome. Then remove the old shortcut and add it again.

Any Android from about version 7 onwards works.

---

## Downgrade the printer firmware

**Read this if the dashboard shows your printer but the buttons don't do anything.**

In P1 firmware **01.08.02.00**, Bambu added **Authorization Control**. Once it's on, the printer ignores commands from anything that isn't Bambu Studio, Bambu Handy or Bambu Connect. Monitoring, the camera, files and history all still work, but temperature, fans, movement, AMS and print controls won't.

The fix is to roll back to **01.08.01.00**, the last version without it.

### Check your current version

In Bambu Handy: select your printer, tap the settings (gear) icon, then **Firmware**.
On the printer: **Settings → Firmware**.

If it's **01.08.01.00 or lower**, you don't need to do anything.

### Option A: Bambu Handy (easiest, no printer screen needed)

1. Open **Bambu Handy** on your phone and select your P1S
2. Tap the settings (gear) icon in the top right, then **Firmware**
3. Tap the current version number to see older versions
4. Pick the next version down and install it
5. Wait for the printer to finish and restart (about 5 to 10 minutes; don't turn it off)
6. Repeat until **01.08.01.00** is installed

Handy often only lets you go down one or two versions at a time, so you may need to do this a few times. For example 01.10.x → 01.09.x → 01.08.01.00. The AMS firmware is updated to match automatically.

Menu names move around between app versions. If you can't find it, look for anything labelled Firmware, Version or Update under the printer's settings.

### Option B: SD card (if Handy won't offer the version)

1. On a computer, search for **Bambu Lab P1 firmware release history**. It's on Bambu Lab's official wiki.
2. Find **01.08.01.00** and download the offline update file. Don't unzip it unless the page says to.
3. Copy the file to the root of the printer's microSD card (not inside a folder)
4. Put the card back in the printer
5. On the printer: **Settings → Firmware** and choose the file from the SD card
6. Wait for it to finish and restart

### After downgrading

- Restart the dashboard (`pm2 restart dashboard`) and the buttons should work
- Bambu Handy and Studio will nag you to update. **Ignore it.** Updating turns Authorization Control back on.
- Turn off automatic updates in Handy if you see the option

> Downgrading firmware is something you do at your own risk. Don't turn the printer off during an update.

---

## Updating

Download the new version and copy its files over the top of your existing folder. Your login and settings are kept, since they're stored in files that aren't part of the download.

Then run:

```
cd ~/upgraded-p1s-screen
npm install
pm2 restart dashboard
```

On Windows, use `cd %USERPROFILE%\upgraded-p1s-screen` for the first line.

If you used git:

```
cd ~/upgraded-p1s-screen
git pull
npm install
pm2 restart dashboard
```

---

## Troubleshooting

**The page won't open on the screen device**
- Check both devices are on the same Wi-Fi (not a guest network)
- Check the computer's IP hasn't changed, and that you typed `http://` not `https://`
- Run `pm2 status` and make sure the dashboard is **online**
- Windows: make sure Node.js is allowed through the firewall on private networks

**Logged in, but no temperatures**
Run `pm2 logs dashboard`. You should see your printer listed, then `Receiving data from printer.` If it says no data, check the printer is on and connected to Wi-Fi. Logging out and back in re-fetches the serial number.

**Buttons don't do anything**
Firmware. See [Downgrade the printer firmware](#downgrade-the-printer-firmware). The logs will show `Printer rejected "<command>"` when this is the problem.

**Camera or SD card won't load**
Check **Settings → LAN Only** has the right IP and access code. The computer running the server has to be on the same network as the printer.

**SD card shows nothing**
Prints sent from Bambu Studio are saved in `/cache`. The dashboard checks there, `/model` and the root folder. Try reseating the card.

**pm2 restart count keeps going up**
Run `pm2 logs dashboard --lines 30` to see the error.

On a Mac, `operation not permitted` means the folder is somewhere macOS protects. Move it to your home folder:

```
pm2 delete dashboard
mv ~/Downloads/upgraded-p1s-screen ~/upgraded-p1s-screen
cd ~/upgraded-p1s-screen
pm2 start server.js --name dashboard
pm2 save
```

`EADDRINUSE` means something else is already using port 3000. Usually it's a copy of the dashboard you left running in another Terminal window. Close it and run `pm2 restart dashboard`.

**`sudo npm install -g pm2` fails on Mac or Linux with EACCES**
Make sure you included `sudo` at the start.

**Layout looks wrong**
It's designed for a 568×320 screen in landscape (iPod Touch, iPhone SE, iPhone 5s). Larger screens work but it was tuned for that size. Open an issue with a screenshot if anything's broken.

---

## Your data

Your login token and printer details are saved in these files on the computer running the server. They're never sent anywhere except to Bambu, and they're in `.gitignore` so they won't be uploaded if you push your own copy.

| File | What's in it |
|---|---|
| `bambu-token.json` | Your Bambu login token |
| `printer-config.json` | Printer serial, IP and access code |
| `thumb-cache/` | Saved file thumbnails |

To log out completely, delete `bambu-token.json` and `printer-config.json`, then run `pm2 restart dashboard`.

---

Not affiliated with Bambu Lab. Don't leave a print unattended just because a dashboard says it's fine.
