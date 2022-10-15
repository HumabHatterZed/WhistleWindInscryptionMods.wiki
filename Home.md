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

## Stat Icons
|CARD|DESCRIPTION|
|:-|:-|
|Passing Time|The value represented by this sigil will be equal to the number of turns that have passed since this card resolved on the board.|

## ⚜️ Special/Hidden Abilities
A number of cards added by this mod possess special abilities that are not found in the Rulebook.

In the spirit of the original game, I won't detail the abilities, only which cards possess one and what triggers it.

You'll need to play with the cards in order to figure out their special ability does 🙃.
<details>
<summary>View specials</summary>
 
|CARD|TRIGGER|
|:-|:-|
|Nameless Fetus|Reacts to being sacrificed.|
|Bloodbath|Reacts to cards being sacrificed.|
|Magical Girl H|Reacts to cards dying and to ally cards.|
|Nothing There|Reacts to dying.|
|Der Freiscütz|Reacts to dealing damage.|
|Crumbling Armour|Reacts to adjacent cards.|
|Magical Girl S|Reacts to adjacent cards.|
|Mountain of Smiling Bodies|Reacts to killing cards.|
|CENSORED|Reacts to killing cards.|
|Judgement Bird|Reacts to attacking cards.|
|Today's Shy Look|Reacts to being drawn.|
|Army in Pink|Reacts to adjacent cards.|
|Melting Love|Reacts to taking damage.|
|Yang|Reacts to adjacent cards.|
|Giant Tree Sap|Reacts to being sacrificed.|
|Big Bird|Reacts to ally cards.|
|Plague Doctor|Reacts to ability activation.|
|Blue Star|Reacts to combat phase.|
|Magical Girl C|Reacts to adjacent cards.|
 </details>
 
## ✨ Abilities

<details>
<summary>View abilities</summary>

<br>

**NOTES**
* **Totem** indicates the ability can be found on totem bases and on cards from den trials.
* **Stacks** means the ability can stack with itself, activating once for every instance of the ability.
<br>

