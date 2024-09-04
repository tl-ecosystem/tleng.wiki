## A C++ dominated backend. 

This is a high level Python API to a custom written C++ renderer.

The backend here is mostly in C++. All the abstractions are high level.

The C++ renderer is written with the help of the SDL library and OpenGL for GPU manipulation.

The renderers job is to hide low level stuff, but use them (as the renderer is written in C++). Also it takes advantage of hardware acceleration (OpenGL's job).

### The C++ Renderer is under Development!