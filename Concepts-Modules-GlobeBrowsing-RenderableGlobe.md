# RenderableGlobe
The **RenderableGlobe** is the base of globe browsing. This is a class that extends **Renderable** with all the features required for globe rendering. It contains all the base properties for a globe together with its sub components.

## Debug Properties
* **showChunkEdges** -- **Boolean** value determining if edges of chunks are rendered or not. Chunks that are rendered in model space have green edges while camera space rendered chunks have red edges.
* **showChunkBounds** -- **Boolean** value determining if the bounding volumes of each chunk should be rendered. Bounding volumes are octahedrons covering the chunk. These are rendered in camera space using the debug renderer.
* **showChunkAABB** -- **Boolean** value determining if axis aligned bounding boxes should be rendered for the chunks. The AABBs are represented and rendered in camera space and used for frustum culling. These are rendered in camera space using the debug renderer.
