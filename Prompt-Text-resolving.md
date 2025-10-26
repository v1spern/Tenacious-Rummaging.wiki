# Prompt Text resolving
Just a short note on how the resolving of the Prompt Text works;

The logic priority is like this:
1. Node (SearchableNodes.json, "`PromptText`") 
2. Group (LootGroups.json, "`promptText`") 
3. Global Default (LootSettings.json, "`DefaultPromptText`") 
4. Hardcoded Fallback (un-editable, in the sourcecode)

That means, in simple terms, that:

1. If you specifiy a Prompt Text on the Node, this text will "win" against prompt texts specified on lower levels (Group and Global Default)
2. If you leave the Node's prompt text field empty, the Group prompt text goes into effect.
3. If neither Node or Group prompt text fields have been specified, the Global Default prompt text goes into effect.
4. If none of the above text strings have been provided, meaning their configuration all reads as "", the Hardcoded Fallback "Rummage here for loot" will be used.