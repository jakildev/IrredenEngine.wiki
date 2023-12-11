A *trixel* is one of the things that makes the Irreden Engine's rendering pipeline so unique. The name trixel comes from mashing up the two words "triangle" and "pixel", and by the end of this page, you will understand why. 

In its simplest definition, a trixel is just half of a voxel face, split diagonally as shown below. Each voxel is made up of 6 trixels.

![trixelMap](https://github.com/jakildev/IrredenEngine/blob/master/docs/images/wiki/what_are_trixels/trixelMap.png)

The concept of a trixel happened by accident when experimenting with ray-marching techniques for drawing isometric voxels. Take this group of randomly positioned voxels.

![smallCluster](https://github.com/jakildev/IrredenEngine/blob/master/docs/images/wiki/what_are_trixels/smallCluster.png)

You may notice that for each front voxel face, there are three possible scenarios. 
* The face is fully visible.
* The face is half obscured.
* The face is fully obscured.

If we are to break each voxel face in half, we are left with only 2 possible scenarios for each half.
* The half face is visible.
* The half face is obscured.

These facts holds true no matter how many voxels are rendered. Using this knowledge, we are able to make a very powerful optimization. Instead of performing a depth test or raymarch for each *fragment* to determine what color needs to be displayed, we only have to test for each half voxel face. 

When fully zoomed out, this doesn't make much difference, but the fragment-to-trixel ratio exponentially increases when zooming in. 

![trixelFragmentsVaryingZooms](https://github.com/jakildev/IrredenEngine/blob/master/docs/images/wiki/what_are_trixels/trixelFragmentsVaryingZooms.png)

This is also the reason that voxels are painted onto a trixel canvas in a compute shader as opposed to a fragment shader. For each voxel, a compute shader worker with a local size of 2x3x1 is invoked to draw each trixel onto the trixel canvas. A voxel's depth is determined by an arithmetic calculation on the voxel's 3D position. No meshes are needed at this stage.

It is interesting to note that after this stage, these trixels wouldn't look like triangles at all. Each trixel is just a single point of color data on the trixel canvas, and if drawn to the screen without the rest of the rendering pipeline, would look something like this.

![singleVoxelStage1](https://github.com/jakildev/IrredenEngine/blob/master/docs/images/wiki/what_are_trixels/singleVoxelStage1.png)

So that's where the name "trixel" comes from. Its a single point of data used to represent half of a voxel face.

Check out "The Rendering Pipeline" for a more complete overview of all the rendering stages (coming soon).