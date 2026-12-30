# AutoLaunch World — Car Data Feed

This repository feeds the **AutoLaunch World** Android app (newly launched cars
worldwide, English, prices in USD).

`cars.json` is fetched by the app automatically when it opens (and on manual
refresh). Adding a car here makes it appear in every installed app — no app
update or reinstall needed. Only the repository owner can change this file;
app users only receive it. It contains public car information only, no
personal data.

## How to add a car

Add one object to the `cars` array in `cars.json` and update the `updated`
date. Fields (mirror the app's built-in car model):

| Field | Meaning |
|---|---|
| `id` | `"Brand Model"`, unique. New id = new car in the app. Existing id = overrides the built-in car (price/spec corrections). |
| `brand`, `model`, `year`, `type` | Type is one of `SUV`, `Sedan`, `EV`, `Hybrid`, `Luxury`, `Pickup`. |
| `price` | Approx. starting price text in USD, e.g. `"From ~$35,000 (China, approx.)"`. |
| `engine`, `power`, `torque`, `transmission`, `drivetrain` | Spec text; power in hp, torque in lb-ft. |
| `economy` | Fuel economy (`~51 mpg combined`) or EV range with test cycle (`~323 mi WLTP range (max)` — always name EPA/WLTP/CLTC). |
| `accel` | 0–100 km/h text, e.g. `"~3.8 s (AWD)"`. |
| `seats` | e.g. `"5"` or `"7–8"`. |
| `official` | Brand official website (https). |
| `wiki` | Wikipedia article title with underscores, e.g. `"Xiaomi_YU7"`. |
| `imageQuery` | Search text for real photos, e.g. `"Xiaomi YU7 electric SUV"`. |
| `features` | Exactly 4 short feature lines, English. |
| `colors` | 6 factory colors: `[{"name": "...", "hex": "#RRGGBB"}, ...]`. |
| `badge` | Optional, e.g. `"★ Best Value EV"`. |
| `chinese`, `electric` | true/false flags. |
| `addedDate` | `YYYY-MM-DD`; cars show a NEW badge for 45 days. |

Rules: English only, USD only, approximate figures labelled approx., confirm
on the official website. Never claim US availability for Chinese brands.
Malformed entries are skipped by the app, so validate JSON before committing
(`python3 -m json.tool cars.json`).
