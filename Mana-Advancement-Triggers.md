# Botania Tweaks Global Mana Advancements!

Botania Tweaks, as of version 1.4.1, keeps tabs on how much mana all flowers in your world generate. This data is accumulated and saved to the file `botaniatweaks_mana_gen_stats.dat`, located right next to `villages.dat` and the like in your world's `data` folder, and is shared across all dimensions on your server.

I also add two advancement triggers related to this data. Unfortunately there's simply no way to attribute mana generated to a certain player, so all players will earn the advancement when the threshold is hit, and any new players logging in for the first time will earn it too.

**You must enable `keepManaGenerationStatistics` in the configuration, or else, no statistics will be saved and players will not be able to earn any of these advancements!**

I'm planning one or two more things related to this file. For one, it would be nice to read the file without having to open an NBT editor every time lmao. Sorry about that.

## flower_generated_mana

This trigger becomes true once players have generated a grand total of more than a certain number of mana pools worth of mana with a particular flower type. For example, this advancement trigger will become `true` once players have filled a grand total of at least half a mana pool using endoflames.

    "trigger": "botania_tweaks:flower_generated_mana",
    "conditions": {
      "flower": "endoflame",
      "pools": 0.50
    }

For you numerical-mana heathens, this number is multiplied by exactly 1,000,000, and if the amount of mana generated from that flower is greater than or equal to the result of the multiplication, the trigger becomes true.

Valid values for `flower` are:

* "arcanerose"
* "dandelifeon"
* "endoflame"
* "entropinnyum"
* "gourmaryllis"
* "kekimurus"
* "munchdew"
* "narslimmus"
* "rafflowsia"
* "shulkmenot"
* "spectrolus"
* "thermalily"
* "hydroangeas"

## total_generated_mana

This is exactly the same as `flower_generated_mana`, but considers mana from all flowers, not just the one you specify.

    "trigger": "botania_tweaks:total_generated_mana",
    "conditions": {
      "pools": 0.01
    }

# Etc

Some things to keep in mind.

One, I check once every ten seconds to trigger the advancement. If you generated enough mana but don't have the advancement, just wait up to 10 seconds, you'll get it, promise.

Two, I need a little ASM magic in order to add enough callbacks for this to work. Basically I butcher the onUpdate method of every single generating flower. If it causes crashes, definitely report it to me. Also, since I need to know the class name of each generating flower in order to patch it, I can't support addon generating flowers out of the box. If you want to use an addon-added generating flower, and the addon is free software, please open an issue :dancer: 

Three, if you find that this data gathering causes lag, or if you just don't want it, report it so I can fix it :) and you can turn it off in the config, under `etc`. Because class transformers can't easily be configured, my beginManaStatSection/endManaStatSection hooks will still get called. However they exit as soon as possible.