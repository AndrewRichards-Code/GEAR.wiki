This camera defines the type, position and direction of the camera.

***

There are two #defines:

* GEAR_CAMERA_PERSPECTIVE 0
* GEAR_CAMERA_ORTHOGRAPHIC 1

These force the correct use of the overloaded function DefineProjection();

***

There is one constructor:

Camera(int projType, Shader& shader, ARM::Vec3 pos, ARM::Vec3 front, float yaw = 0, float pitch = 0, float roll = 0);

The constructor also calls:

* UpdateCameraPosition();
* DefineView();

***

There are five methods:

* void UpdateCameraPosition(); - Updates and passes the camera's position to the shader for lighting.
* void CalcuateLookAround(float yaw, float pitch, float roll); - Updates m_Forward from the yaw, pitch and roll data.
* void DefineView(); - Updates and passes the view matrix to the shader; calls LookAt();.
* void DefineProjection(float fov, float aspectRatio, float zNear, float zFar); - Defines a perspective projection matrix.
* void DefineProjection(float left, float right, float bottom, float top, float near, float far); - Defines an orthographic projection matrix.
* ARM::Mat4 LookAt(const ARM::Vec3& CamPos, const ARM::Vec3& CamLookDir, const ARM::Vec3& up); - Create a view matrix.




