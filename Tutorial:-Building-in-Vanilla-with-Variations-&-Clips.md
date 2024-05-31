# Understanding Variations

Variation menu is an important element of track building, as it allows you to have full control over every aspect of block placing. For the easiest example of this, let's switch the type of placing to Semi-Automatic and observe how the editor reacts.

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

Most blocks in the game have some **variants**. Variants define individual shapes of the block - in case of road, a dead end, a straight, a 1x1 curve & intersections. Roads will generally have 12 variants - 6 ground & 6 air. (You can check them out on a screenshot below.) Meanwhile, **variations** define minor alterations of a block, such as the arrangement of bumps or tiny objects on the mesh. The dirt road will look slightly different depending on the variation, but its shape will be mostly the same.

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

## Example: Placing blocks outside of map area

(TODO)

# Empty Variants

Clicking "Force empty variant" in the variation will present a different image entirely.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/057bb0b9-fb57-40dc-9cf4-e691c2ef4c19"></td>
    </tr>
    <tr>
        <td align="center"><i>A result of forcing an empty variant.</i></td>
    </tr>
</table>

Every block has its empty variant - this is a valid variant like every other one, but not included in the manual selection - because it doesn't have any visible mesh whatsoever. Having an invisible block doesn't sound helpful, but it can be used for a variety of things. This includes removing clips, removing the ground in a vanilla-compatible way, or the following:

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

(TODO)

# Clips

(TODO)
