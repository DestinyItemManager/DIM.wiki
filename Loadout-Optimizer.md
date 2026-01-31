![](https://github.com/user-attachments/assets/37dbb514-f27a-48a1-8e26-7e88587894d1)

DIM's Loadout Optimizer (LO) is a power tool designed to help you pick out the perfect set of armor for a particular goal. It helps you maximize stats while taking into account the mods and perks you want to use. Loadout Optimizer can be used to optimize your loadout for specific mods, or to maximize specific stats, or both at once! **Loadout Optimizer is best used to create full builds that take into account armor stats, mods, subclass choices, and exotic.** 

Our [[Loadout Analysis]] feature can also launch you directly into Loadout Optimizer from the [[Loadouts]] page - this will start with an existing loadout and let you choose new armor that better fits the goals of that loadout, then save the new version of that loadout. Or, start from a [[shared loadout|Share Loadouts]] from a friend or linked from a YouTube video.

See also [[Why Loadout Optimizer is slow or uses a lot of CPU]].

## Quick Start

Here's how to use the Loadout Optimizer to get the best build:

* Drag the stats on the left into the order you care about.
* Uncheck any stats you don't want to have optimized. You'll still get points in those stats, but the optimizer won't put a point in an unchecked stat if it could put that point in a checked stat.
* Select the exotic you want to use, if any.
* Select the mods you want to use. Don't try to do stat math in your head, just add all the mods you plan to use. **LO works best if you include all the (non-stat) mods you want to use** as it will factor into its stat and energy calculations.
* Select your Subclass details, this adds (or subtracts) the stats added by aspects and fragments.
* Further refine what items can be in the loadout using the search field.

This is the quickest way to get to the build you want! If you want to know more about all the features and options, read on...

## Selecting a Character

First, make sure to select the character you want to build a loadout for by clicking their nameplate. Your current character is selected by default.

## Builds and Stats

The Loadout Optimizer works to optimize individual stats and a whole armor set's total stats. It ignores any stats that are disabled/ignored, and ignores any stat value that's over the maximum limit you set.

## Stat Values

When building stat mixes, the Loadout Optimizer only considers the armor's *base stats* - stats without considering any existing mods on the item. If you want to build sets that rely on mods for stat boosts, you should select the mods you want, and then those mods' stat bonuses will be included in the calculated stat mixes - or, let DIM do it for you by selecting "Auto Stat Mods".

## Stat Tier Priorities & Ranges

You can select the minimum and maximum value of a stat by clicking and dragging the min/max brackets, or typing in numbers. The optimizer will only show you sets that meet at least the minimum stat, and will ignore any stats that go over the maximum. Note that the optimizer may need to add extra points in an "unwanted" stat to get your "wanted" stats up to the highest level. Since the optimizer is looking for the highest total stats across all enabled stats, it will automatically minimize "wasted stats" that don't count towards your goals.

You can also rearrange the priority of stats by dragging and dropping the stats (grab the ∥ symbol or the stat name). This changes the order that sets of the same total tier get displayed. So if you drag Health to the top, then amongst all your builds with the same stat total, the ones with the highest Health will be shown first, and DIM will prioritize hitting your maximum Health above other stats. This also tells DIM where to add stat mods when "Auto Stat Mods" is enabled - it'll fill up your highest priority stat, then your next priority, and so on.

You can also check or uncheck a stat. Unchecking a stat will exclude it from the total stat calculation entirely. This lets you find builds that maximize a subset of stats without being influenced at all by the stats you ignore.

<img src="https://github.com/user-attachments/assets/33b61d5f-8744-408e-a526-9d83a248b0a1" width="328"/>

The white bars in the middle show the achievable stat ranges given your current constraints.

Your settings for enabled stats and their order will be saved as the default for that class if you enter Loadout Optimizer by clicking the "Loadout Optimizer" button. If you edit an existing loadout, those parameters will *not* overwrite your saved defaults.

## Assume Masterwork

You can choose to have Loadout Optimizer pretend that you have the stat bonus from masterworking (+2 in each stat for Armor 2.0, +5 in the three lowest stats for Armor 3.0) for all your items, to allow for fairly comparing them. Don't forget to actually masterwork the items you choose, or you won't get the stats that were shown. Selecting "Legendary" will assume legendary items are masterworked but not exotics. DIM will always assume you're willing to upgrade armor to at least energy level 9, since this does not cost Ascendant Shards.

## Mods

Great loadouts require a good choice of mods. By default, Loadout Optimizer ignores all the mods that are already on your items. You can choose the mods you want by clicking "Select Mods" and choosing the mods you want. When you choose a mod, that mod's stat bonuses are applied to the armor pieces it goes on, and armor is automatically filtered to match the mod slot and element that are required to slot that mod. If you save a loadout from Loadout Optimizer, these mods will be applied when you apply the loadout. See [[Mods in Loadouts]] for more information. Keep in mind that DIM stores mod information separate from armor, and will assign mods to armor only when you apply the loadout - make sure to include all the mods you want in your loadout so DIM knows how to assign them!

<img src="https://github.com/user-attachments/assets/219d9f01-0bcd-4095-8de7-eded862e7f7c" width="328"/>

Note that if you include "Font" mods, you will be given an option of whether to consider the font mods' effect on stats as part of your overall stat totals or not. In general it's best to assume that if you're adding font mods, it's because you want them to be active.

## Exotics

Great loadouts are typically built around an exotic armor piece. You can use "Select Exotic" to choose the exotic you want and let Optimizer determine which copy of that exotic will work best in your loadout if you multiple copies of the same exotic. There are also options to force no exotic, or require that every set contain an exotic.

<img src="https://github.com/user-attachments/assets/7158dc7f-6cc0-4fae-8aa6-10b38bcc72e7" width="329"/>

## Subclass

Optimizer also allows you to select Subclass configuration, which will be saved into the Loadout so that applying your Loadout equips and configures that Subclass. Any stat boosts or penalties from fragments are automatically included in Loadout Optimizer's stat calculations.

<img src="https://github.com/user-attachments/assets/0666fe92-39c2-42b9-8afb-c862c8865568" width="327"/>

## Search

You can enter any [[item search term|Item Search]] into the search bar in the header and the possibilities will be limited to match your search. Helpfully, if no items in a slot would match the search (for example, there were no matching helmets for a search of `perk:"Light Reactor"`) then the filter doesn't apply to that slot at all.

Some good example searches are `tag:favorite` to include only your favorite items, or `"vigil of heroes"` to build a loadout based on an armor set. `-is:inloadout` will exclude any armor that's already in another loadout.

![](https://github.com/user-attachments/assets/08f0a698-4b6e-41c3-9a1b-168f3a0e6ddc)

## Saving Loadouts

You can click the "Save Loadout" button on any set to open the [[loadout editor|Loadouts]] pre-filled with those armor pieces. If you save that loadout, you can then apply it from the [[Inventory]] or [[Loadouts]] screen. You can also hit "Equip" to immediately equip the armor and try it out. If you opened Loadout Optimizer from an existing loadout, you'll be editing that loadout, but with the newly-chosen armor, mods, and subclass configs.

## Comparing & Saving Over Existing Loadouts

You can click the "Compare Loadout" button on any stat mix to compare that stat mix to an existing loadout and then save over it. This allows for quick loadout updating when you get new items that could potentially be better for your Loadout. 

![](https://user-images.githubusercontent.com/313208/173167649-4c0202cd-31f7-40a1-8bc0-06108cdde3a8.png)

## Pinned and Excluded Items

Finally, you can both pin and exclude specific items. By pinning an item, you are making sure that your loadout will include that item. This is also great for reducing the possibilities DIM has to work with. By excluding an item, you make sure that no loadout will include that item. You can quickly exclude an item by shift-clicking it, and you can drag and drop any item onto the include or exclude boxes to add it to that filter. Don't forget you can use a search query to exclude a bunch of items by some property (like `-is:inloadout`).

## Sharing Your Builds

Once you've set up your filters and mods and made a cool build, you can save your loadout and use the [[Share Loadouts]] feature to generate a shareable link to your loadout. This does not share the exact loadout you built - it's meant for sharing the settings you used to make your build, so they can make their own version of it. For example if you put together some great mod combos that work great with a high-mobility build and a certain exotic, you can share that configuration and someone else can use it.

## Further Reading

* https://www.reddit.com/r/CruciblePlaybook/comments/eh69xv/guide_to_cooldown_times_armor_stats_and_what/
* https://www.reddit.com/r/CruciblePlaybook/comments/epfj64/complete_guide_to_mobility_resilience_recovery/

