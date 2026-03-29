# I. Introduction

Google sheets act as the database of your site. While Charadex: RP's sheet is based off of the Charadex v1.5.0 Charadex sheet, it has been adjusted and the two versions are not compatible out of the box.

> [!CAUTION]  
> **DO NOT SAVE ANY PERSONAL DATA SUCH AS EMAILS TO THIS SHEET!!!** This sheet is **PUBLIC**, even **HIDDEN ENTRIES** can be found. Avoid saving and exposing emails, passwords, real names, or any other private, identifying information.

# II. Manipulating Data

Some familiarity with Google Sheets is required for editing purposes. You can view all Google Sheet Tips & Tricks Cheeriko wrote [here](https://github.com/charadex-team/charadex-v1.0/wiki/Google-Sheet-Tips). This list isn't exhaustive, there's a lot more you can do!

# III. Sheet Pages

These are all the sheet pages and what they can do. You don't _have_ to keep them the way they are, but if you change or add anything, you will need to update the site as well.

## Characters

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **App** | :heavy_check_mark: | URL or 'x' | A link to a [character sheet](https://docs.google.com/spreadsheets/d/1yYCI972zbizZfoa16u_dY7ZieIdzjFnJ67UumjF890g/edit?usp=sharing) from which to import data |
| **Date Added** | :x: | Date | Date that the character was added |
| **Hide** | :x: | Checkbox |  Show/Hide on the site |
| **Player** | :x: | Player Name | Links them to players |
| **Name** | :x: | Character Name | Unique ID for this character, as well as their name |
| **Alias** | :heavy_check_mark: | Character Alias | Character nickname |
| **Status** | :heavy_check_mark: | Character Status | Such as Active, Dead, etc |
| **Role** | :heavy_check_mark: | Role | PC, NPC ,etc |
| **Age** | :heavy_check_mark: | Number | Self explanatory |
| **Gender** | :heavy_check_mark: | Text | Self explanatory |
| **Pronouns** | :heavy_check_mark: | Selection | Self explanatory |
| **Sexuality** | :heavy_check_mark: | Text | Self explanatory |
| **Birthday** | :heavy_check_mark: | Date | Self explanatory |
| **Height** | :heavy_check_mark: | Height | Accepts 0'0" or 00mm format |
| **Ref Thumbnail** | :heavy_check_mark: | URL | Link to thumbnail image |
| **Ref Link** | :heavy_check_mark: | URL or # | Link to full reference, can be image or gallery |
| **Playlist Link** | :heavy_check_mark: | URL or # | Link to a playlist |
| **Category** | :heavy_check_mark: | Selection | Categories you can assign |
| **Subcategory** | :heavy_check_mark: | Selection | Subcategories you can assign |
| **Good Traits** | :heavy_check_mark: | Text | Self explanatory |
| **Neutral Traits** | :heavy_check_mark: | Text | Self explanatory |
| **Bad Traits** | :heavy_check_mark: | Text | Self explanatory |
| **Personality** | :heavy_check_mark: | Text | Self explanatory |
| **Lore** | :heavy_check_mark: | Text | Self explanatory |
| **Relationships** | :heavy_check_mark: | Concatenated Relationships | Requires a specific format of fields joined with `;;;` |

## Character Log
Give items or currency to characters that will appear in the character inventory. The log will automatically add/subtract and total up
the final result.

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **Name** | :x: | Character Name | Self explanatory | 
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Timestamp** | :x: | Date | When the action took place |
| **Mod** | :x: | Username | Name of the mod who made the entry |
| **Item...** | :x: | Item Name | Make sure they're titled the same as the items in the `Items` sheet - or else they won't show up properly on the site. |
| **Quantity** | :x: | Number | How many items to give. Make this negative to take them away |
| **Reason** | :x: | Text | Why the item was given |

## Players

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **Username** | :x: | Username | Self explanatory | 
| **Cooldown** | :heavy_check_mark: | Check Symbol | Some groups implement a cooldown on character creation | 
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Role** | :heavy_check_mark: | Select | Player role |
| **Pronouns** | :heavy_check_mark: | Select | Player role |
| **Profile Link** | :heavy_check_mark: | URL | Link to player's social/links/page |
| **Description** | :heavy_check_mark: | Text | Player profile |

## Inventory Log
Give items or currency to players that will appear in the player inventory. The log will automatically add/subtract and total up
the final result.

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **Name** | :x: | Player Name | Self explanatory | 
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Timestamp** | :x: | Date | When the action took place |
| **Mod** | :x: | Username | Name of the mod who made the entry |
| **Item...** | :x: | Item Name | Make sure they're titled the same as the items in the `Items` sheet - or else they won't show up properly on the site. |
| **Quantity** | :x: | Number | How many items to give. Make this negative to take them away |
| **Reason** | :x: | Text | Why the item was given |

## Items

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **Item** | :x: | Text | Name of the item |
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Sort** | :x: | Number | Sort items on the site. Goes alphabetically after this |
| **Image** | :x: | URL | Image URL | URL to item icon |
| **Type** | :x: | Dropdown | Self explanatory |
| **Value** | :heavy_check_mark: | Number | How much item costs |
| **Description** | :heavy_check_mark: | Text | Any notes, you can use `Alt` + `Enter` to make a new line |

## Prompts

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **ID** | :x: | Automatically Filled | Row ID, controls sort and URL |
| **Title** | :x: | Text | Title of prompt or event |
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Image** | :x: | URL | Image URL | URL to item icon |
| **Link** | :x: | URL | Link to turn in the prompt entry |
| **Category** | :x: | Select | If the prompt is associated with a type of character |
| **Start Date** | :heavy_check_mark: | Date | Starting date |
| **End Date** | :x: | Date | Ending date - the will be sorted by this date |
| **Summary** | :heavy_check_mark: | Text | Shortened description |
| **Description** | :heavy_check_mark: | Text | Any notes, you can use `Alt` + `Enter` to make a new line |

## Lore

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **ID** | :x: | Automatically Filled | Row ID, controls sort and URL |
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Title** | :x: | Text | Name of entry |
| **Summary** | :heavy_check_mark: | Text | Shortened description |
| **Content** | :x: | Text | Lore entry |
| **Tags** | :x: | Text | Should be seperated by a comma - this is what the search will filter through on site |

## Options
This sheet has options for the rest, and you can add or edit them to change the contents of various dropdown columns in tables.

---

If you're all ready to go, you can dive deeper into customization. Feel free to continue onto the [Site Set-Up](https://github.com/JuniJwi/charadex-rp/wiki/Site-Set-Up).