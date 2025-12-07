# CephaloMod - OBody Distribution (v1.2)

## OVERVIEW
Combination of curated bodyslide presets for female and male bodies.


## DETAILS
So, you don't want to be a *nOBody*, would rather be a *sOmeBody*, and you miss
*OBody*? Miss seeing the beefy hunks looking good next to the foxy ladies?

We are here to help.

Multiple bodyslide presets for both CBBE 3BA and HIMBO have been combined into a
single mod distribution package. Covering unique NPCs and dynamic body shapes so
that everyone looks unique and are not a cookie-cutter runway model.

Bodyslide presets have been curated (*to my tastes*) to appear with realistic 
body proportions. You will **NOT** find Barbie-esque blow-up doll females or 
He-Man action figure males. (C'mon, they aren't real, and we both know it.)

If that is what you are looking for, then this curation is not for you. Take the
knowledge from here and make your own distribution. Its daunting, but not
impossible.

A majority of the bodyslides that are distributed to NPCs are not made available
to the player. This was done for a few of reasons.
1. **Limit the list** of choices to keep from endlessly scrolling.
2. Halt **decision paralysis**. There are almost 200 unique presets in total.
3. Make **you**, the main character, **feel unique** and not just another copy.

This guide will walk the user through re-downloading HIMBO, generate bodyslide
outputs, configure OBody distribution, and make Skyrim look fabulous again.

> 🦑 Before anyone gets their knickers in a twist, yes, we are adding TNG. No
> we are not going to have sausage sticks swinging around. Just like for the
> ladies, we will be keeping it all PG-13 here.  
> If you are wanting an '*after dark*' version, it can be arranged, but it is
> not the focus of this guide.

## INSTRUCTIONS

> ⚠️ **IMPORTANT NOTE** ⚠️  
> This distribution is designed around the `BottleRim - Et'Ada v1.1.1` modlist.  
> Using it on a different modlist may or may not yield the same results.  
> You have been warned.

Please follow the instructions to the letter, skipping steps or thinking you
know what you are doing, will invalidate any support I will be able to give for
helping you make it work.

### 1. Resource Gathering
Proceed to download each of the mods listed in the **RESOURCES** section below,
there are quite a few of them.

These will be installed in a later step. The links take you directly to the
download option, so you do not have to worry about which version to grab.

> 🦑 I have included links to the 4K version of the skin textures. If you want
> to save on space and VRAM a bit, go with the 2K options. My rig consists of
> the following, and with Frame Gen from Community Shaders I am getting stable 
> 50-60 FPS, both indoors and outdoors.
> - AMD Ryzen 7 3700X
> - 32 GB System RAM
> - Samsung 512 GB NVMe
> - NVIDIA GeForce GTX 1070 8 GB
>
> Overall, the downloads for this project take about 12 GB of disk space, so
> plan accordingly.

### 2. MO2 Preparations
You will need to create the following empty mod in MO2 (sorry Vortex users).

- `[NoDelete] BodySlide Output`

Place this mod **directly after** `BottleRim - BodySlide` in the
`Misc Tools & Outputs` section and enable them.

> 👉 This should be around priority 1919 on a completely stock install (for
> version 1.1.1).

### 3. Install Mods
Now comes the fun part of this slog-fest, installing mods.  
Some mods are straight forward, some have FOMOD options. If there are options to
be selected **which are _NOT_ the default options** when installing, the new or
different options will be called out.

Again, it is **your** responsibility to follow these steps as presented. Forging
your own path or doing it differently will not get you the desired help you seek
when something breaks or freaks out.

> ⚠️ **IMPORTANT NOTE** ⚠️  
> When installing *new* mods, make sure you prepend the mod with a `[NoDelete]`
> tag.  
> This will allow the mod to survive an update. Mod order however, will not
> survive the update, so take care to take notes of where you put things.
>
> Also, after installing the new mod, go ahead an *ENABLE* it.

1. **MOVE** `CBPC - Physics with Collisions` to the top of `Bodies` separator

2. **MOVE** `Caliente's Beautiful Bodies Enhancer -CBBE-` to just below `CPBC - Physics with Collisions`

