# RimTrans CMD

![2016-10-29](https://cloud.githubusercontent.com/assets/10762097/19828012/4f11dc40-9ded-11e6-9a8e-207e6404217f.png)

Commands:

> * info
> * set
> * trans
> * trans-custom

* PS: all of the commands ignore case.

----

## Info Command

List the information about the application or the mods.

**Usage**

    info [/option]

| Option     | Purpose
|:-----------|:-----------
| (none)     | Display global variables: game directory, workshop directory and target language
| /all       | Display all of mods information
| /direct    | Display direct installed mods information
| /workshop  | Display workshop subscribed mods information

----

## Set Command

Set the global variables: directory of RimWorld or the Workshop mods, target language.

**Usage**

    set [/argName1:argValue1] [/argName2:argValue2] [/argName3:argValue3]

| Argument Name     | Purpose
|:------------------|:------------------
| /Game-Dir         | Set directory of RimWorld.
| /Workshop-Dir     | Set directory of the Workshop mods.
| /Target-Language  | Set global target language for tarnslation.

**Example**

```
set /game-dir:auto /workshop-dir:auto
set /game-dri:"D:\Games\Rimworld1248"
set /target-language:Evlish
```

----

## Trans Command

Transform Defs of the specific mod to DefInjected, as well as Keyed.

**Usage**

    trans </mod:modName_or_itemID> [/where:direct_or_worhsop] [/lang:target_Language] [/output:custom_output_directory]

| Argument Name     | Purpose
|:------------------|:------------------
| /Mod              | Specify mod by mod name or workshop item ID.
| /Where            | Specify where is the mod, default value is direct.
| /Lang             | Specify local target language, to overwrite global target language.
| /Output           | Specify custom output directory. It will ignore local or global target language.

* PS: Direct means the RimWorld\Mods folder. 
* NOTE: Special for workshop mods, RimTrans will create a folder in RimWorld\Mods for exporting language data. Use format "ID Name Author" as the folder name.

**Example**

```
trans /mod:"Expanded Prosthetics and Organ Engineering"
trans /mod:725947920 /where:workshop
trans /mod:725947920 /where:workshop /output:"D:\Git\RWMod\RimTrans-zh\Languages\ChineseSimplified"
tarns /mod:Core /output:"D:\Git\Ludeon\RimWorld-ChineseSimplified"
```

----

## Trans-Custom Command

Similar to trans command, to transform the mod by custom path.

**Usage**

    trans </mod-path:path_to_mod> [/lang:target_Language] [/output:custom_output_directory]

| Argument Name     | Purpose
|:------------------|:------------------
| /Mod              | Specify mod by mod name or workshop item ID.
| /Lang             | Specify local target language, to overwrite global target language.
| /Output           | Specify custom output directory. It will ignore local or global target language.

* PS: This command do not care the mod is direct or workshop.

**Example**

```
trans-custom /mod-path:"D:\Git\RWMod\RimworldAllowTool\Mods\AllowTool" /lang:ChineseTraditional
trans-custom /mod-path:"D:\Games\Rimworld\Mods\Core" /output:"D:\Git\Ludeon\RimWorld-ru"
```



