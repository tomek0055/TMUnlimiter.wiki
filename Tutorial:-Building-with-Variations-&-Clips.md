# Understanding Variations

Variation menu (accessible with the 4-shape icon, `Shift + 1` in Vanilla mode / `Shift + 5` in Unlimiter 2.0 mode) is an important element of track building, as it allows you to have full control over every aspect of block placing. For the easiest example of this, let's switch the type of placing to Semi-Automatic and observe how the editor reacts.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/41aeeaf7-7015-47cc-a68a-44e5d1cc580d"></td>
    </tr>
    <tr>
        <td align="center"><i>Road block under a Semi-Automatic (Air) placing mode.</i></td>
    </tr>
</table>

Semi-Automatic (Ground) puts blocks in ground-only mode, while Semi-Automatic (Air) puts blocks in air-only mode. Blocks in their respective modes will always look and behave the same way regardless of whether you place them on ground or not - this is why the block makes holes on the ground in the screenshot.

You can have even more granular control by enabling the manual modes, which also exist as both ground & air.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/7d7c04b7-c159-4139-b6d1-06c5727f7a7e"></td>
    </tr>
    <tr>
        <td align="center"><i>Dirt road block under a Manual (Ground) placing mode.</i></td>
    </tr>
</table>

Most blocks in the game have some **variants**. Variants define individual shapes of the block - in case of road: a dead end, a straight, a 1x1 curve & intersections. Roads will generally have 12 variants - 6 ground & 6 air. (You can check them out on a screenshot below.) Meanwhile, **variations** define minor alterations of a block, such as the arrangement of bumps or tiny objects on the mesh. The dirt road will look slightly different depending on the variation, but its shape will be mostly the same.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/1d11f3be-0d40-49eb-9fe0-23f0a6256e9f"></td>
    </tr>
    <tr>
        <td align="center"><i>All variants of a road block.</i></td>
    </tr>
</table>

Some blocks are more complicated and feature pillars. Pillars are bottom parts of blocks that automatically connect themselves to the ground, such as pipes or inflatables on Stadium.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/13e13158-7002-4970-a9a4-905271541678"></td>
    </tr>
    <tr>
        <td align="center"><i>Visual explanation of a pillar.</i></td>
    </tr>
</table>

You can also use the Semi-Automatic modes on pillars with the Pillar Type option. Ground mode will change all of the pillar to ground variants of that pillar, while air mode will do the opposite. You can also choose Disabled - which will not place a pillar entirely, leaving you with just the top of the block.

To use a Manual mode with the pillar, you have to switch to Manual mode in Type selection, then enable "Use block pillar". You will be able to choose between pillar's variants & variations.

After placing the pillar, you might want to be able to remove only a part of it. In order to do that, go to the Miscellaneous menu represented by a wrench icon (or press `Shift + 4` in Vanilla mode / `Shift + 9` in Unlimiter 2.0 mode), then enable "Slice mode". Then click on a pillar to remove it like you would normally do - this will delete only the selected part instead of the entire block.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/95df3881-87bb-4ab2-90f8-0d04a77eeb0f"></td>
    </tr>
    <tr>
        <td align="center"><i>Slice mode in the menu.</i></td>
    </tr>
</table>

## Example: Placing Blocks Outside of Map Area

Some blocks can be placed outside of the standard map base, and up to 255 blocks in any direction. You can do this with any block that does not have any air variants, isn't a pillar or terrain & isn't placeable on a pillar. You can quickly check if a block has air variants by going to the Manual (Air) mode - the Variations need to be "None" for this to work.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/45095cdf-b110-4701-a5e2-8c66f209df18"></td>
    </tr>
    <tr>
        <td align="center"><i>Dirt placed outside of the map.</i></td>
    </tr>
</table>

This was one of the first United blockmixing techniques, now reintroduced in 2.0. Of course, if you're creating an Unlimiter 2.0 map and not a vanilla one, you can instead increase the map size, even beyond 255 blocks.

# Empty Variants

Clicking "Force empty variant" in the variation menu will present a different image entirely.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/057bb0b9-fb57-40dc-9cf4-e691c2ef4c19"></td>
    </tr>
    <tr>
        <td align="center"><i>A result of forcing an empty variant.</i></td>
    </tr>
</table>

