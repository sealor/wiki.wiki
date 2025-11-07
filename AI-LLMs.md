# Ollama with Vulkan support for AMD graphic card in Ubuntu 24.04

Needed libraries and tools:
```
sudo apt install libvulkan-dev glslc
```
Download sources from: <https://github.com/ollama/ollama>

Compile Ollama `v0.12.10`:
```
cmake --preset Vulkan
cmake --build build
go build
```
