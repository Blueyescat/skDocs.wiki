# Command Prefixes
@skDocs - !s - !sk - :book: - :books: - :blue_book: - :closed_book: - :green_book: - :orange_book: - :bookmark: - :bookmark_tabs: - :notebook: - :notebook_with_decorative_cover:

---
# Documentation Command 
## Arguments
```vb
<Search Query> (!|-)contains:<Texts> (!|-)sources:<Addons/Skript> (!|-)sections:<Sections> page:<Number> id:<Number>
```
* Putting **!** or **-** before a flag makes the flag negative.
* Contains flag must come after search query.
* All flags are optional and the order doesn't matter expect contains flag.
* There are many aliases for all flags. **Examples:** containsText, includesText, addons, from, types, categories, pages, codeID, element etc...

## Examples
* **!sk docs** file
<br>*`- Search for everything that contains "file".`*
  
* **!sk docs** bossbar **source:** skRayFall **section:** Effects,Expressions
<br>*`- Contains "bossbar", from skRayFall addon, only effects and expressions.`*
 
* **!sk docs** tree **contains:** type **sec:** types **from:** Skript
<br>*`- Contains "tree" and "type", from Skript and only types.`*

* **!sk docs** subtext **id:** 1
<br>*`- Code with ID 1 from results that contains "subtext".`*

* **!sk docs** * **!contains:** message -- embed **of:** Vixio **category:** effs
<br>*`- List every effects that doesn't contain "message" and "embed" from Vixio addon.`*

* **!sk docs** inventory **!cont:** open -- blank **addon:** skQuery,TuSKe
<br>*`- Contains "inventory", doesn't contain "open" and "blank", from skQuery and TuSKe addons, only expressions.`*

---
# Other Commands
* **!sk info** - **!sk stats**
<br>*- Get some information about the bot.*

* **!sk name** - **!sk nameList** - **!sk skriptNames**
<br>*- Get usable names of something in Skript. Like enchantments, trees, potion effects, entities. Type the command for usage.*

* **!sk downloads** - **!sk addons** - **!sk down** `[search query or addon name]`
<br>*- Get download links of Skript, Addons, Aliases, Spigot and PaperSpigot.*
<br>**Search Queries:** skript, addons, aliases, spigot, paperspigot, paper etc.
<br>**Examples:** `!sk downloads` - `!sk down skript` - `!sk down skript and aliases` - `!sk down skript aliases paper`

* **!sk syntax** - **!sk syntaxExamples** - **!sk randomSyntax** - **!sk match** - **!sk matchSyntax** `[code syntax]`
<br>*- Generate random usage examples from a Skript code syntax.*

* **!sk invite** - **!sk link** - **!sk inviteLink** - **!sk join**
<br>*- Get an invite link to add the bot to your server.*