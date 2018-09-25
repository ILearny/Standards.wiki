- A code (binary code format, .wasm extension) that can be run in modern web browsers and provides new features and major gains in performance
- .wat format, human readable format of .wasm
- Started in 2015. Standardized by W3C group
- Web assembly gets executed by the javascript runtime (vm) on the browser
- JS should be understood by runtime whereas wasm is written in runtime understandable format, so faster

### Why
- Run code at near-native speed. 20 times faster than Javascript (scenario based)
- Other languages can be compiled to WebAssembly. Like C, C++, C#, Razor etc..
- Natively supported by all major browsers (doesn't require plugins)
- Secure: Runs in the javascript snadbox
- Javascript code can run WebAssembly modules

### Uses
- Video / Audio editing
- Video / Audio streaming
- Gaming
- Video / Audio Calling
- Virtual / Augmented reality
- AI on client. Ex: Image recognition

### Code
- Compile C# to dll -> the dll runs on the mono runtime (Mono.wasm), which is converted into webassembly and runs on webassembly runtime => **Microsoft Blazor Toolchain**
- Create ASP.NET Core web Application -> Blazor template -> OK
- Javascript loads the wasm file and runs it. Also, wasm can call Javascript code































### Links:  
- https://webassembly.org/  
Tool   
  - https://webassembly.studio/  
Demo:  
  - https://webassembly.org/demo/Tanks/
  - https://www.funkykarts.rocks/demo.html
