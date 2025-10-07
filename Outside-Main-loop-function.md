## Syntax:
```c++
void processes::outside_main_loop(SDL_Window* window, SDL_Renderer* renderer){
	// code over here
}
```

## Header File

Defined in [processes.hpp](https://github.com/voldemort401/SDL3-Project-Template/blob/main/headers/processes.hpp)

## Remarks

This function is executed outside the main loop but the variables declared within wont be accessible by other functions. I couldn't 
really figure that out

## Example

```c++
#include "processes.hpp"
#include "public_functions.hpp"
Vector2 player; 

void processes::outside_main_loop(SDL_Window* window, SDL_Renderer* renderer){
  player = {20,20,20};
}

```