A key feature of DIM is that it will make sure that any item move succeeds, unless it cannot (because you're completely out of space). If you ask to move an item to a character that is full, DIM will move one of that character's items to the vault or even another character to make space. This is essential for making things like [[Loadouts]] work - there are so many items to be moved that we always end up having to shuffle items around. The core idea is that if you ask DIM to move an item somewhere, it will do that, and will do anything else necessary to make that happen.

As part of this, it's important to understand that DIM, and other Destiny apps, cannot move an item directly from one character to another - they must always move an item from one character to the vault, and then from the vault to another character. This means we always have to make space in the vault for items that are moved. 

Likewise, apps cannot "over fill" a bucket - if you already have 9 helmets on a character and try to add a 10th, we have to make room. Sometimes this can mean multiple other items have to move - for example, say you have a full vault and your character is full on helmets, and you ask to move a helmet from the vault to that character. DIM will:

1. Move an item out of the vault to make 1 space. It may move an item onto your primary character, or off to another character if your primary character is totally full.
2. Move one of the helmets off the character into the vault (this is why we needed the space in step 1).
3. Move the helmet you asked to move from the vault onto the character.

In this example, you asked to move one item but three items had to move. For complex operations like loadouts which are moving multiple items, this gets even more complicated, as DIM will reserve space for other loadout items to avoid having to move too many items. This is why it's best to keep plenty of space in your vault and to add [[Tags and Notes]] to your items so that if they're moved elsewhere you can easily find them again.

Keep in mind that DIM does not *randomly* decide which items to move aside to make room. It has a bunch of rules to try and be smart about what gets moved:

1. Equipped items are only moved if they have to be to satisfy the rule that you cannot have two exotic items equipped.
2. Prefer moving away an item of the same type (e.g. helmet) as what the user asked to move. If we can't choose same type, at least same category (armor vs. weapons).
2. Items that have been manually moved recently won't get moved automatically unless there's no other choice.
4. Tags matter! Keep/Favorite items tend to stay on your character, while infusion fuel and archived items migrate towards the vault.
3. Prefer moving items onto a character that that character class can actually use, and move items they can't into the vault.
4. Lower power or blue items are more likely to go to the vault.