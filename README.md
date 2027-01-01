![Deckwright](branding/github-banner.svg)

<p align="center">
  <strong>Engineering case study · Inventory tracking for physical card collections</strong><br>
  <a href="https://deckwright.cards/?example=mothman">Explore the sample deck</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#engineering-decisions">Engineering decisions</a> ·
  <a href="#verification">Verification</a>
</p>

**Can I build this deck without taking another one apart?** A Magic: The Gathering player can put the same card on a dozen lists. If they own one copy, only one deck can hold it. The problem gets harder when two people share a collection and make changes at the same time.

I built Deckwright to let players experiment freely while keeping an accurate count of physical cards. The central design choice was to separate **plans** (what a player wants) from **reservations** (where their copies are).

## Inside Deckwright

**One-minute demo.** Open [The Wise Mothman](https://deckwright.cards/?example=mothman) without an account. Expand **Deck stats & opening hands** and choose **Draw seven**. The deck has 37 lands, which supply resources. The odds of drawing two to four lands are **74.8%**. Try **Redraw seven** to compare a few hands with that prediction.

The editor below shows the same list grouped by card type. To work on your own list, open the [guest builder](https://deckwright.cards/?guest=1&work=builder) and choose **Import deck**. New guests start with a blank deck. Export your work before clearing browser data.

[![Deck builder showing The Wise Mothman, separate Commander and IFGMCS checks, and cards grouped by type](docs/screenshots/deck-builder.jpg)](docs/screenshots/deck-builder.jpg)

| Deck stats | Solo playtest |
| --- | --- |
| [![Opening hand chart showing a 74.8% chance of drawing two to four lands](docs/screenshots/deck-stats.jpg)](docs/screenshots/deck-stats.jpg) | [![Seven cards in hand with The Wise Mothman in the command zone and options to keep or mulligan](docs/screenshots/playtest.jpg)](docs/screenshots/playtest.jpg) |
| Check the odds of drawing enough lands. | Decide whether to keep a seven-card hand. |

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

| Action | Available in binder | Held by deck A | Held by deck B | Total owned |
| --- | ---: | ---: | ---: | ---: |
| Add Sol Ring to both plans | 1 | 0 | 0 | 1 |
| Reserve it for A | 0 | 1 | 0 | 1 |
| Check availability for B | 0 | 1 | 0 | 1 |
| Release it from A | 1 | 0 | 0 | 1 |
| Reserve it for B | 0 | 0 | 1 | 1 |

Both lists remain available for playtesting throughout. For every transfer, **available copies + all reservations = total owned**.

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
