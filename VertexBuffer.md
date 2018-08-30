An OpenGL specific class, that is used in submission to the Vertex Array Object. A separate buffer is required for each type of data, such positions, textCoord, normals and colours when submitting to the VAO, and all must contain the number of vertices data.

***

There is one constructor:

VertexBuffer(const float* data, unsigned int count, unsigned int componentcount);

This generates, binds and fill the vertex Buffer Object. 'Count' is the number of elements in the vertex array, that you have supplied, and not the size in bytes. This class requires an array of floats. The component is used in the submission of VBO to the VAO, and it's the number of value per vertex i.e. A 3D position of (0.5, 0.25, 0.48) would have a component count of 3. 

***

There is one destructor:

~VertexBuffer();

This deletes the Vertex Buffer Object.

***

There are two methods:

* void Bind(); - Binds the current VertexID to the GPU.
* void Unbind(); - Binds the 0 to the GPU.

***

There are two inline methods:

* inline unsigned int GetCount() { return m_Count; }
* inline unsigned int GetComponentCount() { return m_ComponentCount; }

These return private member from use in other classes.