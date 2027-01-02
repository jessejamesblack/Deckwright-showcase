![Deckwright](branding/github-banner.svg)

<p align="center">
  <strong>Engineering case study · Inventory tracking for physical card collections</strong><br>
  <a href="https://deckwright.cards/">Open Deckwright</a> ·
  <a href="#inside-deckwright">One-minute demo</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#engineering-decisions">Engineering decisions</a> ·
  <a href="#verification">Verification</a>
</p>

**Can I build this deck without taking another one apart?** A Magic: The Gathering player can put the same card on a dozen lists. If they own one copy, only one deck can hold it. The problem gets harder when two people share a collection and make changes at the same time.

I built Deckwright to let players experiment freely while keeping an accurate count of physical cards. The central design choice was to separate **plans** (what a player wants) from **reservations** (where their copies are).

## Inside Deckwright

### Track a game offline

Open [Life tracker](https://deckwright.cards/tracker/index.html) while connected. Once **Ready offline** appears, bookmark the tracker page. Choose **Start at 40**, change a score, then reload and try **Undo**. The seats face the players around the table.

On a phone, open **More → Life tracker**. You can switch tools from setup, game history, backup and card libraries. During play, the scores fill the screen. Choose **Tools → Workspace navigation** to see the menu, then **Resume game** to return to the same scores.

[![Life tracker setup with the workspace navigation, Ready offline status and starting life options](docs/screenshots/tracker-setup.jpg)](docs/screenshots/tracker-setup.jpg)

[![Four seats around a table with one player at 39 life and three at 40, plus Undo and turn controls](docs/screenshots/life-tracker.jpg)](docs/screenshots/life-tracker.jpg)

To share scores across devices, open **Tools → Share table**, exchange the invitation and reply codes, and approve the seat on the host. Scores travel directly between devices. For a League match, queue the result on your device and review it online before submitting it for confirmation.

[Open Deckwright](https://deckwright.cards/) and choose **Try a sample upgrade**. Select **Sol Ring** to see why a card reserved in another deck still costs money to add. Change the budget and point limit to see which checks pass. The example leaves your collection untouched.

[![Deckwright home with Try a sample upgrade, Start a blank deck and Import a deck](docs/screenshots/start.jpg)](docs/screenshots/start.jpg)

### Try a hand in one minute

1. Choose **Explore examples** and open [The Wise Mothman](https://deckwright.cards/?example=mothman). This read-only deck stays separate from your lists. On a phone, tap **More** in the bottom menu to find **Discover**.
2. Expand **Deck stats & opening hands**. Lands supply the resources you need to play cards. With 37 lands in the draw pile, you have a **74.8%** chance of drawing two to four in your first seven cards.
3. Choose **Draw seven** and check the land count beside the buttons. The hand below has three. Choose **Redraw seven** to try again.

| A read-only example | A seven-card opening hand |
| --- | --- |
| [![The Wise Mothman in read-only mode with deck actions above the card art and mobile navigation below the deck checks](docs/screenshots/read-only.jpg)](docs/screenshots/read-only.jpg) | [![Seven cards, including three lands, between the compact deck actions and the bottom navigation](docs/screenshots/seven.jpg)](docs/screenshots/seven.jpg) |

The **31/10** on this example comes from IGFMCS, one playgroup’s scoring rules. New Commander decks start without a points limit.

### Import a deck list

Choose **Import deck → Paste a list** or upload a text file. Try `1 Dusk/Dawn (MKC) 61` under a `Sideboard` heading. Review shows both halves as one card and keeps the printing and zone. If a name matches several cards, choose the one you meant before saving.

For a deck with two commanders, leave a blank line after the other 98 cards and put each commander on its own line. Check the suggested pair in **Review cards**. You can change the selection before saving.

### Find a specific printing

Open **Add cards** in the [guest builder](https://deckwright.cards/?guest=1&work=builder) and search for `Sol Ring CMM`. The thumbnails show the two versions in Commander Masters. Choose #410 or #703 by artwork, then select a finish. Adding a card to a plan leaves your inventory unchanged.

[![Sol Ring results for Commander Masters #410 and #703 with a quick add button below the first printing](docs/screenshots/printing-search.jpg)](docs/screenshots/printing-search.jpg)

Try `set:cmm` for a set, `#442` for a collector number across sets, or `set:cmm cn:410` for one printing. The shorthand `SLD/442` finds Dance of Many. Quick build also shows thumbnails.

Press **Shift+Enter** in Add cards or Quick build to add the first result. On a phone, tap **Quick add first result**. Use **Undo** to reverse it. Drop a Scryfall card link onto the builder to review that printing before adding it.

### Find cards that fit a deck

In **Quick build**, select **Deck**, clear the search box and open **Browse synergy suggestions**. Each suggestion lists what it has in common with your deck. The commander gets extra weight. Check the card text before adding it, since two cards that share a mechanic can still work against each other.

Choose **Available owned cards only** to find loose copies in your collection. Adding a suggestion changes the plan and leaves the physical copy available.

[![Quick build beside The Wise Mothman, showing shared mechanics and the available copies filter](docs/screenshots/synergy.jpg)](docs/screenshots/synergy.jpg)

### Check combos and mana

In **Decklist**, choose **Combo** to see which cards work together and which combinations need one more piece. A card can belong to several combinations. Showing it once keeps the deck count accurate. Check the markers on each card for rules that apply to it.

Open **Stats → Colored mana** to compare what spells cost with what the deck can produce. The Wise Mothman sample has 29 required blue symbols and 19 potential blue sources. A source can count for several colors, and some need other cards to work. The counts alone cannot tell you whether you can cast a spell on a given turn.

| Group by Combo | Compare mana by color |
| --- | --- |
| [![The Wise Mothman deck with four cards in Complete and five in One away](docs/screenshots/combo-groups.jpg)](docs/screenshots/combo-groups.jpg) | [![Colored mana table with required symbols, flexible payments and potential sources for each color](docs/screenshots/colored-mana.jpg)](docs/screenshots/colored-mana.jpg) |

### Review and export a deck

Group cards by **Mana value** to see lands separately from spells that cost zero. In **Optimize**, each suggested addition has its own set of possible cuts. An optional AI review can recommend keeping the existing card. Review the swap before applying it.

In **Export**, select **Plain text** and choose the zones to include. **Copy list** and **Download file** combine matching names into one line with a quantity. Choose **Deckwright JSON** when you need to keep printing and zone details.

[![Plain text export of The Wise Mothman with Commander and Main deck selected, plus Copy list and Download file](docs/screenshots/plain-export.jpg)](docs/screenshots/plain-export.jpg)

### Organize your decks

In **My decks**, select the star to pin a deck within the current search. Choose **Commander name** to sort favorites and other matches alphabetically within each group. Folder names and stars stay private when you share a deck.

Use the deck’s **⋯** menu to choose a parent folder and enter a folder name. Filter by that folder and open **Manage folder** to rename it or move it with its subfolders. A parent folder includes decks in its subfolders.

[![Manage folder showing Active nested under Friday games, with two decks and a favorite star](docs/screenshots/my-decks-folders.jpg)](docs/screenshots/my-decks-folders.jpg)

### Find a League registration

Open **League → Registered decks** and search by player, deck or commander. In this sample, searching for Mothman finds one of a player’s 17 decks. Expand a player to see individual registrations without leaving the list.

[![A Mothman search finds registration 41 with its record and points in a sample league](docs/screenshots/league-search.jpg)](docs/screenshots/league-search.jpg)

### Find decks by color

Select the blue mana symbol in **My decks** or **Discover** to find decks that include blue. In these sample galleries, both The Wise Mothman and Talrand match. Turn on **Exact match** to see only Talrand, the deck that uses blue alone.

| My decks · Saved lists | Discover · Shared lists |
| --- | --- |
| [![My decks filtered to blue and sorted by Commander name, with The Wise Mothman pinned above Talrand](docs/screenshots/my-decks-filters.jpg)](docs/screenshots/my-decks-filters.jpg) | [![Discover filtered to blue, showing two decks, one with a sample creator byline and champion tag](docs/screenshots/discover-filters.jpg)](docs/screenshots/discover-filters.jpg) |

In **Collection**, open **Collection tools** and select the same blue mana symbol to answer two questions. **Which saved decks can I build?** shows how many cards you still need for each list. **Discover Commander decks** suggests new lists using the loose cards you have available.

| Check saved decks | Explore new decks |
| --- | --- |
| [![Collection with Blue selected shows 64 cards still needed for Talrand and 93 for The Wise Mothman](docs/screenshots/collection-saved-filters.jpg)](docs/screenshots/collection-saved-filters.jpg) | [![Collection’s blue mana filter finds two commanders, The Wise Mothman and Talrand, and shows available cards for each suggested deck](docs/screenshots/collection-commander-filters.jpg)](docs/screenshots/collection-commander-filters.jpg) |

### Browse shared decks

Select a creator’s **@handle** to see their public decks. Creators can leave their decks anonymous. The sample above shows how a champion tag looks when a league owner allows it and the confirmed champion chooses to display it. The tag disappears when the title changes hands.

Signed in? Open **Account → Profile** to choose a handle and check what visitors can see. You can also reach these settings from **Share**. Choosing a handle leaves private decks private.

Discover and public profiles can show card art even when a deck has no commander. A Commander deck uses its first commander. Other decks favor artwork you chose for a main-deck card. Older listings pick up the cover on the next save.

[![Sample Discover listings with cover art for Standard, Casual and Commander decks](docs/screenshots/discover-covers.jpg)](docs/screenshots/discover-covers.jpg)


Use **Copy live link** for a deck that follows your edits, or **Copy link** beside a published snapshot for a fixed version. Both open directly in the deck viewer. Try [Krenko, Mob Boss](https://deckwright.cards/?example=krenko).

The same link gives chat apps a title, summary and card image. Deckwright checks public access on each request. A chat app may keep an earlier preview after you edit a deck or revoke its link.

New decks start private unless you have saved a different preference. A play guide stays private when you share an ordinary deck link. To include a guide, open **Share → Tournament snapshots**, choose **Preview guide snapshot** and review the text before selecting **Publish snapshot with guide**.

Open a deck in [Discover](https://deckwright.cards/?work=discover) to browse it without changing your own lists. As you scroll past the artwork, the top bar stays in place. Select **Discover** to return to the gallery or **My decks** to switch back to your lists. Choose **Compare with collection** in Discover to check what you could build without sharing your inventory.

In [guest Discover](https://deckwright.cards/?guest=1&work=discover), open a deck and select a card. To track a stand-in for a card you don’t own, choose **Record proxy in my collection**. Confirm it in Collection. If you already recorded the copy, choose **Mark one as proxy** instead. It stays in its deck and no longer counts toward ownership or collection value.

| The Wise Mothman sample at the top | The same deck after scrolling |
| --- | --- |
| [![Read-only sample deck with Discover selected above the commander artwork and card list](docs/screenshots/discover-top.jpg)](docs/screenshots/discover-top.jpg) | [![The card list fills the screen beneath the pinned navigation, with Discover still selected](docs/screenshots/discover-scrolled.jpg)](docs/screenshots/discover-scrolled.jpg) |

### Build your own deck

| [Start a blank deck](https://deckwright.cards/?guest=1&work=builder) | [Import a deck](https://deckwright.cards/?guest=1&work=builder&start=import) |
| --- | --- |
| [![An untitled Commander deck with zero cards and an Add cards button](docs/screenshots/blank-deck.jpg)](docs/screenshots/blank-deck.jpg) | [![Import a deck from photos, a link, a pasted list, a file or the preconstructed deck library](docs/screenshots/import-deck.jpg)](docs/screenshots/import-deck.jpg) |
| Choose **Add cards** to start from scratch. | Choose **Import precon**, search for **Mutant Menace** and select **Save private copy** to try a ready-made deck. |

In **Import precon**, you can filter ready-made decks by color. Select the blue, black and green mana symbols and turn on **Exact match** to find decks with just those three colors. That combination is called **Sultai**. Search for **Mutant Menace** to see an example.

[![Mutant Menace appears as a Sultai deck with blue, black and green selected and Exact match checked](docs/screenshots/precon-colors.jpg)](docs/screenshots/precon-colors.jpg)

Saving a deck creates a plan. Record the cards you own separately in **Collection**. Guest decks stay in this browser, so export a backup before clearing site data.

In the builder, the symbols beside **Sultai** show this deck’s three colors. The deck passes the Commander checks but exceeds the playgroup’s 10-point limit.

[![The Wise Mothman deck builder showing black, green and blue mana symbols beside Sultai, separate Commander and IGFMCS checks, and rule markers on cards grouped by type](docs/screenshots/deck-builder.jpg)](docs/screenshots/deck-builder.jpg)

| Deck Stats | Playtest |
| --- | --- |
| [![The Wise Mothman’s Sultai mana symbols above a chart showing a 74.8% chance of drawing two to four lands](docs/screenshots/deck-stats.jpg)](docs/screenshots/deck-stats.jpg) | [![The same Sultai deck in solo playtest with seven cards, no lands and a suggestion to take a mulligan](docs/screenshots/playtest.jpg)](docs/screenshots/playtest.jpg) |
| Check how often the deck draws enough lands to get started. | This hand has no lands. Choose **Mulligan** to try another hand. |

### Find a deck within budget

In **Collection**, open a card to see its copies. Choose **Actions → Use in deck** and select the destination. For a plan that uses only available cards, choose the $0 preset in **Optimize**.

Open the [Precon gallery](https://deckwright.cards/?guest=1&work=precons) to browse ready-made decks. On a phone, choose **More → Precons**. Search for `PIP` to see the four Fallout decks, then select **Mutant Menace** to see which cards you would need to buy. For missing cards, **Any printing** uses the lowest eligible price at your selected source across nonfoil, foil and etched finishes. Choose **Exact printing and finish** to price the original versions. Saving a private copy leaves your inventory unchanged.

[![Four Fallout decks in the Precon gallery with separate estimates for missing cards](docs/screenshots/precon-gallery.jpg)](docs/screenshots/precon-gallery.jpg)

Open **Mutant Menace** to inspect the cards as published. The viewer keeps the original art, printing and finish even if you own another version. Group by mana value, open **Stats**, then choose **Back to results** to keep your search. **Save private copy** creates an editable deck.

[![Read-only Mutant Menace edition with The Wise Mothman, a private copy action and cards grouped by type](docs/screenshots/precon-edition.jpg)](docs/screenshots/precon-edition.jpg)

**Imported** means you saved this edition in the current workspace, even if you renamed the deck. It says nothing about which cards you own. **Possible match** means an older plan has the same title but no edition ID.

Choose **Open existing** to continue editing. To start over from the published list, choose **Save private copy** and then **Import duplicate**. The original deck and your collection stay unchanged.

[![Mutant Menace recognizes Friday upgrades as a saved copy and offers Open existing, Cancel and Import duplicate](docs/screenshots/precon-duplicate.jpg)](docs/screenshots/precon-duplicate.jpg)

### Compare a deck with its original

Open **Build → Compare with precon**. If the original is already selected, choose **Change original** to search by its colors. In this example, replacing The Wise Mothman with Atraxa adds white to the deck’s color identity. The original **Mutant Menace** still uses only black, green and blue.

| Find the original by its mana symbols | Compare both color identities |
| --- | --- |
| [![The original deck picker with blue, black and green selected and Exact match checked, showing Mutant Menace among the Sultai results](docs/screenshots/precon-compare-filters.jpg)](docs/screenshots/precon-compare-filters.jpg) | [![The four-color Atraxa deck above the original Sultai Mutant Menace deck, with Atraxa added and The Wise Mothman removed](docs/screenshots/precon-compare-colors.jpg)](docs/screenshots/precon-compare-colors.jpg) |

### Plan precon upgrades

Open **Build → Compare with precon → Plan upgrades**. Enter $0 to use only loose cards, or set one budget for all new purchases. The planner starts from the published deck list.

Expand **No playgroup rules · Price source** below the budget. Choose a ruleset to check the suggested swaps against your group’s limits, and choose a price source for purchase estimates. Then select **Find upgrades**.

| Default settings | Playgroup settings |
| --- | --- |
| [![Mutant Menace planner with Playgroup rules and Price source expanded, showing No playgroup rules and Scryfall](docs/screenshots/planner-defaults.jpg)](docs/screenshots/planner-defaults.jpg) | [![The same $5 plan with IGFMCS selected for playgroup rules and TCGplayer selected for prices](docs/screenshots/planner-playgroup.jpg)](docs/screenshots/planner-playgroup.jpg) |

| Choose swaps | Review the cost and opening hands |
| --- | --- |
| [![Mutant Menace upgrade planner with a $5 budget suggests replacing Putrefy with Pongify from the Blue binder](docs/screenshots/upgrade-swaps.jpg)](docs/screenshots/upgrade-swaps.jpg) | [![Three selected swaps cost $0.24 in new purchases and leave $4.76. The planner compares opening hands before and after the swaps.](docs/screenshots/upgrade-review.jpg)](docs/screenshots/upgrade-review.jpg) |

In this example, the binder supplies one of the three cards. **Download purchases** lists just the other two. **Save private upgrade** creates a separate deck and leaves the original and your inventory unchanged.

#### Upgrade with cards you already own

Set **Upgrade budget** to **$0** to use only available cards from **Collection**. Here, the sample binders hold all three replacements from the example above, so the same swaps cost **$0.00** and there’s no shopping list to download.

| Find a card in your binder | Review all three swaps |
| --- | --- |
| [![Mutant Menace with a zero-dollar budget and a foil Pongify available in the Blue binder to replace Putrefy](docs/screenshots/upgrade-zero-swaps.jpg)](docs/screenshots/upgrade-zero-swaps.jpg) | [![Oblivion’s Hunger and Inspired Idea come from the Black and Blue binders. The planner shows three swaps selected and $0.00 to buy.](docs/screenshots/upgrade-zero-review.jpg)](docs/screenshots/upgrade-zero-review.jpg) |

#### Compare card text before accepting a swap

Expand **Compare card text** beneath a suggestion to read both cards. These two swaps from the $0 plan cost less mana to play, but each changes what the deck can do.

| What can you remove? | How many creatures can you protect? |
| --- | --- |
| [![Expanded comparison of Putrefy and Pongify. Putrefy can destroy an artifact or a creature. Pongify targets only creatures and gives the controller a 3/3 Ape.](docs/screenshots/upgrade-text-removal.jpg)](docs/screenshots/upgrade-text-removal.jpg) | [![Expanded comparison of Inspiring Call and Oblivion’s Hunger. Inspiring Call protects all your creatures with +1/+1 counters. Oblivion’s Hunger protects one creature, even without a counter.](docs/screenshots/upgrade-text-protection.jpg)](docs/screenshots/upgrade-text-protection.jpg) |

#### Check IGFMCS points before and after upgrades

Select **IGFMCS** under **Playgroup rules**, then choose **Find upgrades**. Each swap shows its effect on the original deck. The **IGFMCS points** row under **Original → upgrade** shows the combined effect of all selected swaps.

| Mana Drain only · 5 → 7 points | Mana Drain and Rhystic Study · 5 → 9 points |
| --- | --- |
| [![Deep Clue Sea starts at 5 IGFMCS points. Selecting Mana Drain raises the total to 7 out of 10.](docs/screenshots/igfmcs-one-swap.jpg)](docs/screenshots/igfmcs-one-swap.jpg) | [![Both swaps selected. Deep Clue Sea goes from 5 to 9 IGFMCS points, one below the 10-point limit.](docs/screenshots/igfmcs-two-swaps.jpg)](docs/screenshots/igfmcs-two-swaps.jpg) |

Both cards are in the sample collection, so upgrading **Deep Clue Sea** costs $0 either way. Selecting both leaves one point under the playgroup’s 10-point limit.

## Architecture

The React editor runs inventory checks and calculates opening-hand odds in the browser. Guests store drafts locally. Signed-in players can save to a private or shared workspace. Amazon Cognito issues the sign-in token, API Gateway validates it, and a Lambda function checks access to the selected workspace.

```mermaid
flowchart TD
    UI["React + TypeScript editor"] --> Core["Deck and inventory rules"]
    Core -->|Guest draft| Local[("Browser storage")]
    Core -->|Signed-in save| API["Amazon API Gateway"]
    Auth["Amazon Cognito"] -.->|Token issuer| API
    API --> Handler["AWS Lambda<br/>Check workspace access"]
    Handler -->|Conditional write| DB[("Amazon DynamoDB<br/>Versioned workspace")]
    classDef client fill:#173c38,color:#fff5df,stroke:#569b88
    classDef cloud fill:#222c37,color:#fff5df,stroke:#cfa76b
    class UI,Core,Local client
    class Auth,API,Handler,DB cloud
```

**What happens when two people reserve the last copy?** Both start with the same workspace version. The first save advances that version. The second save still references the old version, so the database rejects it. After refreshing, the second player sees where the card went and can choose another printing.

## Engineering decisions

### 1. Track a card by name when planning and by printing when reserving

Suppose a player owns one copy of a card called Sol Ring. Either deck can use any edition. When they pull it from a binder, the set and collector number matter. **Build** prefers an exact match and can suggest another edition if the player allows it. Confirming the reservation moves an existing copy.

| Action | Available | Deck A | Deck B | On loan | Total owned |
| --- | ---: | ---: | ---: | ---: | ---: |
| Add Sol Ring to both plans | 1 | 0 | 0 | 0 | 1 |
| Reserve it for A | 0 | 1 | 0 | 0 | 1 |
| Release it from A | 1 | 0 | 0 | 0 | 1 |
| Lend it to a friend | 0 | 0 | 0 | 1 | 1 |
| Record its return | 1 | 0 | 0 | 0 | 1 |
| Reserve it for B | 0 | 0 | 1 | 0 | 1 |

Both lists remain available for playtesting throughout. **Available copies + reservations + copies on loan = total owned.** A proxy is a stand-in and counts separately.

Recording a loan keeps the card in the owner's collection while preventing a second reservation. The tradeoff is that the owner has to record the return. In a guest or private collection, **Loans and returns** lets the owner check in one copy at a time. Public deck links omit borrower details.

### 2. Retry additions selectively

A version check protects the whole workspace, so even unrelated changes can conflict. Asking players to repeat a large import would be frustrating. Repeating a reservation automatically could claim a copy someone else just took.

For additions, I give each submission an identifier and reuse it on retries. If the original save succeeded but its response was lost, Deckwright recognizes the completed import. If another edit arrived first, it can apply the new additions to the latest version of the same workspace. Conflicting edits to existing holdings require a refresh and review.

### 3. Keep public links separate from private inventory

Anyone with a sharing link can see the deck until the owner revokes access. Private notes, inventory and reservations stay out of the shared view. I use an explicit list of public fields. A live link follows saved edits, while a snapshot preserves one version.

Maintaining a separate public copy adds work on every shared edit. Saving the workspace and updating its live view in one transaction keeps them consistent. Disabling a live link retires its address. Snapshots can be revoked separately.

### 4. Calculate opening odds without running a simulation

For the sample deck, the commander starts outside the draw pile. That leaves 99 cards, including 37 lands. Each draw changes the odds of the next one. The browser tracks the probability of each possible land count across seven draws, then adds the probabilities for two, three and four lands.

This gives a repeatable answer before any redraws. It says nothing about whether the player can cast a particular spell or win the game. Players can practice individual turns in the playtester.

### 5. Keep AI recommendations separate from inventory changes

A suggested swap can sound convincing and still break a budget or remove a protected combo piece. For optional AI reviews, I use local rules to narrow the choices and validate the proposed swap. A second model can reject the suggested addition. Players can preview a recommendation and save it as a separate plan. Neither model can move a physical card.

The extra review can leave the player without a suggestion. Even an accepted swap still needs human judgment about how the cards interact.

## Verification

I run the same allocation logic in the browser and in Node.js tests. The workspace tests use simulated storage and synthetic collections. The examples below check correctness under specific failure conditions.

| Scenario | Expected and observed result |
| --- | --- |
| A save succeeds, but the response never arrives | Retrying a four-copy import leaves four copies in the collection. |
| Two people import 5,000 distinct rows each at the same time | The shared collection retains all 10,000 entries. This test measures correctness only. |
| An older import encounters a newer reservation | The reservation survives. The import cannot follow a member into a different workspace. |
| A viewer reopens a revoked live link after another save | The retired address stays unavailable, even if sharing is enabled again. |

A separate Playwright test follows one copy through two decks, reloads the page and checks that releasing the copy restores availability. The source and test fixtures remain private.

<details>
<summary><strong>Other workflows and limitations</strong></summary>

- Import ManaBox binders, track finishes and proxies, and generate pull lists. Review photo matches before recording ownership. Optional cloud photo assistance sends resized card crops to AWS. Original photos stay on the device.
- Compare deck changes against a budget, available copies and playgroup restrictions. Format and point checks cover selected rules. Verify tournament eligibility separately.
- Compare paired openings, practice turns and inspect known combos. Automated battles model only some card effects.
- Run a league with deck registration, match confirmations, standings and title defenses.

</details>

## Credits

Card data and imagery come from [Scryfall](https://scryfall.com/), with additional pricing data from [MTGJSON](https://mtgjson.com/) and combo data from [Commander Spellbook](https://commanderspellbook.com/). The [sample deck](https://archidekt.com/decks/24293067/) comes from Archidekt.

Deckwright is an unofficial fan project. Magic: The Gathering is the property of Wizards of the Coast.
