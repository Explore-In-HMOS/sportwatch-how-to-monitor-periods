# How To Monitor Periods

SportWatch codelab for a menstrual cycle tracker. One page shows the cycle day, the phase (Period, Follicular, Ovulation, Luteal) with its own background color, and the progress in percent. A tap moves to the next day, a long press resets the cycle to day 1. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.0(12) compatible, no target set (`build-profile.json5`) |
| System modules | `@system.storage` (`get`, `set`) |
| Permissions | None |
| Devices | Listed as supported in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Cycle calculation, phases, storage, tap and long press handlers |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Full-screen container with labels and hints |
| `entry/src/main/js/MainAbility/i18n/` | Template strings (`hello`, `world`); not used by the page |

## How the cycle works

- The only stored value is `lastPeriodStart`, a timestamp in milliseconds. Day, phase and progress are calculated from it.
- The cycle length is 28 days and the period 5 (`cycleLength`, `periodLength`). Follicular ends on day 13, ovulation is day 14, luteal is the rest; these two limits are hard-coded in `getPhase`.
- `nextDay()` simulates time by moving `lastPeriodStart` back. It overwrites the stored date.
- `load()` reads `res.data`, but `storage.get` passes the stored value itself to `success`. The saved date is therefore not found and every start resets to day 1. Read the callback argument directly when fixing this.
- `storage.set` gets a number here; `@system.storage` stores strings.
- The phases are a simple calendar estimate for the demo, not medical information.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Set it up under File > Project Structure > Signing Configs before installing on a watch.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Runs in the emulator or on a SportWatch. Setup: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator), [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: `@system.*` modules and HML components, no `@kit.*` imports, no ArkUI components.
- Keep `calculate()` as the single place that derives day, phase and progress.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of text in `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
