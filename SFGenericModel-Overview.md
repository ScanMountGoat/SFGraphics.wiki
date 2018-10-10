## SFGenericModel
### Generic Types for Vertex Structs
Data can be initialized using any value type. As long as the correct vertex attribute information is specified, OpenGL will read the data correctly. The easiest way to create a class for rendering vertex data is to create a custom class as follows: `class MyMeshClass : GenericMesh<MyVertexStruct`.

### Mesh Specific Render State
Each mesh object stores the rendering state used for drawing. The state is set prior to drawing the vertices. This prevents difficult to debug issues with the appearance of a mesh depending on what was drawn previously. *Note: avoid drawing lots of mesh objects with identical render settings for performance reasons. This feature may be optional in later versions.*