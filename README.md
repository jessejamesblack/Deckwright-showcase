![Deckwright](branding/github-banner.svg)

<p align="center">
  <strong>Build Magic: The Gathering decks around the cards you own.</strong><br>
  <a href="https://deckwright.cards/">Open Deckwright</a> ·
  <a href="https://deckwright.cards/?guest=1&amp;work=builder">Try the guest builder</a> ·
  <a href="#inside-deckwright">Screenshots</a>
</p>

A player can save dozens of deck lists and own just one copy of a card they all need. **Which decks can they build without taking another one apart?** Deckwright shows where each card is, which copies are available, and what the player still needs to borrow or buy.

## Inside Deckwright

**Take a one-minute tour.** Open the [guest builder](https://deckwright.cards/?guest=1&work=builder) in a fresh browser session. The sample deck has 37 lands, the cards that usually supply resources. In **Stats**, check the odds of drawing two to four lands. Then open **Playtest** and see how your first seven cards compare. No account or card collection required.

[![Deck builder showing The Wise Mothman, separate Commander and IFGMCS checks, and cards grouped by type](docs/screenshots/deck-builder.jpg)](docs/screenshots/deck-builder.jpg)

| Deck stats | Solo playtest |
| --- | --- |
| [![Opening hand chart showing a 74.8% chance of drawing two to four lands](docs/screenshots/deck-stats.jpg)](docs/screenshots/deck-stats.jpg) | [![Seven cards in hand with The Wise Mothman in the command zone and options to keep or mulligan](docs/screenshots/playtest.jpg)](docs/screenshots/playtest.jpg) |
| Check the odds of drawing enough lands. | Decide whether to keep a seven-card hand. |

## One Sol Ring, two decks

Put Sol Ring in two Commander lists and record one copy in your binder. Both lists can use it in playtesting. When you reserve it for the first deck, **Build** shows the second deck where that copy is committed. Return it to bulk and it becomes available again. Both lists stay intact.

### How the inventory model works

Deckwright separates a planned list from the physical copies assigned to it. A name match can tell a player that another edition will work. A reservation tracks the actual printing and its location so the player can find it later. This distinction adds a confirmation step when building a deck, but lets players experiment freely without double-counting their collection.

The React and TypeScript interface shares the same allocation logic with automated tests that run in Node.js. A key check is conservation of inventory. Moving a copy between a binder and a deck must leave the total number of owned copies unchanged.

## From decklist to game night

| Goal | What you can do |
| --- | --- |
| Start a list | Paste a deck export, import a public Archidekt link, or review card names from photos. Edit Commander, Standard, and casual lists. |
| Find your cards | Import ManaBox binders, track printings and finishes, and generate a pull list. Choose exact printings or allow other editions. |
| Tune a deck | Compare swaps against a budget, available copies, and playgroup rules. Check mana, opening hands, and known Commander Spellbook combos. |
| Practice | Play through turns on a temporary battlefield or compare two decks across 10,000 paired openings. Practice leaves your collection untouched. |
| Run a league | Set point costs and bans, register decks, confirm match results, and track standings and title defenses. |

Format and point checks cover selected rules. Verify unusual interactions and tournament eligibility separately. Automated battles are experimental and model only some card effects.

## Try it without an account

1. Open the [guest builder](https://deckwright.cards/?guest=1&work=builder) and choose **Import deck**. Paste a text list if a provider blocks a public link.
2. Check the commander, quantities, and sideboard. Importing a list records a plan. Add physical copies separately in **Collection**.
3. Open **Build** to review available cards and gaps, or **Playtest** to try an opening hand. Export the deck as JSON before clearing browser data.

Guest drafts stay in the current browser profile. Sign in for private cloud storage, shared collections, and publishing. A live link follows saved edits. A snapshot preserves one version. Anyone with the corresponding link can view it until you disable or revoke it.

Photo assistance sends resized card crops to AWS after opt-in. Original photos stay on your device. Review matches before recording ownership.

## Credits

Card data and imagery come from [Scryfall](https://scryfall.com/), with additional pricing data from [MTGJSON](https://mtgjson.com/) and combo data from [Commander Spellbook](https://commanderspellbook.com/). The [sample deck](https://archidekt.com/decks/24293067/) comes from Archidekt.

Deckwright is an unofficial fan project. Magic: The Gathering is the property of Wizards of the Coast.
