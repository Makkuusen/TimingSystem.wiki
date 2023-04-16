
## Creating the track

To create a track, you start by doing the track create command.

`/track create BOAT <insert track name>`

While executing this command, 2 hidden things will happen. First of all it will take the item you are currently holding and save as GUI item for the /tt menu. Second of all it will save the exact location and rotation for where you get teleported when teleporting to the track. If you messed them up, don't worry as it will be explained how to fix them both later in the guide.

> If you get an error, it is most likely because you are not holding an item, or that you didn't put in the type of track with all CAPS as the tab completes suggest.

## Setting up a region.

So when the track is created, the next step is to configure it. A track in TimingSystem is mainly built up by different type of regions. When setting up these regions it is important to pay attention to detail, as any mistakes might end up creating a faulty track resulting in a bad driving experience.

So let's start by setting up a start region. 

### Selection

Regions should have an appropriate size, which is mainly made up by 2 factors.

1. Track boundaries. It is expected that regions are covering the full width of the track, and sometimes having a bit more margin to the sides could be good to play it safe.
1. How fast the drivers are going through the region. if you have very high speed, then the region should be long(at least 20 blocks) to make sure drivers are recorded passing through the region. If you have very low speed, a region normally can be short(3-6 blocks). Failure to have large enough regions can be problematic during races, as missing a checkpoint or startregion could have catastrophic impact on someone's race. It is normally better to have slightly larger regions, because it greatly reduces the chances of people missing regions due to small lags, which is quite common.

To create the region, first step is to make a world edit selection. Easiest way is to do //wand, and left click the first corner, and then right click the second corner. 

:warning: **VERY IMPORTANT! :warning: Make sure your selection is ALWAYS one block deep into ground, and one block up above ground when dealing with boat tracks. If you only make the region above ground, you risk having players frequently miss the region.**

Here is a picture of a selection I've just made for a start region. It is quite large as the speed here is very high. (The particles for my selection is vizualised with WorldEditSelectionVisualizer, which is a server side plugin.)

![Selection](https://i.imgur.com/H3CTkmW.png)


Once you have a good selection made, the next step is to place yourself in a good position. Even if it is not explicitly said, when creating a region it always stores your position. This act as a spawn location of the region. For start regions and checkpoints it is very important that these are choosen carefully. In some scenarios players might be teleported to these locations and have a boat spawned for them. You could imagine it is not very good if this position would be up in the air somewhere, or if it is in the middle of the racing line. If you forgot to place yourself correctly, it is possible to later change this position without having to redo the region.

I normally place myself of the racing line, shortly after the selection of the region, looking in the direction you are supposed to go.

![Player placement](https://i.imgur.com/fQUrN2U.png)


With a selection and proper position of your player, we are now ready to create the region.

`/track set startregion <trackname>`

If you ever want to visualize your regions, you can use the command `/track edit <trackname>`. Simply walking into a region will now tell you its name above your hotbar. To remove the visuals, just do `/track edit` to clear.




Here is an slightly outdated video.

https://youtu.be/FAjePtiJvEM