3. **MOVE** `CBBE 3BA` to after `Caliente's Beautiful Bodies Enhancer -CBBE-`

4. **INSTALL** `Female Hands Redone` after `CBBE 3BA` *(optional)*

5. **MERGE** `3BA Patch for CBBE` into `Female Hands Redone` *(optional)*

6. **INSTALL** `FemDAZ Feet` after `[NoDelete] Female Hands Redone` *(optional)*

7. **INSTALL** `Highly Improved Male Body Overhaul -HIMBO-` after `HIMBO Improved Meshes Only`

8. **INSTALL** `Improved Male Hands for HIMBO` after `[NoDelete] Highly Improved Male Body Overhaul -HIMBO-` *(optional)*

9. **INSTALL** `HIMBO V5 - BG-DG-DB Refits` after `HDT-SMP Add-on (WIP)`

10. **INSTALL** `HIMBO V5 - CC Refits` after `[NoDelete] HIMBO V5 - BG-DG-DB Refits`

11. **MERGE** `HIMBO - Dragon Aspect Hotfix` into `[NoDelete] HIMBO V5 - BG-DG-DB Refits`

12. **MERGE** `Imperial Armor (Heavy) Hotfix` into `[NoDelete] HIMBO - Dragon Aspect Hotfix`

13. **INSTALL** `HDT-SMP Vanilla - HIMBO Conversions` after `HIMBO V5 - CC Refits`

The `Bodies` separator should look like this:

```
Bodies _________________________________________________________________________
✅  CBPC - Physics with Collisions
✅  Caliente's Beautiful Bodies Enhancer -CBBE-
✅  CBBE 3BA
☑️  [NoDelete] (Optional) Female Hands Redone
☑️  [NoDelete] (Optional) FemDAZ Feet
✅  Seamless Males SE
✅  The New Gentleman SFW Edition
✅  HIMBO Improved Meshes Only
☑️  [NoDelete] Highly Improved Male Body Overhaul -HIMBO-
☑️  [NoDelete] (Optional) Improved Male Hands for HIMBO
✅  Vanilla Makeup HD - HD Racial Colors and Makeup for all Races and Genders - SE
✅  3BA RFBBBT
✅  CBPC Equipment Physics
✅  CBPC Equipment physics - Real Tight config
✅  CBBE 3BA Vanilla Outfits Redone
✅  HDT-SMP Vanilla - CBBE 3BA Conversions
✅  HDT-SMP Add-on (WIP)
☑️  [NoDelete] HIMBO V5 - BG-DG-DB Refits
☑️  [NoDelete] HIMBO V5 - CC Refits
☑️  [NoDelete] HDT-SMP Vanilla - HIMBO Conversions
✅  Mild Complexions
✅  BnP female skin (Replacer+Player version)
✅  BnP female small update
✅  BnP - Male Skin
✅  BnP male DVA patch
✅  Diverse NPC Heights - SkyPatcher
________________________________________________________________________________
```

Take a breather, the bodies and vanilla armors and clothing are now installed.
Next we will start the BodySlide generation for the new meshes.

### 4. Building BodySlides

> ⚠️ **IMPORTANT NOTE** ⚠️  
> Take care to **NOT** overwrite the existing `BottleRim - BodySlide` files. We
> want our new meshes to overwrite them, but in a new mod file. This will make
> updating, patching, removing, etc. much easier on in the long run. Trust us.

MO2 Preparation
1. Select the gears icon at the top of MO2, this will open the *Modify Executables* window

2. Select the `BodySlide x64` tool on the left pane

3. Verify the **Create files in mod instead of overwrite (*)** is checked

4. Click on the drop down arrow and select `[NoDelete] BodySlide Output`

5. Select **Apply**, then **OK**

BodySlide Preparation
1. Launch `BodySlide x64` from the MO2 executable dropdown in upper right

2. In the bottom right, select **Settings** > **Advanced**

3. Set the **Output Path** to match the correct mod folder: `[NoDelete] BodySlide Output`

4. Select **OK**

> 👉 You should only need to edit the last folder in the path. If your output 
> path is wrong, your armor will not show up in-game.

