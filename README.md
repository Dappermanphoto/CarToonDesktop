# <img width="1438" height="742" alt="overview" src="https://github.com/user-attachments/assets/0ad60ea7-d7e7-4749-843b-99c2bb7d8e52" />
<img width="1438" height="742" alt="map" src="https://github.com/user-attachments/assets/5c1d28bf-5fdb-4b2a-b9cd-cb1a796ca736" />
<img width="1438" height="742" alt="live" src="https://github.com/user-attachments/assets/59193569-61bb-4a7a-a72d-5d4cad0572a2" />
<img width="1438" height="742" alt="graphs" src="https://github.com/user-attachments/assets/5ad8fdcb-a547-47db-afc2-a0b0b995f7f0" />
<img width="1438" height="742" alt="gauges" src="https://github.com/user-attachments/assets/b813ac3e-3846-444c-a90c-24853b8c8148" />
CarToon Desktop

See your drives on a big screen. CarToon Desktop is the Windows companion to
[CarToon](https://github.com/Dappermanphoto/CarToon). It opens the drive logs CarToon records and shows
the whole drive as trip numbers, graphs, gauges and a route map. It can also read the car live over
Bluetooth, without the phone.

![The Live page: a speedometer, a tachometer and a tile for every sensor](docs/screenshots/live.png)

## Download

1. Get `CarToonDesktop-v0.3.1.zip` from [Releases](https://github.com/Dappermanphoto/CarToonDesktop/releases/latest).
2. Unzip it anywhere and double-click `CarToonDesktop.exe`. Keep the files in that folder together.

There is nothing to install. It needs Windows 10 or 11 (64-bit), and it is about 16 MB to download.

The app is not code-signed, so the first time you run it Windows may show "Windows protected your PC".
Choose **More info**, then **Run anyway**.

It opens with a made-up sample drive, so you can look around before you have a drive of your own.

## What it does

| Overview | Graphs |
|---|---|
| ![Overview page](docs/screenshots/overview.png) | ![Graphs page](docs/screenshots/graphs.png) |
| **Gauges** | **Map** |
| ![Gauges page](docs/screenshots/gauges.png) | ![Map page](docs/screenshots/map.png) |

- **Overview**: drive time, distance, speeds, estimated fuel economy, idling, hottest temperatures, and
  a list of moments worth a look (hard braking, running hot, weak charging, knock, adapter drop-outs).
- **Graphs**: up to 8 sensors against time. Scroll to zoom, drag to slide, click to move through the drive.
- **Gauges**: the same sensors as dials. Press Play and they move the way they did on the road.
- **Map**: the route the drive took, with a dot that follows the replay. Needs a log with GPS
  (CarToon 2.6.4 or newer).
- **Live**: the car, right now, straight from the OBD adapter.

The screenshots show the built-in sample drive and demo truck.

## Open your own drives

1. In CarToon on your phone, share a drive (a `.csv` file) to OneDrive, Google Drive or Dropbox.
2. In CarToon Desktop, press **Open drives**, or drag the files onto the window.

To skip step 2 from then on, press **Watch folder** once and pick the folder your drives sync to. New
drives then appear by themselves.

## Live: read the car from the PC

1. Plug the OBD adapter into the car and turn the key on.
2. Close CarToon on the phone. The adapter talks to one device at a time.
3. On the Live page, press **Find adapters** and click yours.

Each live drive is saved as a normal CarToon drive log in `Documents\CarToon Desktop\Drives`. If the
Bluetooth link drops, the app reconnects by itself and carries on in the same drive.

- It works with Bluetooth LE adapters, such as the Vgate iCar Pro BLE 4.0. Older adapters that pair in
  Windows Settings and get a COM port are not supported yet.
- Pick **2001 S-10** for the extra readings that truck's engine computer has (transmission temperature,
  knock retard, misfire counts). **Any car** reads the standard OBD-II sensors.
- No adapter? **Try the demo truck** runs the whole Live page from a pretend S-10.

Live is new and has had little testing on real adapters so far. If yours will not connect, open an
issue and attach the newest file from `Documents\CarToon Desktop\Adapter logs`. It lists what was sent
to the adapter and what came back, and it never contains the adapter's Bluetooth address.

## Good to know

- A drive log with GPS shows where you drove, including where the drive starts and ends. Think before
  sharing one.
- The app only goes online for the street map on the Map page, which comes from OpenStreetMap. Switch
  **Street map** off and it stays offline.
- Keys: Space plays and pauses, Left and Right step through the drive, 1 to 5 switch pages.

## Build it yourself

Double-click **1 - Install .NET SDK (run once).bat**, then **Run CarToon Desktop.bat**.
**Build EXE.bat** makes the zip. The [guide](docs/Guide.md) has the details, every page explained and
the log format.

## Credits

Made by @SlowCD7. Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
Built with [Avalonia](https://avaloniaui.net/) and .NET.
