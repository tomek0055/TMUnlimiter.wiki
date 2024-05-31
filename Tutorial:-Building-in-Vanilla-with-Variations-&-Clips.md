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

Some blocks are more complicated and feature pillars. Pillars are bottom parts of blocks that automatically connect themselves to ground, such as pipes or inflatables on Stadium.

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

# Empty variants

(TODO)

# Clips

(TODO)
