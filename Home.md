# **Face the Fear. Make the Future.**

# WIP

WhistleWind's Lobotomy Corp Mod is a mod for Inscryption that adds cards and abilities based off of the abnormalities from the indie game Lobotomy Corporation. Inspired by KingSlime's mod of the same topic, this mod aims to accurately recreate the mechanics of the abnormalities within the framework of Inscryption's gameplay while remaining "balanced".

Current Features:
* 91 obtainable cards
* 51 obtainable abilities
* 6 starter decks for Kaycee's Mod
* 8 challenges/cheats
* 1 custom choice node
* 4 custom bosses
* And a few combat events!

## ⚙️ Dependencies
* BepInEx-BepInExPack_Inscryption v5.4.1902
* API_dev-API v2.4.1
* Infiniscryption-Spell_Card_Toolkit-2.0.0

## ‼️ IMPORTANT NOTICE ‼️

**THIS MOD NOW REQUIRES `INFINISCRYPTION'S SPELL CARD TOOLKIT` IN ORDER TO FUNCTION!!**

Please make sure you have Spell Card Toolkit installed before playing!

## 🩹 Known Bugs and Issues
### Curses Mod Challenge Incompatibility
The Boss Revenge challenge from Infiniscryption's Curses mod will override the Abnormal Boss challenge if both are activate at once (you'll stll be able to play the run).

The Abnormal Boss challenge will still work for Royal since Boss Revenge does not affect him.

--------------------------

If you encounter any other issues or bugs, or you just want to give some feedback, you can @ me on the Inscryption Modding Discord.

## 💌 Credits/Acknowledgements
Special mentions for Arackulele, divsionbyz0rro, and julien-perge for having public GitHubs I can ~~steal~~borrow code from.

Shoutout to James Veug's ReadmeMaker mod for providing the cost sprites I use in this ReadMe; you're a lifesaver!

Thank you to Rengar, yam the nokia, and everyone on the modding Discord that's reported bugs to me!

Special thanks to Orochi Umbra for being my play tester and providing feedback during testing. I appreciate it!

## 🛠️ Configuration Options

|NAME|DEFAULT|DESCRIPTION|
|:-|:-|:-|
|Enable Mod|True|Enables this mod's content.|
|No Donators|False|Prevents 7 abnormalities from being obtainable in-game (Backward Clock through Honoured Monk on the ReadMe).|
|No Ruina|False|Prevents Ruina abnormalities from being obtainable in-game.|
|Card Choice at Start|False|Adds an Abnormality choice node to the start of every region.|
|All Modular|False|Makes all non-special abilities modular.|
|Abnormal Bosses|False|Part 1 Only - Bosses will only play Abnormality cards.|
|Abnormal Encounters|False|Part 1 Only - All regular battles will only use Abnormality cards.|
|Miracle Worker|False|Part 1 Only - Leshy will play Plague Doctor during regular battles. Beware the Clock.|
|Better Rare Chances|False|Part 1 Only - Raises the chance of getting a Rare card from the abnormal choice node.|
|Special Abilities in Rulebook|False|Adds Rulebook entries for each special ability.|
|Reveal Select Descriptions|False|Changes the Rulebook entries of certain abilities to properly describe their effect.|

## 🗃️ Starter Decks
**Level indicates the Challenge Level at which the deck is unlocked (0 means it's always unlocked)**
|Starter Deck|Cards|Level|
|:-|:-|:-:|
|First Day|One Sin and Hundreds of Good Deeds<br>Fairy Festival<br>Old Lady|0|
|Lonely Friends|Scorched Girl<br>Laetitia<br>Child of the Galaxy|2|
|Blood Machines|We Can Do Anything<br>All-Around Helper<br>Singing Machine|4|
|Road to Oz|The Road Home<br>Scarecrow Searching for Wisdom<br>Warm-Hearted Woodsman|8|
|Magical Girls!|Magical Girl D<br>Magical Girl H<br>Magical Girl C|10|
|Twilight|Punishing Bird<br>Big Bird<br>Judgement Bird|13|

## 💀 Challenges and Cheats
|Challenge|Description|Points|
|:-|:-|:-:|
|Abnormal Bosses|Bosses will only play abnormality cards.|30|
|Abnormal Encounters|All regular battles will only use abnormality cards.|20|
|Miracle Worker|Leshy will play Plague Doctor during regular battles. Beware the Clock.|20|
|Better Rare Chances|Raises the chance of getting a Rare card from the abnormal choice node.|-10|

## 🎰 Abnormality Card Choice Node
This special node can be found randomly after battles, and draws exclusively from this mod's pool of cards.

All obtainable cards in this mod have an internal Risk Level (Zayin, Teth, He, Waw, Aleph) based on their relative power level.
For each card choice, the game chooses a random Risk Level (based on the below probabilities) then selects a random card that has that Risk Level.

There's a low chance that instead of a regular card, you'll instead be offered a Rare card.
This is a separate probability roll that occurs after the initial roll, and it doesn't take Risk Level into account when determining which card to offer.

|Map #|Zayin|Teth|He|Waw|**Rare**|
|:-:|:-:|:-:|:-:|:-:|:-:|
|1|40%|30%|20%|10%|**0%/2%***|
|2|30%|30%|20%|20%|**2%/5%***|
|3|25%|25%|25%|25%|**5%/10%***|

* Probability with the Better Rare Chances cheat enabled

## 🕓 Closing Notes
IT'S FINALLY OUT!!
This was a massive undertaking, but I'm very proud of how it's turned out!
My favourite part of this update were the custom bosses.
I tried to recreate their original boss fights, so they'll play a little differently than usual Inscryption bosses do.
Nevertheless, I hope you find them enjoyable to fight!

The next (and most likely final) content update will be adding the abnormalities from WonderLab.
This will only consist of new cards, so it won't be super major.

See you next time, and thanks for playing my mod! <3

Current plans:
* Further balancing, tweaking, bug fixes, and general refinement of what's currently added (feedback is welcomed and encouraged!).