Every block has its empty variant; a valid variant like every other one, but not included in the manual selection, as it doesn't have any visible mesh whatsoever. Having an invisible block doesn't sound helpful, but it can be used for a variety of things. This includes removing clips, removing the ground in a vanilla-compatible way, or the following:

## Example: Blue Ground without Roof

This is very simple: in 2.0, you can place a blue ground without any visible roof. In order to do this, pick the block 8-8-1 in the Stadium folder, enable the "Force empty variant" switch & place the block anywhere above the ground you want to turn blue. The no-mobil block will be invisible in gameplay, leaving you with only ground.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/38bdafc9-03af-4187-a1ec-a57bdd1c8ee3"></td>
    </tr>
    <tr>
        <td align="center"><i>Blue ground with an invisible block.</i></td>
    </tr>
</table>

> [!WARNING]
> Empty variants might turn invisible right after placing. In order to see them again (because you might want to see where they are, or to be able to delete them), find the icon below in the sidebar (or alternatively, `Shift + 2` in Vanilla mode / `Shift + 7` in Unlimiter 2.0 mode).
>
> ![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/6598ff9b-5dcf-40f3-89fc-111d48253696)
>
> Once you're in the "Block Visibility" menu, enable the "Include blocks without a mobil" switch.

# Global Placing Options

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/66996b1a-c3d0-4bc7-9a2c-503807cda139"></td>
    </tr>
    <tr>
        <td align="center"><i>Placing options in the Miscellaneous menu.</i></td>
    </tr>
</table>

Here are some globally applied options which might speed up your workflow.

**Road joining** will make roads connect to each other via clips - for example, a corner piece will connect to a straight piece when enabled, and won't when disabled. There are two options for enabling it: "compatible connectors", which means only the roads with the same clips get connected, and "all connectors", which means roads will connect to each other no matter the clip.

**Update road blocks during removal** has a similar effect, but for deleting blocks. Disabling this option will not change the variant of the existing road no matter what (which is shown on the screenshot below).

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/7c7800da-889e-470e-a129-ccfdefa90675"></td>
    </tr>
    <tr>
        <td align="center"><i>Effect of removing a middle part of the road: "Update road..." enabled (above) and disabled (below).</i></td>
    </tr>
</table>

**Automatic block connectors** means clips. Enabling this option will add block clips anywhere they would be normally added in vanilla, while disabling it will not create clips altogether. This doesn't mean that any block connections won't be made anymore (use the road joining options for this), it just stops free clip generation. 

**Automatic block direction randomization** is self-explanatory - it allows or stops direction randomization of certain blocks. Such behaviour is very rare in practice - it can be found most noticeably on cacti & rocks on Desert.

# Clips

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/c7533857-b7dc-4c84-80c6-d78ed08df121"></td>
    </tr>
    <tr>
        <td align="center"><i>Clips in the folder.</i></td>
    </tr>
</table>

Clips in TrackMania are internally represented by clip blocks. The Unlimiter clip item available in a separate folder (2 for vanilla mode or in Nations, 9 for United) is a way to place these clip blocks to your liking. You won't be able to create individual clips (because this is simply not how the original game is programmed), but this will give you some control over which blocks have connectors & which don't.

An example situation is shown below. One click of the clip item in this situation will add clips to both boost blocks, even though you didn't place the block twice. This is because you're really placing a clip *block* in this area; then the TrackMania editor does the background calculations, and puts the clips where it thinks they should be.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/47f77dcd-82b1-4b5d-a731-04552c8ba833"></td>
    </tr>
    <tr>
        <td align="center"><i>The before-and-after of placing a clip item.</i></td>
    </tr>
</table>

## Example: A Double-Clip

Let's combine different techniques from this tutorial to create a double-clip block.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/682e5a4c-dcdd-4dca-9471-ae778e7ca09d"/></td>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/499d53cc-fd70-4aff-94de-ffa022986106"/></td>
    </tr>
    <tr>
        <td align="center"><i>A double-clip.</i></td>
        <td align="center"><i>The in-editor view.</i></td>
    </tr>
</table>

To create this, you need to do the following:
1. Choose any road block with a clip on the sides, for example a boost block.
2. Put the block you chose as an empty-variant block and add a clip to the right side of it.
3. Put another empty-variant block where you put the clip last time, and instead add a clip to the left side of it.
4. You should have a construction like in the image to the right.