|NAME|DESCRIPTION|TOTEM|
|:-|:-|:-:|:-:|
|Punisher|When a card bearing this sigil is struck, the striker is killed.|✔|
|Bloodfiend|When a card bearing this sigil deals damage to an opposing card, it gains 1 Health.|✔|
|Martyr|When a card bearing this sigil dies, all allied creatures gain 2 Health.|✔|
|Aggravating|While this card is on the board, all opposing cards gain 1 Power.||
|Team Leader|While this card is on the board, all other ally cards gain 1 Power.||
|Idol|While this card is on the board, all opposing cards lose 1 Power.||
|Conductor|While this card is on the board, adjacent cards gain 1 Power. After 1 turn on the board, all ally cards gain 1 Power instead. After 2 turns, also reduce the opposing card's Power by 1. After 3 turns, also gain Power equal to the number of cards on this side of the board.||
|Woodcutter|When a card moves into the space opposing this card, deal damage equal to this card's Power to it.||
|Frozen Heart|When this card dies the killer gains 1 Health.||
|Ruler of Frost|When this card is played, create a Block of Ice in each opposing space to the left and right of this card. If either slot is occupied by a card with 1 Health, kill it and create a Frozen Heart in its place.||
|Root|When this card is played, Vines are created on adjacent empty spaces. A Vine is defined as: 1 Power, 1 Health.|✔|
|Broodmother|When a card bearing this sigil is struck, create a Spiderling in your hand. A Spiderling is defined as: 0 Power, 1 Health, Fledgling.|✔|
|Cursed|When a card bearing this sigil dies, turn the killer into a copy of this card.|✔|
|Healer|On turn's end, heal a selected ally for 2 Health.||
|Queen Nest|While this card is on the board, create a Worker Bee in your hand whenever another card dies. A Worker Bee is defined as: 1 Power, 1 Health.|✔|
|Bitter Enemies|A card bearing this sigil gains 1 Power when another card on this board also bears this sigil.|✔|
|Courageous|If an adjacent card has more than 1 Health, it loses 1 Health and gains 1 Power. This effect can activate twice for a maximum of -2 Health and +2 Power. Stat changes persist until battle's end.||
|Serpent's Nest|When a card bearing this sigil is struck, a Worm is created in your hand and the striker is dealt 1 damage. A worm is defined as: 1 Power, 1 Health.|✔|
|Assimilator|When a card bearing this sigil attacks an opposing creature and it perishes, this card gains 1 Power and 1 Health.|✔|
|Group Healer|While this card is on the board, all allies whose Health is below its maximum regain 1 Health at the end of the opponent's turn.||
|Reflector|When this card is struck, the striker is dealt damage equal to the striker's Power.|✔|
|Flag Bearer|While this card is on the board, adjacent cards gain 2 Health.||
|Grinder|A card bearing this sigil gains the stats of the cards sacrificed to play it.|✔|
|The Train|Activate: Pay 10 bones to kill all cards on the board, including this card. Cards killed this way do not drop bones.||
|Cowardly|The opposing card takes 1 damage at the end of their owner's turn.|✔|
|Regenerator|Adjacent cards gain 1 Health at the end of the opponent's turn.|✔|
|Volatile|When a card bearing this sigil dies, adjacent and opposing cards are dealt 10 damage.|✔|
|Gift Giver|When a card bearing this sigil is played, create a random card in your hand.||
|Piercing|When this card strikes a card, deal 1 overkill damage if applicable.|✔|
|Scrambler|Targeted Spell: Give the target this card's stats then scramble its stats.||
|Gardener|When an ally card dies, create a Sapling in their place. A Sapling is defined as: 0 Power, 2 Health.||
|Made of Slime|Adjacent cards with greater than 1 Health are turned into Slimes at the start of the owner's turn. A Slime is defined as: 1 Power, X - 1 Health, Made of Slime.||
|Marksman|You may choose which opposing space a card bearing this sigil strikes.||
|Protector|Adjacent cards take 1 less damage from attacks.||
|Quick Draw|When a creature moves into the space opposite this card, they take 1 damage.||
|Alchemist|Activate: Pay 3 bones to discard your current hand and draw cards equal to the number of cards discarded.||
|Time Machine|Activate: End the current battle or phase and remove this card from the player's deck. Remove an additional card from the deck based on their power level.||
|Nettle Clothes|When a card bearing this sigil is played, create a random Brother in all empty slots on the owner's side of the board. This card gains special abilities depending on what Brothers are on the board.||
|Fungal Infector|At the end of the owner's turn, adjacent cards gain 1 Spore. Cards with Spore take damage equal to their Spore at turn's end and create a Spore Mold Creature in their slot on death. A Spore Mold Creature is defined as: [ Spore ] Power, [ Spore ] Health.||
|Witness|Activate: Pay 2 bones to increase a selected card's Health by 2 and increase their taken damage by 1. This effect stacks up to 3 times per card.||
|Corrector|A card bearing this sigil has its stats randomly changed according to its cost.|✔|
|Thick Skin|A card bearing this sigil takes 1 less damage from attacks.|✔|
|One-Sided Strike|When a card bearing this sigil strikes a card, deal 1 additional damage if the struck card cannot attack this card.|✔|
|Copycat|When a card bearing this sigil is played, become a copy of the opposing card if it exists. There is a chance that the copy will be imperfect.|✔|
|Cat Lover|When a card bearing this sigil is played, add a random cat card to your hand.|✔|
|Cowardly|A card bearing this sigil gains 1 Power if an ally has the Cat Lover sigil. Otherwise lose 1 Power.||
|Neutered|A card bearing this sigil has their Power reduced to 0. This sigil is lost on upkeep.||
|Neutered Latch|Activate: Pay 6 Bones to choose a creature to gain the Neutered sigil. This can only be used once per turn.||
|Rightful Heir|Activate: Pay 5 Bones to choose a creature to be transformed into a Pumpkin. Give the transformed card the Fledgling sigil if it is an ally.||
|Greedy Healing|A card bearing this sigil gains 2 Health at the end of its turn. If 2 turns pass without this card taking damage, this card will perish.|✔|
|Strengthen Target|Spells only: The affected card gains this card's stats.||
|Imbue Target|Spells only: The affected card gains this card's sigils.||
|Enhance Target|Spells only: The affected card gains this card's stats and sigils.||
|False Throne|Once per turn, choose a creature to gain the Neutered sigil. Create a copy of the selected card in your hand with its cost reduced to 0.||
|Nihil|While this card is on the board, gain 1 Power for each empty board slot. On turn's end, deal damage to all other cards on the board equal to this card's Power.||
|Apostle|*Thou wilt abandon flesh and be born again.*||
|True Saviour|*My story is nowhere, unknown to all.*||
|Confession and Pentinence|*Activate: Keep faith with unwavering resolve.*||
</details>

## 🗃️ Starter Decks
**Level indicates the Challenge Level at which the deck is unlocked (0 means it's always unlocked)**
|Starter Deck|Cards|Level|
|:-|:-|:-:|
|First Day|One Sin and Hundreds of Good Deeds<br>Fairy Festival<br>Old Lady|0|
|Lonely Friends|Scorched Girl<br>Laetitia<br>Child of the Galaxy|2|
|PLACEHOLDER|PLACEHOLDER|3|
|Blood Machines|We Can Do Anything<br>All-Around Helper<br>Singing Machine|4|
|PLACEHOLDER|PLACEHOLDER|6|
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
