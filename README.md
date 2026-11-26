# Tonalpohualli Calendar Tools

Three Python scripts that convert Gregorian dates to the Mesoamerican (Aztec) Tonalpohualli count, compute astronomical details for a given location, and export calendar files.

## What each script does

- `aztec_calc.py` converts a Gregorian date to its Tonalpohualli day number, day name (Nahuatl and English), and trecena, using the Caso correlation (1 Coatl = August 23, 1521, Gregorian).
- `astro_calc.py` computes, for a given location and date: sunrise and sunset, day length and trend, moonrise and moonset, moon phase, moon sign (tropical and Vedic), Venus visibility and rise/set, and the days since and until the nearest equinoxes and solstices. It uses [Skyfield](https://rhodesmill.org/skyfield/) with the DE421 ephemeris.
- `generate_ics.py` writes one `.ics` calendar file per city. Each event title carries the Tonalpohualli date, and the event description carries the astronomical details.

Cities included: Seattle, San Francisco, Mexico City, Guadalajara, Washington DC, Philadelphia, Boston.

## Setup and usage

```
pip install -r requirements.txt
python generate_ics.py
```

Skyfield downloads `de421.bsp` automatically on first run. The script writes one file per city, named `Tonalpohualli - <City>.ics`. The date range is set at the top of `generate_ics.py` (`START_DATE`, `END_DATE`, currently 2026).

`requirements.txt` should contain:

```
skyfield
icalendar
```

## Validation

I compared outputs against published calculations by other researchers.

Sources and sample dates (to be added):

- TODO: list each source I compared against.
- TODO: list sample dates with the expected and actual values.

## Known issues

**Moon phase labels are wrong near the new moon (to be fixed).** In `get_moon_phase`, the first check treats angles from 315° up to 45° as "New Moon (Waxing)." The 315°–360° part of that range is actually the waning side, before the next new moon, so those days are mislabeled. As a result, the final `"Waning Crescent"` branch can never be reached, and that phase never appears in the calendars. I plan to fix the angle ranges and add a test that checks the label for every angle from 0° to 359°.

## Planned checks and limits

- **Moon signs:** I plan to verify the tropical and Vedic moon signs against an independent source, especially on days when the moon changes sign. The ecliptic reference frame used for the tropical sign is something I want to confirm.
- **Time zones:** Moon phase events and equinox and solstice dates are computed in UTC and shared across all cities, so an evening event in a US city can fall on the next UTC date.
- **Ephemeris range:** `de421.bsp` covers roughly 1900 to 2050. The default date range is 2026.
- **Platform:** the time formatting uses `%-I`, which works on Linux and macOS but not on Windows.
- **Calendar imports:** events do not yet have stable unique IDs, so re-importing a file may create duplicates.
- **Tests:** planned tests include the 260-day repeat of the tonal count, that every trecena starts on a "1" day, and that sunrise and moon phase dates match US Naval Observatory data.