Building Base Bodies
1. Remove any filters so that all outfits are visible

2. For **female bodies**:
   * Choose `CBBE 3BBB Body Amazing` for the Outfit/Body
   * Choose `- Zeroed Sliders -` as the Preset

3. For **male bodies**:
   * Choose `HIMBO Body - Vanilla High Poly Nevernude` for the Outfit/Body
   * Choose `HIMBO Zero for OBody` as the Preset

4. Click on the **Build** button in the bottom center

> ℹ️ Why set the preset to `- Zeroed Sliders -` or `HIMBO Zero for OBody`?  
> This is essential for OBody to function correctly in any modlist.  
> Do not use any other preset unless you know exactly what you are doing or are
> choosing to not use OBody.

Batch Building Outfits

Some BodySlide files come with a grouping for their meshes; for example,  Sons
of Skyrim or Southbound Scouts. You can choose these groups to filter exactly
those meshes. This is handy after you have added new armors/clothes and you can
build just those meshes right away.  
Not every armor/clothing mod comes with BodySlide files, and not every BodySlide
mod comes with grouping. If there is grouping, awesome, otherwise you will need
to manually filter for your meshes.

1. Select **Choose Groups** from the *Filter groups...* section

2. Select one or more groups you want to filter
   * If you cannot find a group, you may need to use *Filter outfits...*

4. Make sure the **Build Morphs** box is checked in lower left

5. Select **Batch Build...** in lower left

6. Verify the outfits you want to build are selected in the pop-up window

7. Select **Build**

> 👉 If more than one outfit selected is modifying the same mesh file, another
> pop-up window will appear. Select which of the options you want to be the
> winning option, then click on the OK button.

> 🦑 Here is my preferred way of getting everything covered:  
> 1. Clear all filters
> 2. Set preset to `- Zeroed Sliders -` for CBBE 3BA
> 3. Batch build *everything*
> 4. Enter "HIMBO" in the *Filter outfits...* dialogue box
> 5. Set preset to `HIMBO Zero for OBody` for HIMBO
> 6. Batch build *everything*
>
> This will build everything with CBBE 3BA sliders, even the male/HIMBO gear,
> which will be messed up. Then the second pass covers just the HIMBO stuff and
> will overwrite the meshes that we did with the 3BA preset.  
> It just works.

Once BodySlide is complete, it will prompt that "All sets processed successfully!"  
You are now good to close out of BodySlide. If it threw an error when creating
the outputs, just re-run it again, that will usually fix the issue.

> 👉 If re-running does not fix it, and an error is still being thrown, please
> post about it in the BottleRim Support channel and make sure to ping me,
> @Cephalopod.

### 5. Installing OBody
Finally, we are at the step everyone was here for.

1. **CREATE** a new separator *above* `Overlays` called "OBody"

2. **INSTALL** `OBody Next Generation` in the new `OBody` separator

3. **INSTALL** all the presets listed in RESOURCES below
   * When installing `OBodies`, set Main: **Only Presets**
   * When installing `OWBody` presets, you can merge them into a single mod

4. **ENABLE** all the presets

Attached to this guide is the `OBody_presetDistributionConfig.json` that I have
curated for BottleRim Et'Ada.

1. **DOWNLOAD** the attached file

2. **CREATE** a new mod at the *bottom* of the `OBody` separator called `[NoDelete] BottleRim OBody Distribution`

3. **COPY** the `OBody_presetDistributionConfig.json` into the new mod folder
   * Make sure to place it in the following path:
   * .\SKSE\Plugins\OBody_presetDistributionConfig.json

4. **ENABLE** `[NoDelete] BottleRim OBody Distribution`

When done, your modlist should look like this:  
With `[NoDelete] BottleRim OBody Distribution` overwriting `[NoDelete] OBody Next Generation`

