# FPS TITLE DOCUMENTATION
- Before we start this `FPS_Title.hpp` is Written in C++ & Cannot be used in C(As much I Know) so don't use it(Except if you want to do it yourself, I Don't have any problem)

- ## Steps to Run
- - Initialize GLFW to start
### Step-1:
- make 2 variables
```
FPSCounter FPS;
const char* title = "example application";
```
### Step-2:
- Write this in While Loop
```
FPS.update(window, title);
```
your code will look like this
```
#include <GLFW/glfw3.h>
#include <iostream>
#include "FPS_Title.hpp"

int main(){
    FPSCounter FPS;
    const char* title = "example application";
    if(!glfwInit()){
        std::cerr << "GLFW Failed" << std::endl;
        return -1;
    }

    GLFWwindow* window = glfwCreateWindow(800, 600, title, NULL, NULL);
    if(!window){
        std::cerr << "No Window" << std::endl;
        return -2;
    }

    while(!glfwWindowShouldClose(window)){
        glClear(GL_COLOR_BUFFER_BIT);

        FPS.update(window, title);

        glfwSwapBuffers(window);
        glfwPollEvents();
    }

    glfwTerminate();
}
