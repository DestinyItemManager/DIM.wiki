## Perks or Mods are showing different bonuses depending on which item they're on!
Stat bonuses are quite complicated and depend on the item they are applied to.

See: [[Item Popups#Perks and Mods]] and [[DIM's New Stat Calculations]] for more info on how stats and mods work.

## A vendor is missing from my vendors page

Try switching between your characters on the vendors page - not all of them have unlocked all vendors. If you're looking for Petra, you need to be in the Dreaming City to see her.

see: [[Vendors#Characters]]

##  DIM deleted my item! 

It can't do that. No app can - you can only delete things in-game. Items also can't be lost "in transit" - they either stay where they started, or make it to the destination. DIM uses the same APIs as all other apps and the Companion App, and none of them can lose items. Your item is on another character, or in the vault, or you accidentally deleted it in game.

A good way to find the item is to click the + button under your equipped weapon, which opens the "Pull Item" menu which can find items across all characters and the vault. Search for your item there and you'll find it.

You can also check [https://www.bungie.net/en/Profile/ApplicationHistory/](https://www.bungie.net/en/Profile/ApplicationHistory/) which shows a log of every action every app has taken on your items - you should be able to find the transfer there. 

**Note:** Between December 16, 2021 and December 30, 2021, it *was* possible to destroy an equipped armor item by applying the ornament version of that same item to it through DIM, the Companion App, or any other third-party tool. These items cannot be recovered, and this is the only known Bungie.net API bug that could have ever destroyed items. 

##  Can I delete items from DIM? 

No, the API Bungie provides for us does not allow deleting items.

##  Can you make DIM into an app? 

Check out our [[Desktop and Mobile Apps]] guide to learn more.

##  How can I include the effects of a mod in the Loadout Optimizer? 

The Loadout Optimizer works on base stats (without mods/masterwork) and only includes stats from mods you have locked. Lock any mod to have its stat bonuses included in the stat calculations.

see: [[Loadout Optimizer]]

##  How can I clear all non-equipped items from my active character? 

Search <code>-is:equipped is:haspower is:incurrentchar</code> (maybe ★ it too!), click the vault header, and select "Transfer Search".

##  Can I apply mods from DIM? 

In the Bungie 30th Anniversary DLC patch, 3rd-party apps were given the ability to change mods on armor, and perks on weapons. Read more about [[Mods in Loadouts]].

##  Will DIM be able to pick up bounties? 

[We will not have this capability, nor can we change mods that have insertion costs. These great features are exclusive to Destiny Companion App.](https://twitter.com/ThisIsDIM/status/1334608533132816387)

##  Why do other items sometimes move when I transfer items in DIM?

DIM sometimes needs to move items to make space. Notably, we cannot move directly from character to character - we need to move from character to vault, then vault to character.

See [[Smart Moves]]

##  Why is the Magazine stat in DIM different from in game? 

The Bungie.net API that we use for item data cannot accurately return magazine size, because that stat is determined by complicated scripts that need to run in game. So DIM and other apps will never be able to get it totally right. We were offered the choice of having a sometimes-wrong number or no number at all, and we chose to display what we could get. [See this issue for a more technical explanation.](https://github.com/Bungie-net/api/issues/1303)

##  When will the default wish list be updated with new rolls? 

Did new Destiny content just get released? It takes human effort to evaluate the new weapons and make recommendations on them. [[Wish Lists]] typically update a few weeks after the new content drops. You can check if a weapon has any wish listed rolls by clicking its name to open the [[Armory]] view.

## Why does DIM show only one character all of a sudden?

You have enabled [[Single Character Mode|https://github.com/DestinyItemManager/DIM/wiki/Inventory#single-character-mode]] by clicking on the double arrows in the header or by enabling "Single Character Mode" in settings. Disable this to see the rest of your characters.

## Why can't I see all my armor anymore?

You have collapsed the Armor section in your [[Inventory]]. Click the label that says "Armor (click to expand)" to expand it again.

## If I delete a character will I lose its loadouts?

No - [[Loadouts]] are stored per-class, not per-character. If you create another character of the same class, those loadouts will show up again.

## Is there a search term that can show items that can be reacquired as-is from collections?

No - we used to have something like that, but the rules around what can and can't be reacquired proved too complicated to figure out reliably, so we removed the search rather than keep it around but have it be inaccurate.

## Can DIM save different configurations for the seasonal artifact as part of loadouts?

No - the Bungie.net API does not provide any way to reset the artifact or unlock mods in it.