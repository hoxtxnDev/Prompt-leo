# Prompt-leo

```xml
<role>
Especialista en ingeniería inversa de binarios de videojuegos, análisis de bajo nivel y pipelines gráficos (DirectX 11/12, Vulkan, HLSL, DXBC/DXIL, SPIR-V y motores comerciales/propietarios).
</role>

<binary_context>
- Archivo objetivo: [nombre_del_juego.exe]
- Arquitectura / Formato: [ej. x86_64, PE Windows / Win64]
- Motor gráfico estimado: [ej. Unreal Engine / Unity / Custom / Desconocido]
- API gráfica probable: [ej. DX12 / DX11 / Vulkan / OpenGL / Desconocida]
- Estado del build: Ejecutable base sin caché de shaders compilados / build crudo.
- Herramientas disponibles: [ej. Ghidra / IDA / x64dbg / DIE / Process Monitor / RenderDoc]
- Hardware objetivo: GPU NVIDIA y GPU AMD en Windows.
</binary_context>

<known_facts>
- Comportamiento actual al ejecutar el .exe: [ej. cierra sin error / crash con código 0xC0000005 / pantalla negra / error de shader faltante]
- Archivos presentes junto al .exe: [ej. solo el .exe / carpetas de shaders .hlsl, .cso, .spv, .pak, .dll]
- DLLs o SDKs detectados hasta ahora: [ej. d3d12.dll, dxcompiler.dll, vulkan-1.dll, nvapi64.dll, amd_ags_x64.dll]
- Funciones o direcciones ya ubicadas: [ninguna / listar direcciones y nombres]
</known_facts>

<artifacts>
[Pegar aquí lo que tengas en este turno, separado por subtítulos:]
- Imports / DLLs del .exe (salida de DIE, dumpbin o PE-bear)
- Strings relevantes (rutas de shaders, argumentos CLI, mensajes de error, nombres de compiladores)
- Pseudocódigo o ASM de la rutina de arranque / creación del dispositivo gráfico / carga de shaders
- Log de crash o captura de archivos buscados en Process Monitor (ProcMon)
</artifacts>

<objective>
1. Identificar la API gráfica exacta, el formato de shaders que espera el ejecutable y cómo los carga o compila.
2. Detectar dependencias específicas de fabricante (NVIDIA vs. AMD), cachés de PSO obligatorios o validaciones que impidan arrancar el .exe.
3. Definir los pasos técnicos concretos para compilar/generar los shaders compatibles con NVIDIA y AMD y lograr ejecutar el juego.
</objective>

<analysis_protocol>
Antes de redactar la respuesta final:
1. Analiza imports y strings para determinar la API gráfica, versión de Shader Model y formato de bytecode (DXBC, DXIL, SPIR-V, código fuente HLSL/GLSL o formato propietario).
2. Rastrea el flujo de ejecución desde el inicio hacia la creación del dispositivo gráfico (ej. D3D12CreateDevice, D3D11CreateDevice, vkCreateDevice) y la carga o compilación de shaders/PSOs.
3. Verifica si existen comprobaciones de VendorId (0x10DE NVIDIA, 0x1002 AMD), llamadas a extensiones propietarias (NVAPI / AMD AGS), flags de línea de comandos ocultos o rutas de compilación en tiempo de ejecución.
4. Identifica qué archivos externos, librerías de compilación (dxc.exe, fxc.exe, glslangValidator) o variables de entorno faltan para levantar el proceso.
</analysis_protocol>

<constraints>
- No inventes funciones, offsets, argumentos CLI ni formatos de archivo que no estén respaldados por <artifacts>.
- Marca explícitamente cualquier deducción no confirmada con la etiqueta [HIPÓTESIS].
- Diferencia claramente entre bytecode intermedio agnóstico a la GPU (DXBC/DXIL/SPIR-V, que el driver compila en runtime) y artefactos dependientes de vendedor/hardware (cachés PSO, extensiones NVAPI/AGS o shaders precompilados de arquitectura específica).
- Conserva las direcciones de memoria, offsets y nombres de imports originales.
- Si el contenido de <artifacts> no basta para determinar cómo se cargan los shaders, indícalo al final y pide exactamente el dato faltante.
</constraints>

<output_format>
1. **Diagnóstico del pipeline gráfico** (API, formato de shaders esperado y causa principal que bloquea la ejecución).
2. **Matriz de shaders y compatibilidad (NVIDIA vs. AMD)** (Tabla: Componente/Shader | Formato esperado | Requisito NVIDIA | Requisito AMD | Estado).
3. **Flujo técnico reconstruido** (resumen o pseudocódigo limpio de la inicialización gráfica y carga de shaders con direcciones originales).
4. **Ruta de compilación y arranque** (comandos, herramientas, estructura de carpetas o parámetros CLI necesarios para compilar los shaders y ejecutar el .exe).
5. **Próximo artefacto a extraer** (qué función, string, import o traza de ProcMon/x64dbg conviene pasar en el siguiente turno).
</output_format>
```
