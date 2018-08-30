An OpenGL specific class, that creates a Vertex Array Objects for submission to the shader.

***

There are four #defines:

*e GEAR_BUFFER_POSITIONS 0
* GEAR_BUFFER_TEXTCOORDS 1
* GEAR_BUFFER_NORMALS 2
* GEAR_BUFFER_COLOUR 3

These are used for the index into the layout in the shader.

***

There is one constructor:

VertexArray();

This generates and binds Vertex Array Object. 

***

There is one destructor:

~VertexArray();

This deletes the Vertex Array Object.
Also, deletes all of the VertxBuffer*.

***

There are two methods:

* void Bind(); - Binds the current VertexArrayID to the GPU.
* void Unbind(); - Binds the 0 to the GPU.
* void AddBuffer(VertexBuffer* vbo, GLuint) const - This bind the VAO and the VBO, then define an AttribPointer at an index and enable the VertexAtrribArray. Finally, it unbinds the VBO and VAO. This style of VBO addition requires vertex, textCoord etc. to be in separate buffers.