```
OBody __________________________________________________________________________
☑️  [NoDelete] OBody Next Generation                                       ⚡➖
☑️  [NoDelete] Am Barbarian - Bodyslide Preset 3ba V2
☑️  [NoDelete] Am Beefy - Bodyslide Preset 3ba V2
☑️  [NoDelete] Am Chubby - Realistic Bodyslide Preset 3ba V2
☑️  [NoDelete] Am Crossfit - Bodyslide Preset 3ba
☑️  [NoDelete] Am Cuddles - Bodyslide Preset 3ba V2
☑️  [NoDelete] Am Curvaceous - Bodyslide Preset 3ba V2
☑️  [NoDelete] Am Fit - Bodyslide Preset - 3BAv2
☑️  [NoDelete] Am Fit Slim - Bodyslide Preset - 3BAv2
☑️  [NoDelete] Am Skinny - Bodyslide Preset 3ba V2
☑️  [NoDelete] Am Slender - Bodyslide preset 3BA
☑️  [NoDelete] Am Strong - Bodyslide Preset - 3ba
☑️  [NoDelete] OBodies - 3BA Preset Pack
☑️  [NoDelete] Misty Skye - 3BA Preset Pack
☑️  [NoDelete] The Common Lass - SerketHetyt's 3BA and Hands Redone Bodyslide Preset
☑️  [NoDelete] Real Body - 3BA (3BBB) CBBE Bodyslide Presets
☑️  [NoDelete] CHIEFTAIN - Body Preset for HIMBO
☑️  [NoDelete] Miggyluv's HIMBO Galore Bodyslide Presets (AIO)
☑️  [NoDelete] The Common Guy - SerketHetyt's HIMBO Bodyslide Preset
☑️  [NoDelete] Gremlin's Obody Racial Variance AIO
☑️  [NoDelete] Quarter Cranks - Racial Bodyslide Presets for CBBE and HIMBO
☑️  [NoDelete] Fantaze - Himbo Body Preset Collection
☑️  [NoDelete] Norse God -- HIMBO Bodyslide Preset
☑️  [NoDelete] OWrong Bodies - 3BA Bodyslide presets for OBody
☑️  [NoDelete] BottleRim OBody Distribution                                ⚡➕
________________________________________________________________________________
```

We are *almost* finished, home stretch here we come.

### 6. Sort Plugins
Three new plugins have been added and we need to sort them.
* Move `HIMBO.esp` to Priority 621
* Move `RaceMenuMorphsHIMBO.esp` to Priority 622
* Move `OBody.esp` to Priority 623

Plugins should look like this:

```
> [                   Body                    ]
☑️  HIMBO.esp                   621     FE:1FB
☑️  RaceMenuMorphsHIMBO.esp     622     FE:1FC
☑️  OBody.esp                   623     FE:1FD
> [              Mesh FX Lights               ]
```

### 7. Rebuild PGPatcher_Output
This is everyone's *favorite* step, rebuilding the PGPatcher.  
Thankfully, we have a number of good resources and guides on doing just this.

