# Flightscry — UI proof of concept (Backpack Android)

Dummy-data UI for a single upcoming flight itinerary: flight number, departure
airport + time, arrival airport + time. Built with Skyscanner's Backpack
Android component library.

## How to use these files

1. In Android Studio, create your project as described in the task
   instructions (Empty Activity, Kotlin, min SDK 33).
2. Open your **module-level** `build.gradle` (`app/build.gradle`) and add the
   dependency line from `build.gradle.snippet` into the `dependencies { }`
   block. Sync Gradle.
3. Replace the contents of `res/layout/activity_main.xml` with
   `activity_main.xml` from this folder.
4. Hit Run (green arrow) and check the emulator.

## Layout structure

- `NestedScrollView` > `ConstraintLayout` > vertical `LinearLayout` containing
  three `BpkCardView`s (`cornerStyle="large"`):
  - **Flight info card** — flight number (`BA1326`)
  - **Departure card** — airport code (`LHR`) + departure time (`14:35`)
  - **Arrival card** — airport code (`JFK`) + arrival time (`17:50`)
- Each card wraps a vertical `LinearLayout` of `BpkText` elements using
  Backpack's text styles (`bpkTextHeading1`, `bpkTextHeading2`,
  `bpkTextSubheading`, `bpkTextBodyDefault`).

## Notes / things to double check in the IDE

I wrote this without a live Android Studio + Backpack 43.0.0 environment to
compile against (this sandbox can't reach Google's Maven repo or run the
Android SDK), so before you rely on it:

- **Style name spelling** — `bpkTextHeading1`, `bpkTextHeading2`,
  `bpkTextSubheading`, `bpkTextBodyDefault` are Backpack's typical naming
  convention, but confirm exact names via autocomplete in Android Studio (type
  `@style/bpkText` and see what the IDE suggests) or the
  [Backpack Android text docs](https://github.com/Skyscanner/backpack-android).
- **`BpkCardView` attributes** — `cornerStyle` and `elevationStyle` are the
  attributes mentioned/implied by the task; check the Card documentation for
  any other required or renamed attributes in v43.0.0.
- Swap the dummy values (`BA1326`, `LHR`, `14:35`, `JFK`, `17:50`) for
  whatever you'd like to demo.

If Android Studio flags anything red, paste the error here and I'll fix the
XML directly.

## Push to GitHub

Same flow as before:

```
git init
git add .
git commit -m "Flightscry UI proof of concept with Backpack Android"
git remote add origin https://github.com/yourname/flightscry.git
git branch -M main
git push -u origin main
```

Make sure `git config --global user.name` / `user.email` are set first if you
haven't already.
