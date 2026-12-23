# Gym App for Android

Plan your workouts, see what you lifted last time and log each set in kilograms. Gym App works offline, with no account, ads or analytics.

**[Get Beta 8](../../releases)** · [Privacy and backups](PRIVACY.md) · [Report a problem or suggest an improvement](../../issues/new/choose)

## Install or update

**Updating?** First open **Settings → Export to a file** in your current beta and save a private copy. Install over the existing app. If the update fails, keep your current app and [ask for help](../../issues/new/choose). Uninstalling can erase your workouts.

1. On a phone with **Android 8.0 or later**, open [Releases](../../releases) and choose **Gym App for Android · Beta 8**.
2. Expand **Assets** and tap **`Gym-App-0.2.0-beta.8.apk`**. That’s the installer. You can skip the checksum (`.sha256`) and source archives.
3. Open the downloaded file and tap **Install** or **Update**. If Android asks, allow the app you used to open the file to install it. You can turn that permission off afterwards.

## Your first workout

<img src="workout.png" width="244" alt="Workout shows four training days this week and offers Start workout and Preview routine for Upper A"> <img src="logging.png" width="244" alt="Two chest press sets at 45 kg, with 10 and 9 reps, and a one-minute rest countdown"> <img src="progress.png" width="244" alt="The heaviest barbell squat rises from 50 kg to 60 kg over six workouts">

*These screenshots show the New theme with fictional workouts.*

1. In **Workout**, tap **Preview routine** to see the exercises and targets. Tap **Start** when you’re ready. To change the plan, go to **Splits → Edit routine**.
2. Enter the weight and reps for each set. Use seconds for holds. Tick **Done** to log a set and start the rest timer. If the box suggests a previous count, Done uses it unless you type a new one.
3. Tap **Finish** to keep the ticked sets. If you leave before finishing, choose **Resume** to continue.
4. Open **Workout → History** to find a workout by routine or date. Tap a saved set to correct it. Use **Progress** to find an exercise or log your bodyweight.

## Change an exercise's rep range

When you add, create or swap an exercise, check its sets and min–max reps first. You can also tap an exercise in the routine, or use the **⋮** menu → **Edit rep range** during a workout. Each exercise remembers its last range as the starting point for new additions. Each routine day and workout keeps its own target.

## Read a chart

In **Progress**, tap an exercise, then a dot or an arrow to see a workout’s date and value. Opening an exercise picks **Total reps** after extra reps at the same weight, or **Heaviest set** after every set got heavier; you can tap another measure yourself. Drop-tagged exercises are left out of charts, gains and summaries.

| Measure | What it shows |
| --- | --- |
| **Heaviest set** | The most weight you used for one set. In the example above, that’s **60 kg**. |
| **Total volume** | Multiply each set’s weight by its reps, then add those results for that exercise. Two sets of 8 at 50 kg give 800 kg of volume and a heaviest set of 50 kg. |
| **Total reps** | Every working rep across the exercise in one workout, added up. Extra reps at the same weights show as progress. |
| **Best reps** or **Longest hold** | The most reps or seconds in a single set. |
| **Est. 1-rep max** | An estimate for a single rep, calculated from the weight lifted and reps completed. |
| **Least assistance** | The lowest machine assistance you used. Less assistance means you did more of the work. |

The choices depend on the exercise. For an assisted machine, enter the assistance shown on the machine. An exercise name containing “assist” tells the app to track assistance. Renaming an exercise changes its name in past workouts too.

## While you train

- **Fill remaining kg** copies the first weight to unfinished sets. On smaller screens it may say **Fill kg**.
- **Fail** (or **F** in OG) marks a set taken to failure. Tap **− Set** to remove the last set. If you remove sets by mistake, tap **Undo** while it’s visible to bring them all back.
- Open an exercise’s **⋮** menu and tick **Drop set** (or untick it later in **History**) to tag that whole exercise. Only the tag changes; its weights, reps and ticks stay as they were. It stays in History and backups but is left out of Progress.
- Progress rewards more weight on every matching set first. More reps at the same weight also count, but a lighter weight with more reps never does.
- Rest alerts use vibration only. You can log sets with notifications off. Check **Settings → Rest alerts** if the countdown is missing outside the app or alerts arrive late. Android can delay background alerts.
- **Import from a file** replaces your current records after confirmation. [How to keep a backup](PRIVACY.md)

## Feedback

[Choose a report](../../issues/new/choose). For a bug, tap **Settings → Copy version details**. This copies only the app version and Android API level. If you can’t open the app, choose **Install or update help** and give the version you downloaded.

Treat reports as public. Use made-up examples and leave out personal details, real workouts, screenshots, backup files and logs.
