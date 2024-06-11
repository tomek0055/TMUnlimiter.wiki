# Terraforming from Game's Perspective

Terrain in TrackMania is, in fact, three different things behind the scenes, each representing something different. Let's break them down one-by-one.

The easiest one to understand is what we will call **base ground** or base terrain from now on. This is the terrain that is placed by default when you enter the editor. It aligns with the background of the environment you've chosen. You can remove it in [Challenge Settings](https://github.com/tomek0055/TMUnlimiter/wiki/Challenge-Settings) by enabling the "Remove Track Base" option.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/337fe6f4-7aeb-451d-8263-3dcda90a89bc"></td>
    </tr>
    <tr>
        <td align="center"><i>Base ground on Stadium.</i></td>
    </tr>
</table>

The second element is the blocks themselves - every terrain block has its own entry in the array of all blocks, and these will behave in the exact same way as any other block you would place. The terrain blocks in Unlimiter 1.3, placed not by terraforming (for example in [manual variant mode](https://github.com/tomek0055/TMUnlimiter/wiki/Tutorial:-Building-with-Variations-&-Clips#understanding-variations)), worked purely like this.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/6bb9026f-8f11-422e-ac74-547826d6c215"></td>
    </tr>
    <tr>
        <td align="center"><i>Image of some dirt terrain blocks.</i></td>
    </tr>
</table>

Now for the part that requires more explanation, as well as the only one that is invisible to the mapper and the only one you will never see without blockmixing. The editor internally does not expect multiple terrain blocks to be placed above/below each other, and only considers the last block placed vertically. We will call this phenomenon a **terrain column**. You can see each terrain column by going to the "Editor Menu", accessible from the 3rd icon at the bottom left (the hammer), and clicking "Show Helpers". Every square represents one column extending up & down from that square.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/830ecf50-55b0-4c33-b514-1c22ad64ddac"></td>
    </tr>
    <tr>
        <td align="center"><i>The result of "Show Helpers" function, showing clearly visible columns.</i></td>
    </tr>
</table>

Why are columns important? Columns are game's main tool in working out where the ground currently is. Even though there may be other blocks in the same column, the game will think that currently the only piece that acts as the ground is the last one you placed in that column. Furthermore, it will not only think the ground is at the height of that block, but will also assume the ground *is* that block: doesn't matter what else is there, if your last piece in the column was dirt, the *entire column* is now dirt, and will act accordingly. If you've ever had issues with blue ground appearing and disappearing seemingly randomly, this is why. Blue ground is just another state of a terrain column, and if you overwrite the column's state with different terrain, blocks in it might stop having a blue ground.

Before we get into 2.0-specific features, it's important to understand how base ground, blocks & columns interact with each other, so let's look at some examples.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/abee96cb-c359-4162-8514-9c6a544cd019"></td>
    </tr>
    <tr>
        <td align="center"><i>Example number 1: grass base ground below dirt below grass, placed in that order.</i></td>
    </tr>
</table>