> 🦑 Fray has been awesome and put together a wonderful doc on Bodyslide in
> general and PGPatcher.  
> It can be found [HERE](https://docs.google.com/document/d/1Q21cgJh_dOMMc4o86z4vnQbXUU4AsowHJ2tPyJz8LWc/edit?).

I am going to shameless steal the PGPatcher stuff and dump it here, but really, 
all credit goes to them.

> 👉 Take note of where the following plugins were sorted, after generating a
> new PGPatch we will need to sort these back where they came from:
> 
> * PGPatcher.esp
> * DynDOLOD.esm
> * PG_1.esp
> * DynDOLOD.esp
> * Occlusion.esp
> 
> Don't worry, we will guide you if you didn't write this down. 

1. Disable the following mods:
   * `PGPatcher_Output`
   * `BottleRim - Dyndolod Output`

2. Launch `PGPatcher` from the MO2 executable dropdown in upper right

3. Leave all settings **as is**, **touch nothing**

4. Select the **Start Patching** button in lower right

5. Wait for the clean up of the old output to complete

6. A *Set Mod Priority* window will open, leave it alone, unless you added new PBR textures (which we didn't)

7. Select the **Okay** button in lower right

8. Go grab a drink, take a bio break; this is gonna take a hot minute

9. When completed, a pop-up will appear telling you how long it took, select **OK**

10. Everything will close out and you will be back in MO2

11. Enable the following mods:
    * `PGPatcher_Output`
    * `BottleRim - Dyndolod Output`

12. Place `PGPatcher.esp` and `DynDOLOD.esm` at the *bottom* of the **Top Loader** section
    ```
    [ Top Loader ]
    ...
    AHZmoreHUDInventory.esl
    Worldspace Transition Tweaks - Skyrim To Solstheim.esp
    PGPatcher.esp                                           <-
    DynDOLOD.esm                                            <-
    ```

13. Place `PG_1.esp`, `DynDOLOD.esp`, and `Occlusion.esp` at the *bottom* of the **LODs and PG** section
    ```
    ...
    [ LODs and PG ]
    FOLIP.esp
    WTT - Skyrim-Solstheim - Worldsettings.esp
    PG_1.esp                                                <-
    DynDOLOD.esp                                            <-
    Occlusion.esp                                           <-
    ```

Pat yourself on the back, you have made it to the end. 🎉🎉

You should now be able to launch the game, walk around and check out OBody being
distributed to the NPCs.

If you have questions, ask for assistance in the `#bottlerim-modifications`
channel in Discord.

> 🦑 One last caveat, if an NPC appears to *not* be changing with a preset, this
> means that there is a missing BodySlide file for that armor/clothing. Case in
> point, the Kvetchi Mercenary Set does not have bodyslide files.
>
> There *are* BodySlide files for these armors on Nexus. I was planning on
> having you download them all, but that was going to get into the weeds, and is
> more a BodySlide guide and not an OBody guide.
>
> Hint: If you look at the raw code for this wiki, check the RESOURCES section.


## RESOURCES

Body Dependencies
- [OBody Next Generation](https://www.nexusmods.com/skyrimspecialedition/mods/77016?tab=files&file_id=681716)
<!-- - *(optional)* [Petite to Plenty](https://www.nexusmods.com/skyrimspecialedition/mods/82745?tab=files&file_id=514357) -->

Bodies (Females)
- *(optional)* [Female Hands Redone](https://www.nexusmods.com/skyrimspecialedition/mods/90713?tab=files&file_id=390469) + [3BA Patch](https://www.nexusmods.com/skyrimspecialedition/mods/90713?tab=files&file_id=397409)
- *(optional)* [FemDAZ Feet](https://www.nexusmods.com/skyrimspecialedition/mods/119042?tab=files&file_id=592299)
<!-- - *(optional)* [FemDAZ Feet - Racial Variance](https://www.nexusmods.com/skyrimspecialedition/mods/131975?tab=files&file_id=683237) -->

Bodies (Male)
- [Highly Improved Male Body Overhaul -HIMBO-](https://www.nexusmods.com/skyrimspecialedition/mods/46311?tab=files&file_id=632021)
- *(optional)* [Improved Male Hands for HIMBO](https://www.nexusmods.com/skyrimspecialedition/mods/106242?tab=files&file_id=529842)

Armor and Clothing
- [HIMBO V5 - BG-DG-DB Refits](https://www.nexusmods.com/skyrimspecialedition/mods/46311?tab=files&file_id=620656)
- [HIMBO V5 - CC Refits](https://www.nexusmods.com/skyrimspecialedition/mods/46311?tab=files&file_id=620654)
- [HIMBO - Dragon Aspect Patch](https://www.nexusmods.com/skyrimspecialedition/mods/46311?tab=files&file_id=626850)
- [HIMBO - Imperial Armor (Heavy) Hotfix](https://www.nexusmods.com/skyrimspecialedition/mods/46311?tab=files&file_id=632016)
- [HDT-SMP Vanilla - HIMBO Conversions](https://www.nexusmods.com/skyrimspecialedition/mods/142450?tab=files&file_id=604591)
<!-- - [NordwarUA's New Legion - HIMBO Bodyslide](https://www.nexusmods.com/skyrimspecialedition/mods/53308?tab=files&file_id=636519) -->
<!-- - [East Empire Company Armor - HIMBO Refit](https://www.nexusmods.com/skyrimspecialedition/mods/63751?tab=files&file_id=264688) -->
<!-- - [East Empire Company Armor - 3BA](https://www.nexusmods.com/skyrimspecialedition/mods/141383?tab=files&file_id=593242) -->
<!-- - [Spellknight Armor HDT-SMP HIMBO Refit](https://www.nexusmods.com/skyrimspecialedition/mods/126453?tab=files&file_id=530100) -->
<!-- - [NordwarUA's Guards Armor Replacer - HIMBO Bodyslide](https://www.nexusmods.com/skyrimspecialedition/mods/53294?tab=files&file_id=636521) -->
<!-- - [Sons of Skyrim - HIMBO](https://www.nexusmods.com/skyrimspecialedition/mods/88218?tab=files&file_id=441210) -->
<!-- - [Sons of Skyrim - 3BA](https://www.nexusmods.com/skyrimspecialedition/mods/88218?tab=files&file_id=454784) -->
<!-- - [Pelts 'o' Plenty - HDT-SMP Fur Pelt Cloaks - HIMBO Refit](https://www.nexusmods.com/skyrimspecialedition/mods/128804?tab=files&file_id=651273) -->
<!-- - [Armors of the Velothi Pt. I - HIMBO Refit](https://www.nexusmods.com/skyrimspecialedition/mods/64973?tab=files&file_id=273591) -->
<!-- - [Armors of the Velothi Pt. I - 3BA](https://www.nexusmods.com/skyrimspecialedition/mods/133353?tab=files&file_id=562606) -->
<!-- - [Colovian Prince Set - HIMBO](https://www.nexusmods.com/skyrimspecialedition/mods/86504?tab=files&file_id=366403) -->
<!-- - [3BA Colovian Prince](https://www.nexusmods.com/skyrimspecialedition/mods/84230?tab=files&file_id=591884) -->
<!-- - [Ferrum Nibenis - 3BA Conversion](https://www.nexusmods.com/skyrimspecialedition/mods/97559?tab=files&file_id=416237) -->
<!-- - [Ferrum Nibenis HIMBO Refit](https://www.nexusmods.com/skyrimspecialedition/mods/90186?tab=files&file_id=397641) -->
<!-- - [Kvetchi Mercenary Set - HIMBO](https://www.nexusmods.com/skyrimspecialedition/mods/86564?tab=files&file_id=366462) -->
<!-- - [Kvetchi Mercenary Armour 3BA with HDT-SMP Cloth Physics](https://www.nexusmods.com/skyrimspecialedition/mods/83171?tab=files&file_id=351494) -->
<!-- - [Woodland Wizard Robe - HIMBO](https://www.nexusmods.com/skyrimspecialedition/mods/148012?tab=files&file_id=681324) -->
<!-- - [Woodland Wizard Robes - 3BA](https://www.nexusmods.com/skyrimspecialedition/mods/148012?tab=files&file_id=681323) -->
<!-- - [Silver Armor SE - HIMBO](https://www.nexusmods.com/skyrimspecialedition/mods/87675?tab=files&file_id=371611) -->
<!-- - [Silver Armor - 3BA](https://www.nexusmods.com/skyrimspecialedition/mods/130685?tab=files&file_id=548317) -->
<!-- - [HDT-SMP Infantry Armor - 3BA](https://www.nexusmods.com/skyrimspecialedition/mods/143640?tab=files&file_id=602064) -->
<!-- - [Infantry Armor SMP - HIMBO](https://www.nexusmods.com/skyrimspecialedition/mods/88571?tab=files&file_id=448352) -->
<!-- - [HDT-SMP Fluted Armor HIMBO V5 Refit](https://www.nexusmods.com/skyrimspecialedition/mods/125169?tab=files&file_id=524753) -->
<!-- - [Dwemer Armor SE - HIMBO Refit](https://www.nexusmods.com/skyrimspecialedition/mods/95191?tab=files&file_id=404786) -->
<!-- - [Dwemer Armor SE - CBBE 3BA](https://www.nexusmods.com/skyrimspecialedition/mods/81602?tab=files&file_id=652912) -->

<!-- Skins (Female/Male) -->
<!-- - [BnP - Female Skin](https://www.nexusmods.com/skyrimspecialedition/mods/65274?tab=files&file_id=405621) (4K) + [Patch](https://www.nexusmods.com/skyrimspecialedition/mods/65274?tab=files&file_id=468754) -->
<!-- - [BnP - Male Skin](https://www.nexusmods.com/skyrimspecialedition/mods/65402?tab=files&file_id=456740) (4K) -->
<!-- - [BnP - RSV Patch - Female](https://www.nexusmods.com/skyrimspecialedition/mods/102667?tab=files&file_id=434228) -->
<!-- - [BnP - RSV Patch - Male](https://www.nexusmods.com/skyrimspecialedition/mods/102667?tab=files&file_id=434301) -->
<!-- - [BnP - RSV Patch](https://www.nexusmods.com/skyrimspecialedition/mods/102667?tab=files&file_id=456753) -->
<!-- - [Racial Skin Variance - SPID](https://www.nexusmods.com/skyrimspecialedition/mods/81668?tab=files&file_id=687095) (4K) -->
<!-- - [Feminine Argonian Textures (Alternative)](https://www.nexusmods.com/skyrimspecialedition/mods/70112?tab=files&file_id=308583) (4K) -->
<!-- - [Masculine Argonian Textures](https://www.nexusmods.com/skyrimspecialedition/mods/185?tab=files&file_id=300096) (4K) -->
<!-- - [Feminine Khajiit Textures (Alternative)](https://www.nexusmods.com/skyrimspecialedition/mods/66135?tab=files&file_id=275816) (4K) -->
<!-- - [Masculine Khajiit Textures](https://www.nexusmods.com/skyrimspecialedition/mods/186?tab=files&file_id=299835) (4K) -->

NPC Presets (Female)
- [Am Barbarian - Bodyslide Preset 3ba V2](https://www.nexusmods.com/skyrimspecialedition/mods/104783?tab=files&file_id=442805)
- [Am Beefy - Bodyslide Preset 3ba V2](https://www.nexusmods.com/skyrimspecialedition/mods/79646?tab=files&file_id=335846)
- [Am Chubby - Realistic Bodyslide Preset 3ba V2](https://www.nexusmods.com/skyrimspecialedition/mods/88735?tab=files&file_id=376120)
- [Am Crossfit - Bodyslide Preset 3ba](https://www.nexusmods.com/skyrimspecialedition/mods/62264?tab=files&file_id=258074)
- [Am Cuddles - Bodyslide Preset 3ba V2](https://www.nexusmods.com/skyrimspecialedition/mods/104083?tab=files&file_id=439997)
- [Am Curvaceous - Bodyslide Preset 3ba V2](https://www.nexusmods.com/skyrimspecialedition/mods/111966?tab=files&file_id=472157)
- [Am Fit - Bodyslide Preset - 3BAv2](https://www.nexusmods.com/skyrimspecialedition/mods/60885?tab=files&file_id=252474) + [Am Fit Slim Bodyslide Preset](https://www.nexusmods.com/skyrimspecialedition/mods/60885?tab=files&file_id=261664)
- [Am Skinny - Bodyslide Preset 3ba V2](https://www.nexusmods.com/skyrimspecialedition/mods/101196?tab=files&file_id=428395)
- [Am Slender - Bodyslide preset 3BA](https://www.nexusmods.com/skyrimspecialedition/mods/69376?tab=files&file_id=289899)
- [Am Strong - Bodyslide Preset - 3ba](https://www.nexusmods.com/skyrimspecialedition/mods/56160?tab=files&file_id=230836)
- [OBodies - 3BA Preset Pack](https://www.nexusmods.com/skyrimspecialedition/mods/163386?tab=files&file_id=685969)
- [Misty Skye - 3BA Preset Pack](https://www.nexusmods.com/skyrimspecialedition/mods/146208?tab=files&file_id=611534)
- [The Common Lass - SerketHetyt's 3BA and Hands Redone Bodyslide Preset](https://www.nexusmods.com/skyrimspecialedition/mods/113963?tab=files&file_id=481630)

NPC Presets (Male)
- [CHIEFTAIN - Body Preset for HIMBO](https://www.nexusmods.com/skyrimspecialedition/mods/115067?tab=files&file_id=484254)
- [Miggyluv's HIMBO Galore Bodyslide Presets (AIO)](https://www.nexusmods.com/skyrimspecialedition/mods/136840?tab=files&file_id=647385)
- [The Common Guy - SerketHetyt's HIMBO Bodyslide Preset](https://www.nexusmods.com/skyrimspecialedition/mods/111807?tab=files&file_id=474437)

NPC Presets (Female/Male)
- [Gremlin's Obody Racial Variance AIO](https://www.nexusmods.com/skyrimspecialedition/mods/132769?tab=files&file_id=557375)
- [Quarter Cranks - Racial Bodyslide Presets for CBBE and HIMBO](https://www.nexusmods.com/skyrimspecialedition/mods/77425?tab=files&file_id=325486)

Player Exclusive Presets (Female/Male)
- [OWrong Bodies - 3BA Bodyslide presets for OBody](https://www.nexusmods.com/skyrimspecialedition/mods/57880)
  - [OWBody - Athletic](https://www.nexusmods.com/skyrimspecialedition/mods/57880?tab=files&file_id=238987)
  - [OWBody - Chubby](https://www.nexusmods.com/skyrimspecialedition/mods/57880?tab=files&file_id=238988)
  - [OWBody - Milf](https://www.nexusmods.com/skyrimspecialedition/mods/57880?tab=files&file_id=239429)
  - [OWBody - Natural](https://www.nexusmods.com/skyrimspecialedition/mods/57880?tab=files&file_id=239324)
  - [OWBody - Ordinary](https://www.nexusmods.com/skyrimspecialedition/mods/57880?tab=files&file_id=239616)
  - [OWBody - Petite](https://www.nexusmods.com/skyrimspecialedition/mods/57880?tab=files&file_id=239303)
- [Real Body - 3BA (3BBB) CBBE Bodyslide Presets](https://www.nexusmods.com/skyrimspecialedition/mods/83299?tab=files&file_id=352145)
- [Fantaze - Himbo Body Preset Collection](https://www.nexusmods.com/skyrimspecialedition/mods/107167?tab=files&file_id=452563)
- [Norse God -- HIMBO Bodyslide Preset](https://www.nexusmods.com/skyrimspecialedition/mods/54296?tab=files&file_id=222828)

---

## CHANGELOG
- v1.2 (12.07.2025)
  - reworded some things for clarity on batch building
  - 
- v1.1 (12.06.2025)
  - updated for v1.1.1 of Et'Ada
- v1.0 (12.05.2025)
  - Initial release.


---

## DEFAULT PRESET DISTRIBUTION

```
Presets                 Races
                    |   ARG BTN DLF HLF IMP KHJ NRD ORC RED WLF
HIMBO ---------------------------------------------------------
"HIMBO Chonky"      |   
"HIMBO Daddy"       |       BTN
"HIMBO Default"     |   
"HIMBO Five"        |   
"HIMBO Hassan"      |                   IMP     NRD     RED
"HIMBO Hideo"       |           DLF HLF                     WLF
"HIMBO Hugh"        |       BTN                 NRD ORC
"HIMBO Jack"        |                   IMP
"HIMBO Joseb"       |   
"HIMBO Mike"        |   ARG     DLF HLF IMP KHJ NRD     RED WLF
"HIMBO Sebastian"   |      
"HIMBO Simple"      |   ARG                 KHJ
"HIMBO Sultry"      |   
"HIMBO Urbon"       |                   IMP     NRD ORC
"HIMBO Vanilla"     |   
                    |   
CBBE 3BA -----------------------------------------------------
"CBBE Athletic"     |               HLF IMP KHJ NRD ORC
"CBBE Chubby"       |       BTN                         RED
"CBBE Curvy"        |       BTN         IMP     NRD     RED
"CBBE Fetish v2"    |           DLF HLF         NRD
"CBBE Fetish"       |   
"CBBE Oppai"        |   
"CBBE Petite"       |   ARG                                 WLF
"CBBE SevenBase"    |   
"CBBE Slim"         |   ARG             IMP KHJ             WLF
"CBBE Strong"       |           DLF     IMP     NRD ORC
"CBBE Vanilla"      |   
```

