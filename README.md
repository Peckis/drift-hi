# drifthi: detecting Milky Way hydrogen with a home-built radio telescope

An 80 cm satellite TV dish, a home-made cantenna feed and a USB radio receiver, with a Python
pipeline that turns the raw signal into calibrated hydrogen spectra. On two nights in summer 2026,
from a backyard in Lithuania, it detected the 21 cm line of neutral hydrogen as the plane of the
Milky Way passed through the beam. The results agree with a professional all-sky survey.

![The telescope](docs/telescope.jpg)

## Summary

- **Goal:** detect the 1420.4 MHz (21 cm) line of galactic neutral hydrogen (H I) with low-cost
  hardware, and check the result against professional data.
- **Data:** two overnight drift scans, 16.7 hours in total.
- **Result:** a clear hydrogen line on both nights. It is brightest near 0 to +6 km/s, when the
  galactic plane crosses the beam in Cygnus.
- **Check:** the line's velocity, width and change through the night match the
  [HI4PI](https://doi.org/10.1051/0004-6361/201629178) survey, blurred to this telescope's
  estimated beam.
- **Main weakness:** sensitivity. The effective system temperature is about 800–900 K, many times
  higher than a good amateur system. The feed has never been measured, so it is a leading suspect.

## The build

| Part | What it does |
|---|---|
| 80 cm offset TV dish | Collects the signal; estimated beam about 17° wide |
| Home-made cantenna | Feed at the dish focus: a metal can with a wire probe |
| SAWbird H1 | Low-noise amplifier and filter for the hydrogen line |
| RTL-SDR Blog V4 | USB software-defined radio, sampling 2.4 MHz of bandwidth |
| Raspberry Pi | Records the data unattended overnight |
| PC | Runs all the processing |

There are no motors. The dish stays fixed and the Earth's rotation sweeps the beam across the sky,
which is called a drift scan.

## What was seen

### The hydrogen line over two nights

![Observed hydrogen emission compared with the HI4PI survey](docs/fig_waterfall.png)

*Time runs upwards and velocity runs across. Left: this telescope. Right: what HI4PI predicts for
the same track across the sky. The dark patch is hydrogen in the galactic plane. The thin curved
lines on the left are not from the sky; they are probably interference (see [Limitations](#limitations)).*

### Spectra at the galactic plane

![Spectra at the galactic plane crossing compared with HI4PI](docs/fig_spectra.png)

*Average of the cycles taken within 8° of the galactic plane.*

| | 10–11 July 2026 | 5–6 August 2026 |
|---|---|---|
| Duration | 7.7 h (899 cycles) | 8.9 h (1,039 cycles) |
| Fitted declination | about +37° | about +38° |
| Galactic longitude at plane crossing | about 75° | about 77° |
| Velocity of peak (HI4PI: +6 km/s) | +6 km/s | 0 km/s |
| Correlation with HI4PI (all times and velocities) | 0.62 | 0.66 |
| Effective system temperature | about 860 K | about 815 K |

**How to read these results**

- The bright peak is mostly gas in our part of the Galaxy, moving slowly relative to the Sun.
- HI4PI also shows fainter gas near −70 km/s, from more distant spiral structure. There is a bump
  there on both nights, but it is close to the size of the baseline ripples, so I treat it as a hint
  and not a detection.
- The comparison is not fully independent. The pointing and brightness scale were both fitted to
  HI4PI, so the kelvin values are not a separate measurement. The line itself, its velocity and its
  width come from my data.

## How it works

The receiver's own response varies far more across the band than the hydrogen signal does. To remove
it, the radio switches every 15 seconds between two frequencies:

- **ON**, 1420.1 MHz: the hydrogen line is in the band.
- **OFF**, 1423.2 MHz: no hydrogen, but nearly the same receiver response.

Calculating `(ON − OFF) / OFF` cancels most of the receiver's shape and leaves the line.

![Raw spectra and the result of frequency switching](docs/fig_switching.png)

*About 100 minutes of August data around the plane crossing. The line is a signal of roughly 8%.*

## The code

The pipeline is a Python package using NumPy, SciPy, Astropy and Matplotlib.

```
Raspberry Pi                    PC
hi-observe  →  raw spectra  →  hi-process  →  hi-compare
                               calibrate      check against HI4PI
```

`hi-process` runs these steps:

1. **Remove spikes** and channels with persistent narrowband interference.
2. **Calibrate** using the ON/OFF pairs.
3. **Flag** remaining bad channels and time periods.
4. **Correct for motion** of the Earth and Sun, giving velocities relative to the Local Standard of
   Rest (LSR).
5. **Subtract a baseline**, a smooth curve fitted to the line-free parts of each spectrum.
6. **Make** maps, spectra and tables, including estimates of hydrogen column density.

`hi-compare` then blurs HI4PI to the telescope's beam and searches for the pointing and brightness
scale that best match the observation.

| Command | Purpose |
|---|---|
| `hi-observe` | Record ON/OFF spectra on the Raspberry Pi, reconnecting after errors |
| `hi-process` | Turn raw spectra into calibrated data and plots |
| `hi-fetch-hi4pi` | Download the HI4PI data needed for comparison |
| `hi-compare` | Fit pointing and brightness scale against HI4PI |
| `hi-simulate` | Create a realistic fake observation for testing |
| `hi-check` | Test the receiver hardware |
| `hi-sunscan` | Use the Sun to check pointing and beam width |
| `hi-stack` | Combine several nights |
| `hi-skymap` | Plot the sky covered so far |
| `hi-spectrum` | Analyse a single spectrum from another telescope |

All settings are described in the [reference manual](docs/REFERENCE.md).

### Try it without a telescope

This needs Python 3.10+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/Peckis/drift-hi.git
cd drift-hi
uv sync
cp config.example.yaml config.yaml

# simulate 8 hours with a deliberate pointing error of +5° azimuth, −4° elevation
uv run hi-simulate --duration-h 8 --true-daz 5 --true-del -4
uv run hi-process data/raw/<session>
uv run hi-compare data/raw/<session> --strip hi4pi_cache/toy_strip.npz
```

When I ran these commands, the pipeline recovered the error as +3.5° and −2.5°, each within 1.5° of the
true value and well inside the 17° beam. It recovered the simulated 60 K system temperature as 63 K.

## Limitations

- **Radio-frequency interference (RFI) was not surveyed.** I did not monitor the radio environment
  around the site before or during the observations. The data contain narrow features at fixed
  frequencies, which are likely to be local interference, possibly from power supplies or other
  electronics. The software removes many of them, but some remain, and I have not identified the sources.
- **The feed was not calibrated.** I had no vector network analyser (VNA), so I have not measured how
  well the cantenna is matched at 1420 MHz. Its probe length and position have not been tuned from
  measurements, and the loss is unknown.
- **The system is noisy.** The 800–900 K figure is an *effective* value from the HI4PI fit. It combines
  receiver noise with signal lost through the feed, spillover and pointing errors, and I cannot yet
  separate them.
- **There is no independent brightness calibration.** I have not done a hot/cold load test.
- **The beam is an estimate.** The 17° width comes from the dish size. One attempt to measure it with
  the Sun gave unusable data, and the HI4PI fit does not constrain it well.
- **Pointing is uncertain by several degrees.** It was set by hand. The fitted declinations agree with
  the hand-set values to about 1°, but the August azimuth did not match my recorded value, so I use
  the fitted one.
- **Baselines are imperfect.** Ripples remain, and subtracting a baseline can hide faint, broad emission.
- **Sky coverage is small.** Two nights cover one strip of sky. The code can estimate a rotation curve
  and a face-on map of the Galaxy, but this strip and beam are not good enough to support either, so I
  do not present them as results.

## Improvements

In rough order of priority:

1. **Measure and tune the feed** with a VNA, adjusting the probe for the best match at 1420 MHz.
2. **Measure the system temperature directly** by comparing the sky with a room-temperature absorber.
   This would help show whether the problem is noise or signal loss.
3. **Survey the RFI**: record with the feed replaced by a 50 Ω terminator, in different directions and
   at different times of day, and switch off nearby electronics one at a time.
4. **Reduce losses and ground pickup** with the shortest possible connection between probe and
   amplifier, and a choke ring around the feed.
5. **Build a firmer mount with angle scales**, then repeat the Sun scan to measure the beam and pointing.
6. **Keep hydrogen in the band at both frequencies**, so that no observing time is spent off the line.
   In theory this improves sensitivity by about 40%.
7. **Observe more nights and lower elevations** to reach the inner Galaxy, where a rotation curve
   becomes possible.

## Data credit

Comparison data: HI4PI Collaboration (2016), *Astronomy & Astrophysics*, 594, A116.
