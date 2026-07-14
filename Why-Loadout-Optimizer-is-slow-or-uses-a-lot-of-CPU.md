## Why is my Loadout Optimizer slow?
[[Loadout Optimizer]] works by building every single possible combination of armor from your vault, and then checking that combination to see if it meets your stat constraints and can fit your mods. This is inherently expensive as it can end up checking millions or *billions* of combinations. [[Loadout Analyzer|Loadout Analysis]] does this same processing on the Loadouts page, checking for better stats for each of your loadouts.

Recent changes to armor in Destiny have exacerbated this problem:

* Vault space continues to increase, so there's lots more armor to look at
* Tier 5 items have 6 different configurations due to tuning mods, so Loadout Optimizer has to check all 6 variations, meaning T5s count as 6 armor pieces!
* Some Legendary T5s, and all Tiered Exotics, can fit all stat tuners for any stat

A player with 100 T5 pieces of each type (helmet, arms, etc.) would have *77.7 trillion* combinations. DIM does a lot to try and prune down that search space, but you're still looking at billions at best. Checking all those combinations can take a lot of time - on my relatively fast computer I can check up to 5 million combinations per second, but that can still take minutes to get through 1 billion combinations.

You can trade off increased CPU usage for faster checking by parallelizing across CPU cores. There's an option in DIM's settings to choose how many cores to use when running the Loadout Optimizer algorithm. For example, choosing to use 10 cores could reduce the time to run Loadout Optimizer to 1/10th of the time, but you'll really be using all those cores! Pulling the slider down to 1 core will slow down processing, but will leave more cores for other programs on your computer. This setting affects both Loadout Optimizer and Loadout Analyzer.

<img width="493" height="128" alt="Screenshot 2026-01-31 at 12 10 43 PM" src="https://github.com/user-attachments/assets/6b050089-e7d4-4550-9e6e-d1f6c29dc3cf" />

## Can I speed it up?
The best ways to improve the speed and CPU usage of Loadout Optimizer are:

1. **Aggressively delete armor from your vault, especially T5s.** The less armor you have, the fewer combinations there are to look at. Use Loadout Optimizer to make a few great armor sets and delete the rest!
2. **Add constraints when you are running Loadout Optimizer.** If you save your loadout from Loadout Optimizer, these settings will be used later when checking for improved stats, speeding up that background checking from Loadout Analyzer.
    1. Select set bonuses (*drastically* filters the amount of armor)
    2. Choose an exotic (excludes a whole slot worth of Legendary armor)
    3. Set stat minimums/maximums and ignore stats you don't care about (DIM can early disregard combinations instead of comparing their numbers)
    4. Add a search to narrow down the number of items that are considered.
    
3. **Use a Chromium-based browser instead of Firefox or Safari.** Unfortunately, those browsers are just slower than Chrome.
