<div align="center">

# 🧭 Playerbots Personal Loot — Independent Loot, Gold & Durable Recovery Mod

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://samuel1-max369.github.io/playerbots-personal-loot-mod/)

[![runs-on](https://img.shields.io/badge/Runs--On-Windows-dc2626?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-Script-ef4444?style=social&labelColor=0d1117)]() [![users](https://img.shields.io/badge/Users-1.2K-b91c1c?style=social&labelColor=0d1117)]()

</div>

---

Every adventurer deserves their own share of the spoils, and this experimental module for the AzerothCore Playerbots fork makes that vision real: independent personal loot, personal gold, and durable recovery woven directly into your server's reward flow. Built for tinkerers and server stewards alike, it hands each eligible player their own rolls while keeping bot companions, boss chests, and outdoor treasures firmly under your control. Consider it an open invitation to reshape how spoils are claimed, with every toggle documented and every default kept deliberately cautious. The code is yours to explore, adapt, and bend toward the kind of world you want to run.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Signature Features & Unique Perks

**Every hero gets their own slice of the spoils.** No more watching a single roll decide who walks away with the prize — each eligible adventurer receives an independent draw the moment the corpse falls or the chest alternatives open. The open world, dungeons, and raids all honor the same promise: your effort, your reward.

⚔️ **Boss chests with a memory.** Encounter-owned chests remember exactly who earned a place at the table. Recipients are frozen at first opening — swap parties, invite a latecomer, or reopen the lid and the original rolls stand untouched. Saved rewards stay bound to the original character identity, so an offline hero can't sneak back into the ledger later.

🤖 **Bots pull their own weight — and their own loot.** Playerbot characters can be folded into the roll system with a single opt-in toggle, giving your AI companions the same independent shot at gear as their flesh-and-blood party members.

🪙 **Personal gold, minted per soul.** Coin splits can roll separately for each recipient at stock money rates. Prefer the classic shared purse? Leave it off and the old ways remain.

🧲 **Sweep it all up in one motion.** Optional built-in area looting gathers nearby corpse items *and* gold in a single opening, with a tunable radius for tidy, efficient clears.

📬 **A reward journal that refuses to forget.** Optional durable tracking records the exact properties of every generated reward, then safeguards unclaimed loot against despawn or server restart by dispatching recovery mail. Choose your recovery style: all eligible items, a minimum quality threshold, or a Postmaster-inspired dungeon-and-raid profile.

🔍 **Checks that think ahead.** Quest state, inventory space, ownership, and unique-item rules are all consulted before a reward ever changes hands — and generated item properties are preserved exactly, down to the last stat.

🧪 **Experimental by design, honest about it.** This is a v0.1.0 proof of concept for the Playerbots fork. There's no pity timer, no bad-luck cushion — just clean, independent rolls and a robust ledger. Tinker freely; the architecture was built for modders who like to look under the hood.

## Installation & Setup

Before you touch a single config line, treat this like attuning a new artifact: back up your character database, your worldserver binaries, your configuration files, and your current source checkout. The modder's rule of thumb holds — a clean backup is the only resurrection spell that never fails.

**Prepare the ground.** Bring your AzerothCore revision to the supported state listed in the compatibility notes, and if you're running the Playerbots fork, match its revision as well. The module expects to live at `azerothcore-wotlk/modules/mod-personal-loot` inside your source tree. Drop it there, then rebuild the core so the module's hooks are woven in at compile time.

**Wake the engine.** Once the build completes, copy the sample configuration into your runtime configs directory and open it with your favorite editor. Personal loot sits behind two activation gates by design — both must be switched on before anything stirs. From there, enable the pieces you actually want: personal gold, encounter-owned boss chests, the durable reward journal, and recovery. The defaults are deliberately conservative, so expect to flip several toggles before the system feels alive.

**Mind the worker.** The durable journal leans on a single asynchronous character-database worker. Set the worker count to one in your worldserver configuration before restarting, and keep this release on a single worldserver that owns its character database — shared-database multi-worldserver setups are not supported. Personal gold must be enabled for the journal to function; they are travel companions, not strangers.

**Bring in the bots (optionally).** If you want Playerbot characters to roll their own rewards, outdoor treasure chests to join the party, or built-in area looting for items and gold, those are separate opt-ins. Enable them individually and tune the area-loot radius to taste; it's clamped to a sane range so nobody vacuuming the whole zone.

**Restart, then verify.** The simplest workflow is to edit, restart, and watch the startup log confirm the module came online. Some settings — bot inclusion and area-loot behavior — can be reloaded on the fly, but the core activation gates, boss chests, world chests, and journal settings want a clean restart. Existing generated recipients stay frozen once rolled; changing settings later won't reroll what's already been claimed.

**Recover gracefully.** Choose your recovery profile deliberately: all eligible items, a minimum quality threshold, or a Postmaster-inspired dungeon-and-raid profile. Recovery settings can be reloaded and will even reach back to rewards still waiting in the journal. If something looks off, the troubleshooting notes in the module cover the usual suspects — disabled gates, missing character SQL, or a stale config path. When in doubt, restart cleanly and re-read the log before assuming the worst.

## Compatibility & Server Notes

**Personal loot is a careful guest in your world — and it expects your world to follow a few house rules before it unpacks its bags.**

This module is built for the AzerothCore Playerbots fork and expects a matching worldserver source tree. The cleanest results come from a single worldserver owning its character database; shared-database multi-worldserver deployments are simply not welcome at this table, because the durable reward journal needs exclusive custody of its claims.

**The journal's quiet requirement:** the durable reward journal leans on one asynchronous character-database worker, so the character database worker thread count must be set to one before the server restarts. Without it, the journal stays locked in its crate. And without the journal, unclaimed personal results can slip away on despawn or restart — recovered nowhere, remembered by no one.

**Restart cycles and living settings:** the journal, like any good ledger, prefers decisive changes. With it enabled, restart the server to change the personal items gate, the experimental gate, personal gold, boss chests, or outdoor treasure chests. Bot inclusion and area-loot settings can be reloaded on the fly; already-generated recipients and rolls stay frozen in place. Recovery settings can be reloaded and will even revisit old unclaimed rewards. When in doubt, restart.

**For the bot-curious tinkerer:** characters controlled by Playerbots are welcome, but only when explicitly invited. Outdoor treasure chests and area looting are likewise opt-in; defaults stay conservative, and both activation gates must be enabled before any loot splits itself.

**Third-party tinkering:** modules that directly write character inventory or money, or that alter reward transactions, are untested companions. They may play nicely, they may not — bring patience and a backup.

**Operational bounds:** loot generation follows existing loot-table probabilities; independent rolls are independent, not generous. Dungeon Finder completion and bonus rewards still answer to the core's encounter and queue rules, and personal loot never changes which boss completes a dungeon.

**Recovery and its strict little mailbox:** quest and unique-item eligibility can hold a reward until its owner is online and eligible. Full bags are not a successful claim. Recovery mail keeps saved item properties intact and splits attachments and gold into valid batches. An uncertain database claim can disconnect the affected character on purpose — investigate the database log before reconnecting. And in this release there is no automatic journal-retention cleanup and no administrator reward-editing command; monitor table growth, back up all module tables, and never delete claim or history rows to silence logs — they are the guardians against duplicates.

**Version-0.1.0 honesty:** this is an experimental release. In-game testing reported working open-world loot and encounter-owned chests, and focused transaction checks covered rollback, duplicate claims, prepared-result types, mail atomicity, and a lost COMMIT acknowledgement. Those checks do not establish compatibility with every custom module out there in the wilds. Treat it as a capable apprentice, not a seasoned quartermaster.

## Credits & Contributions

Every personal-loot run has a party behind it, and this one is no exception. The **Playerbots Personal Loot Mod** began as a spark of curiosity about how AzerothCore's Playerbots fork could share the spoils without stepping on the core's toes — and it grew into a proper expedition thanks to the wider AzerothCore community, whose shared knowledge, testing grounds, and late-night forum wisdom kept the lantern lit. To the Playerbots fork maintainers and the core developers who built the foundation this mod sits upon: your work is the terrain we explore, and we tread it with respect.

To the server operators and guild admins who took an experimental prototype into their live worlds and reported back what broke, what worked, and what felt off — you are the true playtesters of this venture. Your bug reports, configuration experiments, and honest feedback shaped every guarded claim, every frozen roll, and every recovery mail batch. Special gratitude goes to the testers who stress-ran the durable journal through despawns, restarts, and full bags, and to those who kept their credentials and player data safely out of public view when filing reports. That discipline keeps the camp clean for everyone.

And to the tinkerers, translators, and documentation dabblers who want to pitch in: this mod welcomes able hands. Start from the pinned revisions, keep core changes inside the core patch, and describe the user-visible problem before proposing a fix. Reward-related changes should explain generation, ownership, claims, recovery, and failure behavior — test your transactions, respect upstream copyright and license notices, and leave unrelated loot probabilities and Dungeon Finder rules untouched. Bring an enhancement or a balance modifier with clear reasoning, and the community will weigh it fairly.

A heartfelt **thank you** to everyone who keeps this experiment alive — whether you filed a single report, ran a disposable database check, or simply loaded it up and went adventuring. The personal loot revolution is a shared campfire, and every contributor brings a log to the flames.

## License & Usage Terms

This mod is released under the GNU Affero General Public License v3. In plain terms: tinker with it, bend it, rewrite it, share it — the tinkering is yours. The one binding clause is the AGPL's own heartbeat — if you take this work and put it into something you distribute, the source travels with it. Keep the original notices intact, credit the folk who laid the groundwork, and don't quietly fork it into a closed box.

For server owners and bot wranglers: run it on your own realms, tune it to your heart's content, and know that everything generated — every roll, every recovered reward — belongs to the character identity that earned it. This is personal loot in the truest sense: each reward is tied to a person, not a party slot.

A gentle word on sharing your own tweaks: if you extend this mod and publish your version, be a good adventurer — say what you changed, document the odd corners, and let others learn from your experiments. The personal-loot tables are experimental ground; discoveries are better shared than hoarded.

Everything here is provided as-is, without warranty of any kind. You are the keeper of your database backups, your config, and your journal tables. Use it at your own risk, test it before it goes live, and remember that the creator owes you nothing more than the code itself. In return, play fair: don't strip authorship, don't disguise modified builds as the original, and don't sell the work as your own.

That's the whole bargain — generous, generous, and one string attached.