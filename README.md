# PF2e Equipment Helper

Choose your class and see the items that suit it best, ranked from the top. Want a quick list? Click 'Show Popular Items for this Class' to show a curated shortlist as well as helpful guidelines for equipment selection. Use the many filters available to find exactly what you're looking for.

**Try it:** https://madilloman.github.io/PF2e-Equipment-Helper/

> ⚠️ This is a beta prototype. Expect rough edges, and please report anything that looks wrong.

## Feedback

- **Found a bug?** [Report a bug](https://github.com/Madilloman/PF2e-Equipment-Helper/issues/new?template=bug_report.yml)
- **Item data looks wrong?** [Report a data problem](https://github.com/Madilloman/PF2e-Equipment-Helper/issues/new?template=data_error.yml)
- **Have an idea?** [Suggest a feature](https://github.com/Madilloman/PF2e-Equipment-Helper/issues/new?template=suggestion.yml)

A free GitHub account is needed to open an issue.

## Key features

### Browse
Pick a **class**, then narrow the list with an item **level range** and a **price range** (Price Min and Price Max, in gp). You can also search item names and descriptions, and sort results by item score, level or price (ascending or descending).

- **Show Popular Items for this Class:** Clicking this button shows the "What to Look For" section for your class, and displays a curated list of well-regarded gear.
- **Active filter chips:** Every filter you apply appears as a chip above the results. Click a chip to remove that filter, or use Clear all.
- **More filters:** The filter pane starts with Class, Show Popular Items for this Class, Item level, Search name, General Categories, Item type, Worn slot and Skill bonus. The "More filters" button opens a window where you can move other filters (search description, price, passive effects, weapons, armor and more) into the pane, remove ones you don't use, and reorder them. Your choice is saved in this browser.
- **Advanced Sorting:** The "Advanced Sorting" link under Sort by opens a window where you can combine several sort criteria (item score, name, level, price, weight, item type, worn slot, rarity), set each one's direction, and reorder them. Double-click or drag criteria between the active and inactive lists, or use the arrows. Sort by then shows "Custom" and the High to low button is hidden until you pick a standard sort.
- **What to look for:** A short guide box for the selected class that explains which kinds of gear matter most, and lists recommended items across item types with star rankings.
- **Filters:** Narrow results by item type, rarity, trait, worn slot, bulk, usage, hands, range, reload, content (Legacy or Remaster), weapon and armor details, resistances/immunities, activated abilities (action type, frequency, duration), and passive effects (bonus type, skill bonus, saving throw bonus, invested). Each filter can include or exclude values.
- **Item score:** All equipment is given an item score based on class-specific weighted criteria (which can be viewed and edited in the Class Preferences section).  A button shows or hides a score on each result card. Hover over the score to see which tags added to or subtracted from it.
- **Hide items:** Hide any item you don't want to see again. Hidden items have their own tab, where you can restore them.

### Class Preferences
Every class has default preferences that decide how items are scored. You can change them: add a preference (such as a bonus type, skill, trait or "Popular for this class"), give it a weight, and set the highest weapon category your class is proficient with so higher-category weapons are scored down. Preferences can be reset to the defaults, and exported, shared or imported with a preferences code.

### Saved Item Lists
Save items to named lists, such as a shopping list for the next level or a party loot wish list. Add an item to a list from its result card, create as many lists as you like, and see the total gold value at the top of each list. Lists can be exported to and imported from a file. They are stored in your browser.

### Presets and sharing
Save your current filters as a named preset, or copy a share code that someone else can paste in to load the same filters.

### Themes
Pick a look from the theme menu at the top right: the standard system, light or dark themes, or one of six Pathfinder-inspired themes (Parchment and ink, Dragon's hoard, Absalom brass and slate, Fey wilds, Arcane sihedron, Irrisen frost). Your choice is remembered in your browser.

### Item details
Result cards show level, price, bulk, traits, usage, hands, range, reload and activation details, plus a link to the item's entry on Archives of Nethys.

## How it works

The whole app is a single self-contained page (`index.html`) that runs in the browser. It has no server, account or tracking. Saved presets stay in your own browser.

Item data is a snapshot as of 11/16/2026 from the open-source [Foundry VTT PF2e System](https://github.com/foundryvtt/pf2e). Tags are assigned by text matching, so there may be edge cases where they do not align with the item; check the [Archives of Nethys](https://2e.aonprd.com/) link to confirm item details.

## AI Use
Claude was used to build the website and compile information on recommended items per class.  The "What to look for" summaries visible when clicking the Show Popular Items for this Class button have been manually created, and I am in the process of manually reviewing and curating all recommended items in this section.

## Legal

See [NOTICE.md](NOTICE.md).

PF2e Equipment Helper uses trademarks and/or copyrights owned by Paizo Inc., used under Paizo's Community Use Policy ([paizo.com/licenses/communityuse](https://paizo.com/licenses/communityuse)). We are expressly prohibited from charging you to use or access this content. PF2e Equipment Helper is not published, endorsed, or specifically approved by Paizo. For more information about Paizo Inc. and Paizo products, visit [paizo.com](https://paizo.com).
