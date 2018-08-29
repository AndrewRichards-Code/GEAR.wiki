This class opens, reads and return data from files. 

***

There is one struct:

* ObjData - This a contains seven std::vector containers for vertices, texCoords, normals, their respective indices into those containers, and a final unique vertices container that can be easily passed to OpenGL.

***

There are two methods:

* FileUtils::read_file() - This opens a .txt file and reads the whole file into a std::string. Useful for shader and other text files.

* FileUtils::read_obj() - This opens a .obj file and read the content into a the ObjData struct and creates the data for the unique vertices. This parse can expect vertices, texCoords, normals data and face data (either in positive or negative indices). 

Note: In the face date, each vertex index must be associated with its unique set of texCoords and normals indices.
Though a texCoords and normals index can be associated with many vertex indices.
i.e. In this case "50/15/16", the 50th vertex must always take the 15th texCoord and 16th normal throughout the entire mesh; a separate entry of "50/18/19" will not work. Though "51/15/16" the 51st vertex can take the 15th texCoord and 16th normal; providing this is consistent throughout the face date.