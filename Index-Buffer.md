An OpenGL specific class, that is used with glDrawElement(); found in the renderer class.
Indexes into the Vertex Array Objects for submission to the shader.

***

There is one constructor:

IndexBuffer(const unsigned int* data, unsigned int count);

This generates, binds and fill the Index Buffer Object.
'Count' is the number of elements in the index array, that you have supplied, and not the size in bytes.
This class requires an array of unsigned int. 

***

There is one constructor:

~IndexBuffer();

This deletes the Index Buffer Object.

***

There are two methods:
* void Bind(); - Binds the current IndexID to the GPU.
* void Unbind(); - Binds the 0 to the GPU.
