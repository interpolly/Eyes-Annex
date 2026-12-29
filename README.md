# Eyes • Annex

**[Download for Windows x64](https://github.com/interpolly/Eyes-Annex/releases/latest)** · [What changed](CHANGELOG.md) · [Screenshots](#screenshots) · [Controls](#controls) · [Report a bug](https://github.com/interpolly/Eyes-Annex/issues)

![Annex title card with a sliver of light between two wooden doors](screenshots/annex.png)

You hear a heartbeat behind a closed door. The last bag is on the other side. Do you throw a bottle down the hall, slip into a locker, or risk a look through your pursuer’s eyes?

**Annex** is an unofficial single-player horror mod inspired by *Eyes* 2.2. Choose a building and a pursuer, collect enough bags, then make it back to the exit. In **DEAD!**, you must enter all three buildings on one snowbound estate before you can collect your 100th bag.

## Play

1. Open [Releases](https://github.com/interpolly/Eyes-Annex/releases/latest) and download **`Eyes-Annex-Win64-b0ba891.zip`** under **Assets**. GitHub’s automatic source archives contain the guide, changelog and screenshots.
2. Use **Extract All** to unpack the entire ZIP into a new folder you can write to. Keep the files together.
3. Open **`Eyes-Annex`** and run **`Annex6.exe`**. For a first run, try **Mansion** with **Krasue** on **Normal**.

<details>
<summary>Verify your download (optional)</summary>

In PowerShell, run the following command in your download folder.

```powershell
Get-FileHash .\Eyes-Annex-Win64-b0ba891.zip -Algorithm SHA256
```

The SHA-256 value for build `b0ba891` is `cd38ce8b0ab9fa902fa21cea2116b278dd340be5870f2f27d204cd771e566223`.

</details>

The game runs offline on 64-bit Windows using Direct3D 11. No installer or Unity Editor is needed. Allow about 3 GB of free space for the download and extracted game. The menus are in English. Some journal entries and the opening notice are in Russian.

> **Content warning** — Blood, flashing lights, jump scares and sudden loud sounds.

## Pick your route

Play **Mansion**, **Hospital** or **School** against **Krasue**, **Charlie**, **Good Boy** or **Witch**. A sprint can give away your position. A bolted door buys a few seconds. A bag tied in red counts for three, but dims your flashlight.

| Difficulty | Bags to escape | Flashlight at full charge | Hunter speed in a chase |
| --- | ---: | --- | ---: |
| Normal | 20 | Unlimited | 5.70 m/s |
| Hard | 30 | 15 minutes | 6.00 m/s |
| Impossible | 40 | 12 minutes | 6.18 m/s |
| DEAD! | 100 | 12 minutes | 6.18 m/s |

At full stamina you can sprint at **6.00 m/s** on level ground. On Normal you can pull ahead. On Hard you can hold a lead until you tire. On Impossible and DEAD!, look for a hiding place before you start running.

### DEAD! — All maps in one

Select the difficulty after **Impossible**. You start at the south gate. For the first 20 seconds, each of the three hunters stays on its starting floor. After that, all three can follow you between buildings.

Cross the forest or take the service tunnels. Watch the heartbeat indicator, keep track of the nearest locker, and save your seven seconds of invisibility for a bad crossing. You can still make noise while invisible. The ability recharges every two minutes.

Enter the **Mansion, Hospital and School** in any order. Check the **BUILDINGS** counter or press **M** to see visited buildings in green. If a pickup would bring your total to 100 or more too early, the bag stays in place and the game tells you where to go. This also applies to cursed bags.

Return to the south gate with 100 bags to escape. Death resets the run, including building visits.

[![The DEAD! map with the Mansion, Hospital and School marked in green and the counter at 3/3](screenshots/dead-route.png)](screenshots/dead-route.png)

## Screenshots

| Mansion · The boarded window | Hospital · The eye mark |
| --- | --- |
| [![A flashlight catches the boards across the mansion window](screenshots/mansion.png)](screenshots/mansion.png) | [![A red eye painted on a barred door in the hospital](screenshots/hospital.png)](screenshots/hospital.png) |
| **School · After hours** | **Mansion · Family portraits** |
| [![A flashlight beam in the school corridor](screenshots/school.png)](screenshots/school.png) | [![Four small framed portraits on a dimly lit wall](screenshots/portraits.png)](screenshots/portraits.png) |
| **Hospital · Moonlight** | **Mansion · In pursuit** |
| [![Blue light falls across the hospital tiles](screenshots/moonlight.png)](screenshots/moonlight.png) | [![Krasue approaches through a narrow passage](screenshots/pursuit.png)](screenshots/pursuit.png) |
| **DEAD! · At the gate** | **DEAD! · Estate map** |
| [![Snow falling between the trees at the start of a run](screenshots/winter.png)](screenshots/winter.png) | [![The estate map with three buildings connected by paths through the woods](screenshots/estate.png)](screenshots/estate.png) |

## Controls

| Action | Default | Action | Default |
| --- | --- | --- | --- |
| Move | WASD | Look | Mouse |
| Sprint | Shift | Crouch | Left Ctrl |
| Jump | Space | Interact | E or left click |
| Flashlight | L | Fit a spare battery | X |
| Use an eye | Q | Bolt or unbolt a door | B |
| Throw a bottle | G | Throw meat | F |
| Map | M | Journal | J |
| Vanish in DEAD! | V | Use *somewhere?* from a locker | T |
| Pause or go back | Esc | Restart after a run | R |

Change bindings in **Settings → Controls**. The *somewhere?* item must be found in DEAD! before you can use it.

## Troubleshooting

- **Missing DLL or data folder?** Extract the full ZIP again. `Annex6_Data`, `MonoBleedingEdge`, `D3D12`, `Pack`, `Stock6` and `UnityPlayer.dll` belong beside `Annex6.exe`.
- **Moving to a new folder?** Copy your `Save` folder to keep your journal, settings and unlocked items.
- **Found a bug?** [Open an issue](https://github.com/interpolly/Eyes-Annex/issues) with the build number, map, pursuer, difficulty and steps to reproduce it. A screenshot helps.

## Credits

Annex is a fan project by [interpolly](https://github.com/interpolly). It is not affiliated with or endorsed by the creators of [Eyes](https://gamejolt.com/games/eyes-the-horror-game/12275). Original game assets, names and music remain the property of their respective owners.

Additional surfaces come from Poly Haven and Poliigon. The release includes source credits and third-party terms in `Licenses`. This repository hosts the player guide and screenshots. The Windows build is distributed through Releases.
